# Handoff: Gateway runtime design → merge with event bus spec

**Goal of the next session:** decide how to merge the gateway runtime design below into the event bus specification at https://github.com/lago-morph/event-bus (`ai/specs/`).

**Relevant spec files:**
- `ai/specs/event-bus/platform-event-bus-spec.md`: roles, contracts, design-time choices (§22)
- `ai/specs/event-bus/platform-event-bus-profile-aws.md`
- `ai/specs/event-bus/platform-event-bus-profile-cloudflare.md`
- `ai/specs/slices/platform-event-bus-slice-1-button-demo.md`: ingress, sync route, request authorizer

**Status:** design discussion only. Nothing has been built and the spec has not been edited.

---

## 1. Design reached

### Scope
- **Two config slots per route:** one authorizer and one handler. No arbitrary pipeline.
- **The handler is always synchronous.** It can return events; the runtime publishes them to EventBridge before responding. "Message accepted" is just a handler that returns a fixed `202` plus events.

### Runtime
- **One runtime Lambda, written in Go** (`cel-go` is the reference CEL implementation). It sits behind API Gateway `ANY /{proxy+}`, so a new route needs no API Gateway deploy.
- **Not Step Functions.** The flow is fixed. CEL runs in-process, status codes and the raw body are easy to handle, and a plugin-type `switch` is simpler than a Choice state per slot.
- **Request flow:**
  1. Look up the route.
  2. Run the authorizer: `allow` + claims, or `deny(status, reason)`.
  3. Run the handler, which returns `{response, events[]}`.
  4. If there are events, call `PutEvents` and check `FailedEntryCount`. Return 5xx if publishing fails.
  5. Return the handler's response.
- **The runtime publishes, not handlers:** the envelope, bus and failure handling live in one place, only the runtime needs `PutEvents` permission, and any plugin type (including CEL) can emit events.

### Plugin types (usable in either slot)

| Type | Execution |
|---|---|
| `cel` | In-process. Programs compiled and cached per config version, with cel-go cost limits. |
| `lambda` | Synchronous invoke of a pinned version or alias ARN. |
| `stepfunction` | Express workflow via `StartSyncExecution` on a pinned version or alias. |
| `http` | Outbound call; the credentials reference lives in Secrets Manager. |

### Contracts borrowed from existing standards

| Piece | Borrowed from |
|---|---|
| Request envelope sent to plugins | API Gateway HTTP API payload format 2.0 (`rawPath`, `isBase64Encoded`, `requestContext.authorizer`). The authorizer also receives the raw body. |
| Handler response | Payload format 2.0 response, plus an `events[]` extension |
| Authorizer response | HTTP API Lambda authorizer "simple response" (`isAuthorized`, `context`), plus an optional deny status and body |
| Route matching | Kubernetes Gateway API `HTTPRoute` matches (Exact / PathPrefix / RegularExpression, method, headers, query) and its precedence rules |
| CEL variable names | Envoy attributes (`request.method`, `request.path`, `request.headers`, …) |
| CEL authorizer shape | Kubernetes `ValidatingAdmissionPolicy` (`matchConditions`, `variables`, `validations` with `messageExpression`) |
| CEL handler output | Kubernetes `MutatingAdmissionPolicy` as precedent for CEL building objects |
| Webhook HMAC authorizer | Standard Webhooks spec (`webhook-id`, `webhook-timestamp`, `webhook-signature`) |
| Event identity and dedupe | CloudEvents (`id` + `source` unique) |

### Example route config (illustrative)
```yaml
routes:
  - match: { method: POST, path: /webhooks/github }
    authorizer: { type: lambda, ref: arn:...:function:gh-hmac:3 }
    handler:    { type: cel, ref: sha256:ab12… }   # → 202 + one event
    timeoutMs: 5000
  - match: { method: GET, path: /orders/{id} }
    authorizer: { type: cel, ref: sha256:9f3c… }   # JWT claim check
    handler:    { type: lambda, ref: arn:...:function:get-order:live }
```

### Changing config without breaking other routes
- **Pinned plugin references:** Lambda version or alias, state machine alias, hash of inline CEL source, versioned HTTP endpoint.
- **AppConfig with validators:** JSON Schema, plus a validator Lambda that compiles all CEL and checks that every referenced ARN exists. Staged rollout with automatic rollback on CloudWatch alarms.
- **Tag-based IAM:** the runtime may invoke anything tagged `gateway-plugin=true`, so new plugins need no change to the runtime's policy.
- **Failure containment:** per-step timeouts plus a total time budget under the API Gateway limit. A route whose config fails to load returns 503 while other routes keep serving.
- **Duplicates:** derive a stable event ID from the request (`Idempotency-Key` header or webhook delivery ID).
- **Handler side effects:** if a handler both writes to a store and emits events, a failed publish leaves the write done. Keep handlers that emit events free of side effects, or use an outbox.

