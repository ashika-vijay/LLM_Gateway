# Per-User Budget Gateway for Azure AI Foundry (KrakenD Architecture)

> **Compute split rationale:** The synchronous hot-path control plane (auth + reservation) runs on **Azure Container Apps** rather than Azure Functions. Container Apps gives always-warm instances, predictable sub-300 ms response under load, no HTTP timeout caveats, and native streaming-friendly HTTP. **Azure Functions** is used only for the asynchronous workloads it is best suited for: Service Bus-triggered settlement, reconciliation, notification dispatch, and timer-triggered pricing sync.

---

# 1. Executive Summary

- **Problem Statement:** Multiple users share a single Azure AI Foundry account, but Azure enforces rate and quota controls at the account level rather than the human user level. The platform needs a per-user control layer that can hard-stop individual users from overspending shared AI capacity and budget.
- **Proposed Solution:** Place KrakenD in front of Azure AI Foundry as a Layer 7 router. Before any forward, KrakenD calls a **PreCheck Service running on Azure Container Apps** that authenticates the user, resolves a stable identity, performs a token-bucket and monthly-budget pre-check, and returns a signed routing decision with a reservation ID. KrakenD then proxies the request (including streaming responses) directly to Azure AI Foundry and emits a post-response settlement event to Azure Service Bus. An async **Settlement Azure Function** captures actual token usage, settles the reservation in Redis, and writes the durable ledger row to Cosmos DB. A **Notification Azure Function** evaluates ledger updates and sends proactive email alerts to users when they cross the 80% monthly-budget threshold or exhibit anomalous token consumption spikes.
- **Success Criteria:**
    - 100% of inference requests are associated with an authenticated human user ID before they are forwarded to Azure AI Foundry.
    - 100% of forwarded requests pass a successful budget reservation check against the user's remaining monthly budget.
    - Monthly hard-budget enforcement accuracy is at least 99.5% for sampled settled requests, measured as internal calculated spend versus captured usage and pricing rules.
    - At least 99% of successful streamed requests are settled automatically within 30 seconds of stream completion without manual reconciliation.
    - KrakenD plus the PreCheck Service add no more than 300 ms p95 pre-forward latency overhead for non-streaming requests at 100 RPS sustained load.
    - At least 99% of users who cross the 80% monthly-budget threshold receive an email notification within 5 minutes of the triggering settlement, exactly once per billing period.
    - At least 95% of detected consumption-rate spikes are dispatched as email notifications within 10 minutes of the spike window closing, with a measured false-positive rate below 5% in production sampling.

---

# 2. User Experience & Functionality

## User Personas

- **End User:** An authenticated employee, partner, or application user who submits prompts to Azure AI Foundry through the shared platform and is subject to an individual monthly budget.
- **Platform Administrator:** The team responsible for configuring model availability, KrakenD routing policy, pricing rules, operational safeguards, and service reliability.
- **Finance or Governance Owner:** The stakeholder who needs confidence that per-user spend is controlled, explainable, and auditable.
- **Engineering Operator:** The team member responsible for troubleshooting request failures, reviewing reconciliation cases, and maintaining platform integrations.

## User Stories

- As an **End User**, I want each request to be checked against my remaining monthly budget so that I cannot accidentally consume more than my allowed share of the shared Azure AI account.
- As an **End User**, I want streaming responses to behave normally after a request is accepted so that I can use chat and interactive workflows without inconsistent charging behavior.
- As an **End User**, I want to receive an email when I have used 80% of my monthly budget so that I can adjust my usage before being hard-blocked at 100%.
- As an **End User**, I want to receive an email when my token consumption rate spikes abnormally so that I can investigate runaway scripts, looped requests, or compromised credentials before exhausting my budget.
- As a **Platform Administrator**, I want to enable or disable model deployments through KrakenD configuration and App Configuration so that the platform can support multiple Azure AI Foundry models without rewriting quota logic.
- As a **Platform Administrator**, I want to configure the threshold percentage and spike-detection sensitivity per environment so that notification volume can be tuned without redeploying code.
- As a **Finance or Governance Owner**, I want a per-request ledger of reservations, actual usage, and final cost so that I can audit spend disputes and prove budget enforcement.
- As an **Engineering Operator**, I want failed or ambiguous requests to move into a reconciliation workflow so that the system does not silently lose or mischarge usage during partial failures.

## Acceptance Criteria

### Story: Per-user hard budget enforcement
- Every client request to KrakenD must include a valid bearer token issued by Microsoft Entra ID.
- The PreCheck Service must validate the JWT signature, issuer, audience, and expiration before any other action.
- The PreCheck Service must resolve a stable human user identifier (`oid` claim) from the token before any call to Azure AI Foundry.
- The PreCheck Service must reject the request with HTTP 402 (`budget_exhausted`) when the estimated reservation exceeds the user's remaining monthly budget.
- KrakenD must not forward a request to Azure AI Foundry unless the PreCheck Service returned a `200 OK` with a valid signed reservation token.
- Every accepted request must create a durable request ledger row in Cosmos DB with a unique request ID and idempotency key before the reservation token is returned.

### Story: Streaming support without incorrect charging
- The platform must support successful streaming (SSE) responses for approved requests by configuring KrakenD as a pass-through proxy on the response body.
- The PreCheck Service must inject `stream_options.include_usage = true` into the forwarded request payload when the client requests streaming, ensuring final token usage arrives in the terminal SSE event.
- Successful streamed responses must capture final usage from the terminal SSE event before the request is marked `settled`.
- Client disconnects during streaming must not trigger an automatic refund when upstream usage is uncertain — the request moves to `reconcile_pending`.
- Ambiguous streamed requests must be settled to the full reservation amount and then corrected by the reconciliation Function based on Azure billing data when available.

### Story: Configurable model routing
- Model enablement, KrakenD upstream backends, and pricing keys must be configurable without code changes (KrakenD config file + Azure App Configuration).
- A model deployment cannot be enabled unless it has a valid pricing key and budget policy mapping in App Configuration.
- v1 must support a single Azure region while allowing multiple Foundry deployments in that region.
- Adding a new model must require only: (a) a new KrakenD endpoint entry, (b) an App Configuration deployment profile, (c) a pricing catalog row.

### Story: Auditable cost ledger
- Every request ledger row must record `user_id`, `deployment_profile`, `reservation_amount`, `actual_usage_tokens`, `settled_amount`, `state`, `reservation_id`, `idempotency_key`, and timestamps for each state transition.
- The platform must preserve request states: `received`, `reserved`, `forwarded`, `streaming`, `settled`, `failed`, `cancelled`, `reconcile_pending`.
- Operators must be able to retrieve a request audit trail by request ID and by user for the active billing period via a read-only operator API.

### Story: Safe failure recovery
- Upstream failures after reservation must release the unused reservation in Redis or move the request to reconciliation according to the captured state.
- Duplicate client retries with the same idempotency key must return the same reservation decision and must not create duplicate ledger rows or charges.
- Monthly budget state in Cosmos DB must survive gateway restarts, Redis failures, and PreCheck Service rollouts.
- If Redis is unavailable, the PreCheck Service must fail closed (deny the request) rather than fail open.

### Story: Proactive budget threshold notifications
- The platform must send an email notification to a user the first time their cumulative monthly settled spend crosses 80% of their assigned monthly budget.
- The 80% threshold notification must be sent exactly once per user per billing period; the notification must not repeat on every request after the threshold is crossed.
- The threshold percentage must be configurable per environment via Azure App Configuration (default 80%, valid range 50%–95%) without code changes.
- A user crossing 100% must continue to be hard-blocked at the PreCheck Service regardless of notification status — notifications are advisory and must never gate enforcement.
- A second "approaching limit" notification must be sent at 95% if the platform admin enables it via configuration; this is off by default in MVP.
- A `notification_state` document per user per billing period must record which thresholds have already fired to guarantee at-most-once delivery semantics.
- Notification email content must include: current spend, monthly budget, percentage consumed, billing period end date, and a link to the operator-provided self-service guidance page; it must not include prompt or response content.
- A monthly billing rollover must reset `notification_state` so the same user receives fresh threshold notifications in the next period.