### Listener (subscription) syntax: CEL subset compiled to EventBridge patterns
- **CEL constructs mapped:**

| CEL | EventBridge pattern |
|---|---|
| `==`, `in [...]` | value list |
| `!=`, `!(x in ...)` | `anything-but` |
| `<`, `<=`, `>`, `>=` | `numeric` |
| `startsWith` / `endsWith` | `prefix` / `suffix` |
| `has(x)` / `!has(x)` | `exists` |
| `lowerAscii() ==` | `equals-ignore-case` |
| `&&` | nested fields (AND) |
| `\|\|` | `$or` |
| custom `inCidr()` | `cidr` |

- **Rejected at validation time:** arithmetic, regular expressions, comparing one field to another, `!` on compound expressions.
- **Alternative considered:** CloudEvents Subscriptions filter dialects (`exact`, `prefix`, `suffix`, `all`, `any`, `not`), as used by Knative Trigger `filters`. Chosen: the CEL subset, so one expression language covers authorizers, handlers and listeners.
- **Differential tests in CI:** compare local CEL evaluation against EventBridge `TestEventPattern`. Semantics differ at the edges (arrays, missing fields).
- **Rules are AWS resources:** the compiler output (rule plus target queue) is deployed through IaC or a reconciler, not changed through runtime config alone.

### Debugging and observability (no 5-minute deploy loop)
- **Pure core:** `Process(config, request) → (response, events, trace)`. The Lambda handler is a thin adapter, and the same core runs in a local CLI and a local dev server.
- **Local dev server:**
  - CEL reloads on save.
  - Lambda plugins run locally (binary or Runtime Interface Emulator) or call the real deployed version.
  - HTTP plugins call the real endpoint or replay a recording.
  - Step Functions plugins call the real workflow; the `TestState` API tests single states.
  - Emitted events run through the compiled listeners locally ("would deliver to queue X").
- **Explain traces:** route match and near misses, authorizer input and output, every CEL sub-expression's value (`cel.OptTrackState`), handler output, and per-listener clause results.
- **`gw check`:** JSON Schema for the config (YAML language server in the editor), typed CEL from JSON Schema or the EventBridge schema registry (catches field typos), and listener compilation.
- **`gw test`:** golden fixtures (request → response, events, matched listeners), plus record and replay from sanitized traffic, DLQs and the EventBridge archive.
- **Production:** OpenTelemetry spans route → authorizer → handler → publish; `traceparent` passed into plugins and into events; route, plugin, version and config version on every log line and span; metrics per route and plugin.
- **Fast deploys when needed:** a dev AppConfig environment with an all-at-once, no-bake strategy; `sam sync --watch` or CDK hotswap for plugin code.

---

## 2. AWS facts established along the way (constraints)
- **API Gateway authorizers never receive the request body**, so HMAC over the body can't be verified in an authorizer. Verify in a Lambda that has the raw bytes; through API Gateway the body may be base64-encoded.
- **Direct API Gateway → EventBridge integrations exist** (HTTP API `EventBridge-PutEvents`, REST API service integration), but nothing in that path can verify an HMAC.
- **`PutEvents` returns HTTP 200 even when an entry fails** (`FailedEntryCount > 0`). REST APIs can remap this in a response template; HTTP APIs can't.
- **`StartSyncExecution` returns HTTP 200 even when the workflow fails** (failure is in the `status` field).
- **API Gateway response timeout:** 30 s on HTTP APIs; 29 s by default on REST APIs, which regional REST APIs can raise.
- **EventBridge rules:** up to 5 targets per rule; 300 rules per bus by default (adjustable); retry and DLQ configured per target; delivery is asynchronous and at-least-once with no ordering.
- **Pipes are point-to-point**, with no fan-out. Enrichment options: Lambda, Express Step Functions (Express only), API Gateway, API destination. Enrichment is synchronous, responses are capped at 6 MB, and an empty response drops the event.
- **Input transformers:** buses offer JSONPath variables plus a template (up to 100 variables). Pipes add a transform before enrichment and before the target, implicit parsing of SQS and Kinesis bodies, and dynamic parameters.
- **EventBridge webhook quick-starts** use an open Lambda function URL that verifies the signature, then calls `PutEvents`.

## 3. Rejected alternatives
- **Arbitrary pipeline of plugins:** replaced by the fixed authorizer + handler model.
- **Step Functions as the runtime:** kept only as a handler plugin type.
- **Lambda authorizer for webhook HMAC:** authorizers can't see the body.
- **Direct API Gateway → EventBridge for HMAC-signed webhooks:** no way to verify the signature.
- **Jinja2 or Go-template transform Lambda:** Jinja2 isn't Go-template compatible; CEL now covers transforms.

## 4. Prior art reviewed (for borrowing, not adoption)
- **Redpanda Connect:** `http_server` → processors → `sync_response`, with a broker fan-out to a queue for "accepted" responses; runs as a Lambda.
- **Envoy `ext_proc` + Authorino/Kuadrant:** identity → metadata → authorization pipeline with CEL. The strongest Kubernetes-native analogue.
- **Apache APISIX:** per-route plugins changed at runtime through the admin API; plugin runners for Go, Java and Python.
- **KrakenD:** built-in CEL, but plugin support is being dropped from the open-source edition.
- **Apigee and Azure API Management:** policy chains; not on AWS.
- **Argo Events and Knative Eventing:** async only.
- **AWS published patterns:** storage-first; "capturing client events" (authorizer → validate and enrich → EventBridge); the webhook consumer reference architecture (verifying Lambda → Pipes); API Gateway + Synchronous Express Workflows. None composes plugins through config.

---

## 5. Comparison with the event bus spec

### Adds detail (no conflict)
- **Concrete AWS design** for the ingress endpoint, sync gateway, request authorizer and request handler (spec §4, §8). The spec's interview-answer handler is exactly the "synchronous handler that publishes an event" model.
- **Fills design-time choices (§22):** handler definition format and filter syntax (the CEL subset), webhook signature schemes (Standard Webhooks).
- **On Cloudflare**, the Router Worker could evaluate the same CEL listeners directly, which supports the spec's identical-semantics principle.
- **Observability is consistent with §18** (OpenTelemetry, `traceparent` in the CloudEvent, `trace_id` in logs); the dev and debug tooling is new.

### Conflicts and the fix proposed for each
1. **Ingress uniformity (§7):** the spec fixes the ingress steps (verify, dedupe by delivery ID, root span, CloudEvent wrap, claim-check, publish + 202; on rejection 401 + `platform.webhook.rejected` without the payload). The runtime made these optional per route.
   - **Fix:** routes are of kind `ingress` or `sync`. For `ingress` routes the runtime always performs those steps; only the signature scheme and the payload-to-event mapping are pluggable.
2. **The `http` handler plugin vs. "mutations through connectors" (§3, §12).**
   - **Fix:** `http` plugins are read-only (handlers and authorizer lookups); mutations go out as events to connectors.
3. **A second source of truth (§3, §9):** the handler definition must be the only place routing is configured.
   - **Fix:** routes and authorizers become fields of `request-handler` definitions in the bus configuration. One compile step produces both the IaC (rules and queues) and the AppConfig route table; AppConfig is only the delivery mechanism.

### Alignment points
4. **Envelope:** the runtime wraps handler `events[]` as CloudEvents (`<domain>.<entity>.<action>`, `id` as the dedupe key, tracing extension). CEL listeners are written against CloudEvent attributes (`event.type`, `event.data.*`); the compiler maps them to EventBridge `detail.*` paths.
5. **AWS profile request authorizer:** the profile lists API Gateway JWT and Lambda authorizers; the runtime moves authorization into itself so it can see the body. The profile requires only one option to exist, so update it once decided.
6. **Cloudflare portability:** a Go Lambda with AppConfig is AWS-only. The Cloudflare sync gateway and ingress need a Worker implementation (JavaScript CEL engine, checked against cel-go semantics) or a container behind a Worker.

---

## 6. Open questions for the merge session
- **Where does the design go?** The spec says profiles aren't designs and design is a separate phase. A new AWS design doc, with minimal spec edits? Or edits to the spec itself?
- **Spec edits needed, if any:**
  - Route-kind concept (`ingress` / `sync`).
  - `route` and `authorizer` fields in `request-handler` definitions.
  - Filter syntax as a CEL subset (or leave it a design choice).
  - Plugin types for request authorizers and handlers.
- **Do `http` read plugins count as spec "direct reads"** (traced and metered, not recorded)?
- **Ingress dedupe store:** which store, and what TTL?
- **Is CEL handler output a CloudEvent `data` payload, or a full CloudEvent?**
- **Compile step:** one tool producing IaC (EventBridge rules, SQS queues, policies) plus the AppConfig route table. What is the definition format?
- **Slice placement:** slice 1 already includes ingress, the sync route and the request authorizer. Build the runtime there, or in a later slice?
- **Cloudflare:** a second runtime implementation, or defer?
- **Should the debug and test tooling (`gw check`, `gw test`, dev server) become part of the handler-creation skill?**