### Story: Consumption-rate spike detection and notification
- The platform must continuously evaluate per-user token-consumption rates against a rolling baseline and emit a `spike_detected` event when current usage exceeds the baseline by a configurable factor.
- The default spike rule must be: "current 5-minute total tokens > max(3× the user's trailing 7-day median 5-minute window, 5,000 tokens)". Threshold multiplier, window, baseline period, and floor are all configurable via App Configuration without code changes.
- A spike notification email must be sent to the affected user within 10 minutes of the spike window closing.
- Repeat spike notifications for the same user must be rate-limited to no more than one email per 30 minutes (cooldown configurable) to prevent notification floods.
- Spike detection must run on the settlement event stream and must not add latency to the request path; if spike detection is unavailable, request processing must continue unaffected.
- The spike notification email must include: detected token rate, baseline rate, time window, top model deployment by consumption in the window, and a link to operator guidance; it must not include prompt or response content.
- All spike detections (whether or not a notification was sent) must be written to the ledger or a sibling `spike_events` collection for operator audit and tuning.
- Operators must be able to suppress spike notifications platform-wide via a kill switch in App Configuration without redeployment.

## Non-Goals

- Building a general-purpose API management platform for all enterprise APIs.
- Replacing Azure API Management for non-AI workloads.
- Supporting multi-region failover in the initial release.
- Delivering an end-user dashboard for remaining budget in v1.
- Providing invoice-exact enterprise chargeback for non-token charges (Code Interpreter sessions, file search storage, vector storage) in v1.
- Custom model fine-tuning workflows in v1.
- Notification channels other than email (SMS, Teams, Slack, webhooks) in v1.
- Per-user opt-in/opt-out preferences for budget and spike notifications in v1; notifications follow platform policy.

---

# 3. AI System Requirements

## Tool Requirements

- **Azure AI Foundry** inference endpoints for model execution.
- **Microsoft Entra ID** for user authentication and stable identity resolution.
- **KrakenD** (self-hosted on Azure Container Apps) for Layer 7 routing, request validation, and response streaming.
- **Azure Container Apps** hosting the **PreCheck Service** (synchronous control plane on the hot path) — always-warm replicas, no cold start, native HTTP.
- **Azure Functions (Flex Consumption plan)** for async workloads only: Service Bus-triggered Settlement and Reconciliation, and Timer-triggered Pricing Sync.
- **Azure Cache for Redis (Managed)** for atomic reservation state, token-bucket counters, and idempotency key deduplication.
- **Azure Cosmos DB (NoSQL API)** for durable budget state, request ledger storage, and settlement history.
- **Azure App Configuration** for deployment profiles, routing policy, feature flags, and kill switches.
- **Azure Service Bus** queues for settlement events, reconciliation work items, and notification dispatch events.
- **Azure Communication Services (Email)** as the email delivery channel for budget threshold and spike notifications, with a verified sender domain.
- **Azure Retail Prices API** as the seed source for the internal pricing catalog.
- **Azure Key Vault** for the HMAC signing key used to sign reservation tokens passed between the PreCheck Service and KrakenD, and for the Communication Services connection string.
- **Azure Monitor + Application Insights + Log Analytics** for traces, metrics, audit visibility, and KrakenD access logs.

## Evaluation Strategy

- **Budget Enforcement Correctness:**
    - Run a test suite of at least 50 budget scenarios covering under-budget, near-budget, over-budget, duplicate retries, and concurrent requests for the same user.
    - **Pass criterion:** 100% of over-budget scenarios are denied at the PreCheck Service before KrakenD forwards to Foundry.

- **Streaming Settlement Accuracy:**
    - Run at least 25 streamed inference scenarios including client disconnects, upstream partial failures, and missing `usage` in the terminal SSE event.
    - **Pass criterion:** At least 99% of successful streamed requests settle automatically with captured final usage within 30 seconds of stream completion.

- **Pricing and Settlement Consistency:**
    - Validate pricing lookups across all enabled model profiles in the selected region.
    - **Pass criterion:** 100% of enabled deployments map to a valid pricing entry; pricing catalog misses cause the PreCheck Service to fail closed.

- **Performance and Reliability:**
    - Load test the full path (KrakenD → PreCheck Service → Foundry) at 100 RPS sustained for 10 minutes using a representative payload.
    - **Pass criterion:** p95 pre-forward latency overhead (KrakenD ingress through PreCheck Service return) is no more than 300 ms for non-streaming requests and no more than 400 ms for streaming first-byte initiation.

- **Operational Recovery:**
    - Simulate Redis unavailability, Cosmos write failures, PreCheck Service replica restarts under load, Settlement Function backlogs, Azure AI Foundry 429 responses, and Service Bus queue backlogs.
    - **Pass criterion:** No scenario produces silent request loss, duplicate settlement, or fail-open behavior.

- **Idempotency Validation:**
    - Replay 100 identical requests with the same `Idempotency-Key` header within and across the reservation TTL window.
    - **Pass criterion:** Exactly one ledger row and exactly one reservation are created per unique key.

- **Threshold Notification Correctness:**
    - Drive 20 simulated user-month traces that cross 80% from below, fluctuate around 80%, and cross 100% in the same billing period.
    - **Pass criterion:** Each user receives exactly one 80% notification per billing period, no false notifications, and rollover resets state cleanly between periods.

- **Spike Detection Quality:**
    - Replay a labeled corpus of at least 200 user-day traces containing 30 known spike events and 170 normal-burst events; tune the default rule against this corpus.
    - **Pass criteria:** recall ≥ 90% on labeled spikes, precision ≥ 80% (false-positive rate < 20% on the corpus, target < 5% in production sampling), and end-to-end notification dispatch latency p95 ≤ 10 minutes from spike window close.

---

# 4. Technical Specifications

## Architecture Overview

KrakenD sits at the edge as a Layer 7 router. It does **not** perform JWT validation itself; all authentication, identity resolution, and budget enforcement is delegated to the **PreCheck Service**, a containerized API hosted on Azure Container Apps and called by KrakenD as a pre-request "auth backend" plugin. Once the PreCheck Service returns an approval (a signed reservation token plus the resolved Foundry upstream URL), KrakenD proxies the request directly to Azure AI Foundry — including streaming response bodies — without invoking the PreCheck Service on the response path. A post-response KrakenD plugin fires an async settlement event to Azure Service Bus containing the captured usage tokens and reservation ID. A separate **Settlement Azure Function** consumes the queue, settles the reservation in Redis, and updates the durable ledger in Cosmos DB.

**Why Container Apps for the PreCheck Service (not Functions):** the pre-check is on the synchronous hot path of every inference request and bound by a 300 ms p95 latency budget. Container Apps offers always-warm replicas (no cold start), straightforward HPA on CPU/concurrency, native HTTP without the Functions runtime overhead, and no platform-imposed HTTP timeout. Azure Functions remains the right choice for the async settlement, reconciliation, notification, and pricing-sync workloads where event triggers and pay-per-execution economics shine.

Notifications follow a fan-out pattern: the Settlement Function, after persisting actual cost to Cosmos DB, evaluates the user's new percent-of-budget against the threshold rule and the rolling token-rate window against the spike rule. When either rule fires and at-most-once state guards pass, it enqueues a notification command to a dedicated Service Bus topic; a Notification Function consumes that topic and dispatches email through Azure Communication Services. This keeps cost evaluation transactional with ledger writes while isolating email delivery (a slower, externally dependent step) on its own retry surface.

```mermaid
flowchart LR
    A[Client Application] --> B[Microsoft Entra ID]
    A --> C[KrakenD on Container Apps]
    C -- "pre-request hook" --> D[PreCheck Service on Container Apps]
    D --> E[Azure Managed Redis]
    D --> F[Azure Cosmos DB]
    D --> G[Azure App Configuration]
    D --> N[Azure Key Vault]
    C --> H[Azure AI Foundry]
    C -- "post-response event" --> L[Azure Service Bus]
    L --> J[Settlement Function]
    J --> E
    J --> F
    J -- "notification command" --> Q[Service Bus: notifications topic]
    Q --> S[Notification Function]
    S --> F
    S --> T[Azure Communication Services - Email]
    L --> K[Reconciliation Function]
    K --> F
    K --> P[Azure Retail Prices API]
    R[Pricing Sync Function - timer] --> P
    R --> F
    C --> I[Application Insights]
    D --> I
    J --> I
    S --> I
```

### Primary Request Flow (Non-Streaming)

1. Client calls `POST https://gateway.example.com/v1/chat/completions` with a bearer token and an `Idempotency-Key` header.
2. KrakenD receives the request and invokes the **PreCheck Service** as a synchronous auth backend, forwarding the headers, the model name, and an estimated input token count (computed by a KrakenD Lua plugin using a lightweight tokenizer).
3. The PreCheck Service:
    - Validates the JWT against Entra ID configuration (cached JWKS).
    - Extracts `oid` as the stable user ID.
    - Loads the user's monthly budget row from Cosmos DB (write-through cached in Redis).
    - Loads the deployment profile from App Configuration.
    - Computes estimated cost = `(estimated_input_tokens × input_price) + (max_output_tokens × output_price)`.
    - Executes an atomic Lua script in Redis: check remaining budget, deduct reservation, set TTL of 5 minutes, store under `reservation:{reservation_id}`.
    - Writes a `received → reserved` ledger row to Cosmos DB.
    - Returns `200 OK` with a JSON body containing a signed reservation token (HMAC-SHA256 using a key from Key Vault), the target Foundry upstream URL, and the reservation ID.
4. KrakenD validates the signed reservation token, rewrites the request to the Foundry upstream, and forwards it.
5. Foundry returns the response. KrakenD passes it back to the client.
6. KrakenD's **post-response plugin** publishes a settlement event to Azure Service Bus containing: `reservation_id`, `user_id`, `actual_input_tokens`, `actual_output_tokens`, `http_status`, `request_id`.
7. The **Settlement Function** consumes the event, computes actual cost, updates the ledger row to `settled`, and adjusts Redis: refund the difference between reservation and actual.
8. After ledger commit, the Settlement Function evaluates the **threshold rule** (current cumulative settled spend vs. the user's monthly budget against the configured threshold percent) and the **spike rule** (rolling-window token rate vs. user baseline). If either rule fires and the per-user `notification_state` document confirms the alert has not already been sent for this billing period (threshold) or is outside the cooldown window (spike), it publishes a notification command to the `notifications` Service Bus topic.
9. The **Notification Function** consumes the topic, atomically updates `notification_state` in Cosmos DB to mark the notification as in-flight (preventing duplicate sends across redeliveries), renders the email template, and dispatches via Azure Communication Services. On successful send, it stamps the `notification_state` document with the dispatch timestamp.

### Streaming Request Flow

Steps 1–4 are identical, except the PreCheck Service injects `"stream_options": {"include_usage": true}` into the forwarded payload so the terminal SSE event carries `usage`.

5. KrakenD proxies the SSE stream byte-for-byte to the client.
6. KrakenD's response plugin buffers only the SSE event delimiters, parses the final `data: {...}` event, extracts `usage.prompt_tokens` and `usage.completion_tokens`, and publishes the settlement event.
7. If the terminal event is missing or the client disconnects before stream end, KrakenD publishes a `reconcile_pending` event instead of a normal settlement event. The reconciliation Function settles to the full reservation amount provisionally and corrects later from Azure billing data.

### Service Responsibilities

| Service | Responsibility |
| --- | --- |
| Microsoft Entra ID | Authenticates human users and supplies stable identity claims. |
| KrakenD on Azure Container Apps | Layer 7 routing, request rewriting, streaming proxy, pre/post hook orchestration. |
| **PreCheck Service** on Azure Container Apps (HTTP, always-warm) | JWT validation, identity resolution, budget reservation, signed token issuance, ledger row creation. Hot-path synchronous control plane. |
| **Settlement Function** on Azure Functions (Service Bus-triggered, Flex Consumption) | Computes actual cost, settles reservation in Redis, updates ledger in Cosmos DB, evaluates threshold and spike rules and enqueues notification commands. |
| **Reconciliation Function** on Azure Functions (Service Bus-triggered, Flex Consumption) | Handles `reconcile_pending` rows, retries failed settlements, applies billing corrections. |
| **Notification Function** on Azure Functions (Service Bus-triggered, Flex Consumption) | Consumes notification commands, enforces at-most-once delivery via `notification_state`, renders email templates, dispatches through Azure Communication Services. |
| **Pricing Sync Function** on Azure Functions (Timer-triggered, Flex Consumption) | Refreshes pricing catalog from Azure Retail Prices API daily. |
| **Azure Communication Services (Email)** | Sends transactional email to end users for threshold and spike notifications via a verified sender domain. |
| Azure Cache for Redis | Atomic reservation counters, TTL locks, idempotency key dedup, JWKS cache. |
| Azure Cosmos DB (NoSQL) | Durable user budgets, request ledger, settlement history, reconciliation queue state. |
| Azure App Configuration | Deployment profiles, routing metadata, feature flags, kill switches. |
| Azure Service Bus | Settlement and reconciliation event queues. |
| Azure Key Vault | HMAC signing key for reservation tokens; certificates. |
| Azure AI Foundry | Model inference for approved deployments. |
| Application Insights / Log Analytics | Telemetry, KrakenD access logs, distributed traces (W3C trace context propagated through KrakenD, PreCheck Service, and Functions). |

## Integration Points

| Integration | Purpose | Protocol / Notes |
| --- | --- | --- |
| Client → KrakenD | Public API access | HTTPS with bearer token + `Idempotency-Key` header |
| KrakenD → PreCheck Service | Authorize and reserve | HTTPS over Container Apps internal ingress, mTLS or Managed Identity bearer token |
| PreCheck Service → Entra JWKS | JWT signature validation | HTTPS, JWKS cached in Redis with 1-hour TTL |
| PreCheck Service → App Configuration | Read deployment and policy config | Managed Identity, in-memory snapshot refreshed every 30s |
| PreCheck Service → Redis | Reserve and release budget | Managed Identity (Entra auth for Redis), Lua scripts for atomicity |
| PreCheck Service → Cosmos DB | Persist budget and request ledger data | Managed Identity, NoSQL SDK with partition key `/user_id` |
| PreCheck Service → Key Vault | Fetch HMAC signing key | Managed Identity, cached in memory for instance lifetime |
| KrakenD → Azure AI Foundry | Model inference | HTTPS, streaming (SSE) supported |
| KrakenD → Service Bus | Emit settlement events | KrakenD HTTP backend with Managed Identity SAS |
| Settlement / Reconciliation Functions → Cosmos DB | Update ledger state | Managed Identity |
| Settlement Function → Service Bus (`notifications` topic) | Enqueue threshold and spike notification commands | Managed Identity |
| Notification Function → Cosmos DB | Update `notification_state` for at-most-once delivery | Managed Identity, optimistic concurrency via ETag |
| Notification Function → Azure Communication Services | Send email | Managed Identity (or Key Vault–stored connection string until MI is supported), verified sender domain |
| Pricing Sync Function → Azure Retail Prices API | Refresh pricing catalog | HTTPS, anonymous (public API) |
| All services → Application Insights | Telemetry | OpenTelemetry SDK with W3C trace context |

## Security & Privacy

- KrakenD must terminate TLS using a certificate stored in Key Vault and rotated automatically.
- The PreCheck Service is the **only** component authorized to issue reservation tokens; the HMAC signing key is never exposed to KrakenD's config.
- KrakenD validates the HMAC signature on the reservation token returned by the PreCheck Service before any forward, preventing forged approval injection.
- The PreCheck Service runs in a Container Apps environment with internal-only ingress; KrakenD is the only caller. No public route to the PreCheck Service is exposed.
- All service-to-service Azure access must use Managed Identity. Connection strings with embedded secrets are forbidden except where Azure does not yet support Managed Identity.
- The platform must use Microsoft Entra ID as the authoritative source of end-user identity.
- Prompts and responses must not be logged in plaintext by default. Only metadata (token counts, model name, status, latency, user ID, request ID) may be retained.
- User budget and request ledger data must be encrypted at rest (Cosmos DB encryption + customer-managed keys optional) and in transit.
- KrakenD logs must redact `Authorization` headers, reservation tokens, and any request body fields.
- Notification email payloads must never contain prompt content, response content, or full request identifiers; only aggregate spend metrics and the user-facing percentage are permitted.
- The user email address used for notifications must be sourced from the Entra ID claim (`upn` or `mail`) at notification time; it must not be stored long-term outside transient `notification_state` records keyed by user `oid`.
- Email-bound `notification_state` records must be retained only for the active billing period plus one month for audit, then purged.
- Production deployments should place Redis, Cosmos DB, Key Vault, App Configuration, and the Foundry endpoint behind Private Endpoints when enterprise network posture requires it.
- API error responses must clearly distinguish: `401 unauthenticated`, `403 forbidden`, `402 budget_exhausted`, `429 upstream_throttled`, `503 upstream_unavailable`.

---

# 5. Risks & Roadmap

## Phased Rollout

### MVP
- Single Azure region.
- KrakenD on Azure Container Apps with public HTTPS ingress and one or two approved Foundry deployments.
- PreCheck Service on Azure Container Apps with internal ingress, min 2 always-warm replicas.
- Hard monthly per-user budget enforcement via PreCheck Service + Redis atomic reservations.
- Streaming support for chat-completion-style workflows with `include_usage` injection.
- Durable Cosmos DB ledger with full state machine (`received → settled` plus reconciliation states).
- Async Settlement Function on Azure Functions (Flex Consumption) via Service Bus.
- Pricing Sync Function on a daily timer trigger.
- 80% budget threshold email notification (single fire per billing period) and rule-based consumption-rate spike notification with 30-minute cooldown, dispatched through Azure Communication Services.
- Application Insights traces and dashboards for budget denials, reservation latency, settlement lag, and notification dispatch outcomes.

### v1.1
- Operator read API for user budget state and reconciliation backlog.
- Hot-reload of pricing catalog via App Configuration sentinel keys.
- Automated anomaly detection (sudden spike in denials, settlement lag, reconciliation depth).
- Additional Foundry deployments in the same region with model-specific budget multipliers.
- KrakenD and PreCheck Service autoscaling rules in Container Apps tuned against p95 latency and concurrent-request KEDA scalers.
- Configurable secondary threshold notification (e.g., 95%) and per-user opt-out preference.

### v2.0
- Multi-region active-active with region-aware routing and per-region Redis with Cosmos DB multi-write.
- Optional user-facing remaining-budget API and minimal dashboard.
- Support for non-token charges (Code Interpreter sessions, file search storage, vector storage).
- Enterprise chargeback alignment with contracted price sheets or Azure billing exports.
- Replace HMAC reservation tokens with short-lived JWTs signed by Key Vault if cross-region trust is needed.
- Multi-channel notifications (Microsoft Teams, Slack, webhooks) and ML-based spike detection that learns per-user usage patterns.

## Technical Risks

- **KrakenD plugin maturity for streaming usage capture:**
    - Capturing the terminal SSE `usage` event from a streamed response requires a custom KrakenD Lua/Go plugin; off-the-shelf modules may not parse SSE event boundaries reliably.
    - **Mitigation:** Build and unit-test a dedicated KrakenD response plugin against a fixture corpus of Foundry SSE streams before MVP cutover. Fall back to `reconcile_pending` on parse failure.

- **PreCheck Service scale-out lag under burst traffic:**
    - Container Apps replica scale-out is faster than Functions cold start but is not instantaneous; a sudden RPS burst can still saturate existing replicas before new ones come online.
    - **Mitigation:** Configure Container Apps with min 2 replicas, scale rule on concurrent requests (e.g., target 50 concurrent per replica), and pre-provision headroom for known traffic windows. Load-test against the 300 ms p95 SLO before each release.

- **Pricing drift:**
    - Public retail pricing may not match billed enterprise rates.
    - **Mitigation:** Maintain an internal pricing catalog in Cosmos with override capability and finance-reviewed updates; never write retail prices directly into the ledger.

- **Missing usage on partial failures:**
    - Stream interruptions or provider faults may leave actual usage uncertain.
    - **Mitigation:** Quarantine ambiguous requests in `reconcile_pending` and repair asynchronously using Azure billing data; never auto-refund.

- **Upstream Azure AI Foundry throttling:**
    - The gateway can pass budget pre-check and still receive 429 or 503 from Foundry.
    - **Mitigation:** Separate user-budget denial (402) from provider-throttle handling (429) in logs and alerts; release the Redis reservation on confirmed upstream rejection.

- **Reservation and ledger consistency:**
    - A mismatch between Redis (fast, ephemeral) and Cosmos (durable, slower) can create settlement complexity.
    - **Mitigation:** Treat Cosmos DB as the durable source of truth; Redis is a derived hot cache. Run a nightly reconciliation Function that recomputes Redis counters from Cosmos ledger.

- **KrakenD as single point of failure:**
    - All traffic flows through KrakenD.
    - **Mitigation:** Run at least 3 KrakenD replicas on Container Apps across availability zones; health-probe both the KrakenD process and its ability to reach the PreCheck Service.

- **Service Bus settlement lag:**
    - If the settlement Function falls behind, Redis reservations remain held longer than necessary, blocking legitimate user traffic.
    - **Mitigation:** Set reservation TTL to a generous value (5 min); alert on Service Bus queue depth > 1000 or oldest message age > 60s; scale the settlement Function on queue depth.

- **Notification floods and false positives:**
    - A noisy spike rule or duplicate Service Bus deliveries could spam users and erode trust in the alert.
    - **Mitigation:** At-most-once threshold delivery via `notification_state` ETag concurrency; per-user 30-minute spike cooldown; platform-wide kill switch in App Configuration; mandatory false-positive rate evaluation before each rule change. Monitor a `notifications_sent` counter and alert when it deviates from baseline.

- **Email deliverability:**
    - Spam filtering, sender reputation, or Communication Services outages could cause notifications to be lost silently.
    - **Mitigation:** Use a verified sender domain with SPF/DKIM/DMARC; record dispatch outcome (queued, sent, delivery-reported, bounced) on the `notification_state` document; alert on bounce rate > 2% or send failure rate > 1% over a 1-hour window; design fallback to operator dashboards so loss of email never silently disables the user-facing safety net.

- **PII surface in notifications:**
    - Email payloads or `notification_state` records could leak prompt content or excess identity data if templates regress.
    - **Mitigation:** Lock email templates behind code review, add a unit-test assertion that template variables exclude prompt and response fields, and bound retention of `notification_state` to billing period + 1 month.

- **Scope expansion pressure:**
    - Requests for dashboards, multi-region failover, or invoice-exact chargeback can delay delivery of the core control plane.
    - **Mitigation:** Enforce MVP non-goals; phase advanced capabilities after hard budget enforcement is stable in production.
