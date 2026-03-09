# Track B — Middle: Strategic Analysis for SaaS Integration Platform

> **Context:** Early-stage SaaS product that helps online merchants connect their store with external services (shipping, payment, notification, etc.)

---

## Part 1: Risks & Pain Points

### 1.1. Integration Reliability Risks

| Risk | Description | Severity |
|------|-------------|----------|
| **Third-party API downtime** | External services (shipping, payment) can go down at any time without warning | High |
| **API breaking changes** | Providers change API versions without notice or deprecate endpoints | High |
| **Data inconsistency** | Order status out of sync between store and external service (e.g., payment charged but order not confirmed) | High |
| **Rate limiting** | Provider throttles requests, impacting high-volume merchants | Medium |
| **Timeout cascading** | One slow service drags down the entire system | High |

**Standard handling process:**

```
[Incoming request]
  → [Circuit Breaker checks service state]
    → OPEN: return cached data / fallback response
    → CLOSED: call API normally
      → Success: update state, return result
      → Failure:
        → Retry with exponential backoff (max 3 attempts)
        → Still failing: push to Dead Letter Queue
        → Alert team + notify merchant
        → Worker job auto-retries at 5/15/60 min intervals
```

### 1.2. Data & Security Risks

| Risk | Description | Mitigation |
|------|-------------|------------|
| **Credential leaking** | Merchant API keys/tokens exposed | Encrypt at-rest (AES-256), never log credentials, vault management |
| **Webhook spoofing** | Attacker forges webhooks pretending to be a provider | Verify signature on every webhook, whitelist IP if supported |
| **PII exposure** | Customer data (name, address, phone) leaked through logs or error messages | Sanitize logs, mask PII, GDPR compliance from day one |
| **Stale tokens** | OAuth tokens expire but are not auto-refreshed | Auto-refresh middleware, alert on refresh failure |

**Security checklist for every integration:**

```
1. Credentials MUST be stored in encrypted vault (no plain-text env vars)
2. Every webhook MUST have signature verified before processing
3. Every outbound API call MUST go through HTTPS
4. Logs MUST be sanitized: mask API keys, PII
5. Token refresh MUST run automatically before expiry (10% TTL buffer)
6. Each merchant has isolated credentials — no sharing across accounts
```

### 1.3. Operations & Scale Risks

| Risk | Description | When it happens |
|------|-------------|-----------------|
| **Thundering herd** | Many merchants sync simultaneously (e.g., after downtime recovery) | At >100 merchants |
| **Message queue overflow** | Queue fills up due to prolonged provider outage | When provider is down >2 hours |
| **Schema drift** | Data model changes constantly as new integrations are added | From the 5th integration onward |
| **Monitoring blind spots** | No visibility into which integration is failing for which merchant | From day one if not invested in |

### 1.4. Integration Design Risks

| Risk | Description | Consequence |
|------|-------------|-------------|
| **Tight coupling with provider** | Code calls provider API directly, business logic mixed with API call logic. No abstraction layer. | Changing 1 provider = editing everywhere. Cannot swap providers easily. |
| **No standard data model** | Each integration uses its own model (e.g., shipping provider A uses "tracking_number", B uses "waybill_code"). No shared canonical model. | Must write separate mapping for each pair, increases bugs and maintenance effort. |
| **Lack of versioning strategy** | When provider switches API v1 → v2, no way to support both versions in parallel for different merchants. | Forced to migrate all merchants at once → high risk, downtime. |
| **Unstandardized webhook design** | Each integration handles webhooks differently: different parsing, validation, and storage. | Duplicated code, hard-to-find bugs, difficult to test. |
| **Missing idempotency by design** | Idempotency not designed in from the start → retries or re-delivered webhooks cause duplicate data. | Double charges, duplicate shipments, duplicate emails — directly impacting merchants. |
| **No contract testing** | No tests verifying whether provider API has changed vs. expected schema. | Breaking changes discovered only after merchants are already affected, not proactive. |

### 1.5. Observability Risks

| Risk | Description | Consequence |
|------|-------------|-------------|
| **Missing distributed tracing** | Requests traverse multiple layers (API → queue → worker → external API) but no trace ID end-to-end. | Cannot trace a single request from start to finish, debugging is extremely difficult. |
| **Insufficient or wrong metrics** | Only monitor server-level (CPU, RAM), not business-level (success/failure per provider, latency per integration). | Cannot tell which integration is degrading until a merchant complains. |
| **Unstructured logs** | Free-text logs, not structured (JSON). No context attached (merchant_id, integration, operation). | Manual log grepping, hours spent finding root cause. |
| **Alerting without context** | Alert only says "high error rate" but doesn't specify: which provider, which merchant, which operation. | On-call must investigate from scratch, increasing MTTR. |
| **No per-integration health check** | Cannot distinguish: is our system down or is the provider down? | Time wasted debugging in the wrong direction. Merchant loses trust because nobody knows who's at fault. |
| **Incomplete audit trail** | No full record of: who changed what, when, with what result. | Cannot trace back during disputes (e.g., merchant says they paid but system says they didn't). |

### 1.6. Multi-Tenant SaaS Risks

| Risk | Description | Consequence |
|------|-------------|-------------|
| **Noisy neighbor** | One high-volume merchant (e.g., flash sale at 10k orders/hour) consumes all resources, affecting every other merchant. | Small merchants experience slowness or timeouts despite no fault of their own. Mass churn. |
| **Weak data isolation** | Code bugs or unfiltered queries → merchant A sees merchant B's data. | Severe security violation, reputation damage, potential legal action. |
| **Credential cross-contamination** | Using merchant A's API key to call API for merchant B. | Orders created under wrong account, data mixed up on the provider side. |
| **Missing per-tenant rate limiting** | No resource limits per merchant → one abusive merchant affects the entire system. | Same as noisy neighbor but caused by intentional or misconfigured tenant. |
| **Tenant configuration drift** | Each merchant has different config (webhook URL, field mapping, retry settings) but no centralized management. | Wrong config → integration malfunctions, hard to debug because each tenant is different. |
| **Usage tracking & billing** | Cannot track how many API calls, bandwidth, or operations each merchant uses. | Cannot implement usage-based pricing, cannot identify most resource-intensive merchants. |
| **Tenant onboarding/offboarding** | When a merchant leaves: credentials not revoked, webhooks still active, data not cleaned up. | Zombie connections consume resources, security risk from stale credentials. |

### 1.7. Product & Business Risks

| Risk | Description |
|------|-------------|
| **Integration breadth vs depth** | Supporting many providers but each one shallowly → merchants unsatisfied |
| **Merchant onboarding friction** | Complex integration setup → high churn |
| **Provider dependency** | Provider changes pricing/terms → impacts entire merchant base |
| **Support burden** | Every integration failure becomes a support ticket → team exhaustion |

### 1.8. Pain Points — By Stakeholder Perspective

Unlike risks (things that **could** happen), pain points are problems **that are happening or are near-certain to happen** at this stage of the product.

#### A. Merchant Pain Points (End Users)

| Pain Point | Detailed Description | Direct Consequence |
|------------|---------------------|-------------------|
| **Complex, time-consuming setup** | Merchant must find API keys, configure webhook URLs, map fields between store and provider. No clear step-by-step guide. | Abandonment mid-setup, churn at onboarding. Low conversion rate. |
| **No visibility into integration health** | After setup, merchant has no way to know if the connection is working. Only discovers failure when orders are already lost. | Lost revenue, lost trust. Merchant goes back to manual processes. |
| **Errors occur but are incomprehensible** | Technical error messages ("timeout", "401 unauthorized") — merchant doesn't know what to do. | Creates support ticket, waits for help, business is interrupted. |
| **Data mismatch between systems** | Order shows "delivered" on shipping provider but still "processing" on the store. Or payment charged but order not confirmed. | Merchant must reconcile manually, time-consuming, error-prone. |
| **No way to manually retry/fix** | When an operation fails (e.g., creating a shipment), merchant has no "retry" button or way to resolve it without contacting support. | Completely dependent on support team, creates bottleneck. |
| **Missing activity history** | No log/history for merchant to review: what synced, what failed, when. | Cannot self-debug, does not trust the system. |

#### B. Development Team Pain Points (Dev & Ops)

| Pain Point | Detailed Description | Direct Consequence |
|------------|---------------------|-------------------|
| **Every integration is a "snowflake"** | Each provider has different API, different auth, different error format. No common pattern → each integration written from scratch. | 2-3 weeks per integration, code hard to maintain, bugs repeat. |
| **Debugging integration failures is very hard** | Errors can come from many sources: network, provider, data format, expired credentials. No structured logs → searching for a needle in a haystack. | High MTTR, devs spend time debugging instead of building features. |
| **No reliable test environment** | Provider sandboxes often differ from production, or don't exist. Cannot reproduce production bugs. | Shipping code without confidence, bugs leak to production. |
| **On-call exhaustion** | Every integration failure = alert + merchant complaint. Small team, each person on-call frequently. Alert fatigue. | Burnout, declining code quality, turnover risk. |
| **No global visibility** | No aggregated dashboard: how many merchants use which integration, health status, how many operations pending. | Decisions based on gut feeling, not data. |

#### C. Business/Product Pain Points

| Pain Point | Detailed Description | Direct Consequence |
|------------|---------------------|-------------------|
| **Slow pace of adding new integrations** | Merchant requests provider X but must wait 2-4 weeks. Competitor has it first → lost customer. | Lost competitive advantage, slower GTM (go-to-market). |
| **High churn at onboarding stage** | 40-60% merchants abandon during first integration setup (estimated for early-stage product). | High CAC (customer acquisition cost) but low LTV. |
| **Support cost doesn't scale** | Each new merchant = additional support load. Small team cannot support 1:1 as merchant base grows. | Either support quality drops or must hire more → margins shrink. |
| **Hard to measure ROI per integration** | Cannot tell which integration brings the most value, where to invest next. | Suboptimal resource allocation. |
| **Third-party provider dependency** | Provider changes API, raises prices, or shuts down → impacts all merchants using that provider. We don't control it. | Major business risk with no contingency plan. |

#### D. Summary: Pain Points Matrix by Impact & Frequency

```
              High frequency                   Low frequency
            +-----------------------------+-----------------------------+
            |                             |                             |
 High       |  [CRITICAL - Fix now]       |  [IMPORTANT - Plan ahead]   |
 impact     |  - Data mismatch between    |  - Provider shuts down      |
            |    systems                  |  - API breaking changes     |
            |  - Merchant unaware of      |  - Provider price increase  |
            |    failures                 |                             |
            |  - Hard to debug            |                             |
            |    integrations             |                             |
            +-----------------------------+-----------------------------+
            |                             |                             |
 Low        |  [MODERATE - Improve        |  [LOW - Monitor]            |
 impact     |   gradually]                |  - Schema drift             |
            |  - Complex setup            |  - Rate limit hit           |
            |  - Every integration is a   |                             |
            |    snowflake                |                             |
            |  - Alert fatigue            |                             |
            |                             |                             |
            +-----------------------------+-----------------------------+
```

**Prioritization principle:** Address CRITICAL first, then IMPORTANT, then MODERATE. LOW is monitor-only, no action needed yet.

---

## Part 2: Improvement Priorities for the Next 2-3 Months

### Month 1: Foundation of Reliability

**Thinking before starting:**

Why must Month 1 be about reliability instead of adding features or new integrations?

- This is a SaaS integration product — the core value proposition is "data goes to the right place, at the right time, without loss." If a merchant loses 1 order because an integration failed and the system didn't retry or notify them → that merchant will go back to doing things manually. There is no second chance.
- At the early stage, every lost merchant is expensive (high CAC, small base). Retaining existing merchants matters more than acquiring new ones.
- Small team → not enough people to handle incidents AND build features simultaneously. If the foundation isn't solid, the team gets pulled into constant firefighting → velocity drops to zero.
- Multi-tenant isolation must be done early because fixing it later is very expensive: schema migrations, query refactoring, auditing every code path. The more data, the harder it gets.

Therefore, Month 1 focuses on 3 pillars: **reliable error handling (P1)**, **tenant isolation (P2)**, **seeing problems when they happen (P3)**.

#### Priority 1: Retry, Rate Limiting & Backpressure Framework

**Why:** This determines whether merchants will trust the product. One lost order = one lost merchant. At the same time, traffic must be controlled to avoid provider blocks or one merchant affecting the entire system.

```
Request Processing Architecture:
+-------------------------------------------------------------+
|                    Integration Request                        |
+-------------------------------------------------------------+
|  Layer 1: Per-Tenant Rate Limiter                            |
|  - Each merchant has its own quota (e.g., 100 req/min)       |
|  - Over quota -> queue (not reject immediately)              |
|  - Priority queue: payment > shipping > notification         |
|  - Merchant dashboard shows usage vs quota                   |
|                                                              |
|  Layer 2: Provider Rate Limiter                              |
|  - Respect provider rate limits (read from response          |
|    headers: X-RateLimit-Remaining, Retry-After)              |
|  - Global limit per provider (shared across tenants)         |
|  - When approaching limit -> slow down, don't wait to be     |
|    rejected                                                  |
|                                                              |
|  Layer 3: Backpressure & Circuit Breaker                     |
|  - Track failure rate per provider (60s sliding window)      |
|  - Threshold: >50% failure -> OPEN circuit                   |
|  - Half-open check: 1 request every 30s                      |
|  - When OPEN: return cached/fallback                         |
|  - Queue depth monitoring: if queue > threshold              |
|    -> reject new requests with backpressure signal           |
|  - Slow-start on recovery: don't burst immediately           |
|                                                              |
|  Layer 4: Retry with Backoff                                 |
|  - Attempt 1: immediately                                    |
|  - Attempt 2: after 1s + jitter                              |
|  - Attempt 3: after 4s + jitter                              |
|  - No retry for: 400, 401, 403, 422                          |
|                                                              |
|  Layer 5: Dead Letter Queue                                  |
|  - After 3 failed retries -> into DLQ                        |
|  - Background worker retry: 5min, 15min, 1h, 6h             |
|  - After 24h still failing -> alert team                     |
|  - Dashboard for merchant to see pending operations          |
|                                                              |
|  Layer 6: Idempotency                                        |
|  - Each operation has a unique idempotency key               |
|  - Prevent duplicates: payment charges, order creation       |
|  - TTL for idempotency key: 48 hours                         |
+-------------------------------------------------------------+
```

**Specific deliverables:**
- [ ] Per-tenant rate limiter (token bucket or sliding window)
- [ ] Provider rate limit tracker (read headers, auto-throttle)
- [ ] Backpressure mechanism: reject gracefully when overloaded
- [ ] Retry middleware shared across all integrations
- [ ] Circuit breaker per-provider
- [ ] Dead Letter Queue + processing worker
- [ ] Idempotency key for every write operation

#### Priority 2: Multi-Tenant Isolation

**Why:** This is multi-tenant SaaS — without isolation from the start, one large merchant can crash the system for everyone, or worse, data leaks between tenants.

```
Multi-tenant isolation layers:

+-------------------------------------------------------------+
|  1. Data Isolation                                           |
|  - Every DB query MUST include tenant_id in WHERE clause     |
|  - DB-level: Row-Level Security (RLS) for PostgreSQL,        |
|    or middleware filter                                       |
|  - Index on tenant_id for every table                        |
|  - Test: query without tenant_id -> block + alert            |
|                                                              |
|  2. Credential Isolation                                     |
|  - Each merchant has its own vault namespace                 |
|  - Never share credentials between merchants                |
|  - Key format: vault/{tenant_id}/{integration}/{key}         |
|                                                              |
|  3. Resource Isolation                                       |
|  - Per-tenant rate limiting (see Priority 1)                 |
|  - Per-tenant queue/worker isolation (logical)               |
|  - Noisy neighbor detection: alert when 1 tenant             |
|    consumes >X% of total resources                           |
|  - Fair scheduling: round-robin across tenants               |
|                                                              |
|  4. Execution Isolation                                      |
|  - Timeout per-tenant per-operation                          |
|  - Tenant context propagation across all layers              |
|  - Tenant A's errors MUST NOT cascade to tenant B            |
+-------------------------------------------------------------+
```

**Specific deliverables:**
- [ ] Tenant context middleware (inject tenant_id into every request)
- [ ] DB query guard: block queries missing tenant_id
- [ ] Per-tenant credential namespace in vault
- [ ] Noisy neighbor detection + alerting
- [ ] Per-tenant resource usage tracking

#### Priority 3: Metrics & Observability System

**Why:** Logs + alerts are not enough. Quantitative metrics are needed to know whether the system is healthy or degrading before merchants complain.

```
Observability Stack:

+- Metrics (Counters, Histograms, Gauges) --------------------+
|                                                              |
|  Per-Integration Metrics:                                    |
|  - integration_request_total{provider, operation,            |
|    status, tenant_id}                           [Counter]    |
|  - integration_request_duration_ms{provider,                 |
|    operation}                                 [Histogram]    |
|  - integration_circuit_state{provider}          [Gauge]      |
|  - integration_dlq_depth{provider}              [Gauge]      |
|                                                              |
|  Per-Tenant Metrics:                                         |
|  - tenant_api_calls_total{tenant_id, integration}            |
|  - tenant_error_rate{tenant_id, integration}                 |
|  - tenant_quota_usage{tenant_id}                [Gauge]      |
|                                                              |
|  Webhook Metrics:                                            |
|  - webhook_received_total{provider}                          |
|  - webhook_processing_duration_ms{provider}                  |
|  - webhook_duplicate_total{provider}                         |
|  - webhook_failed_total{provider, reason}                    |
|                                                              |
|  System Metrics:                                             |
|  - queue_depth{queue_name}                                   |
|  - worker_processing_rate{worker}                            |
|  - credential_expiry_days{tenant_id, integration}            |
+--------------------------------------------------------------+

+- Distributed Tracing ----------------------------------------+
|  - Trace ID end-to-end: API -> Queue -> Worker               |
|    -> External API -> Webhook                                |
|  - Correlation: request_id + trace_id + tenant_id            |
|  - Span per layer: auth, serialize, HTTP call,               |
|    parse response                                            |
+--------------------------------------------------------------+

+- Dashboards -------------------------------------------------+
|  1. System Overview: health of all providers                 |
|  2. Per-Provider: latency, error rate, throughput            |
|  3. Per-Tenant: usage, errors, quota                         |
|  4. Alerts: active incidents, DLQ depth                      |
|  5. Business: operations/day, active merchants               |
+--------------------------------------------------------------+
```

**Specific deliverables:**
- [ ] Metrics collector (Prometheus or equivalent)
- [ ] Trace ID propagation middleware
- [ ] 5 basic dashboards (system, provider, tenant, alerts, business)
- [ ] Structured logging with correlation IDs

**Alert rules:**

| Condition | Action | Channel |
|-----------|--------|---------|
| Error rate > 10% in 5 min for 1 provider | Alert team | Slack #incidents |
| One merchant has > 5 failed operations/hour | Alert + notify merchant | Slack + Email |
| DLQ size > 100 messages | Alert team | Slack #incidents + PagerDuty |
| Circuit breaker OPEN | Alert team + status page update | Slack + Status page |
| Credential expiry < 7 days | Alert + notify merchant | Email + Dashboard |
| Tenant consuming > 30% total throughput | Alert team | Slack #ops |

---

### Month 2: Data Integrity & Provider Management

**Thinking before starting:**

After Month 1, the system has: retry on failure, circuit breaker when provider dies, per-tenant rate limiting, metrics to see problems. What's the next question?

- Retry and circuit breaker solve "what to do when things fail," but not "how to detect failure BEFORE merchants are affected" → need proactive health monitoring.
- No matter how good retry is, data can still drift (network partitions, bugs, race conditions). Merchant complains "shipment shows 'delivered' on provider but 'in transit' in our system" → need reconciliation to detect and fix proactively.
- Credentials are a single point of failure: token expires = integration completely dead. But it dies SILENTLY — no 500 error, just continuous 401s. Without credential lifecycle management, developers have to check manually.
- Webhooks are the most important channel for receiving data from providers. If Month 1 handled outbound (our calls out), Month 2 must handle inbound (provider calls in).

Month 2 priority logic: **detect early (P4)** → **fix data drift (P5)** → **prevent credential death (P6)** → **receive data reliably (P7)**.

#### Priority 4: Provider Health Monitoring

**Why:** Distinguishing "our system is broken" vs. "provider is broken" is critical. We can't fix what we don't control, but we must know so we can communicate correctly to merchants.

```
Provider Health System:

  +- Active Health Check (runs every 30s) ----------------+
  |  - Call provider health/ping endpoint                  |
  |  - Measure latency, check response format              |
  |  - Detect degradation before it impacts merchants      |
  |    (proactive, don't wait for failures)                |
  |  - Results -> update circuit breaker state             |
  +--------------------------------------------------------+

  +- Passive Health Check (from real traffic) -------------+
  |  - Track success/failure rate from actual calls        |
  |  - Sliding windows: 1 min, 5 min, 1 hour              |
  |  - Detect: latency trending upward                     |
  |  - Compare against baseline to detect anomalies        |
  +--------------------------------------------------------+

  +- Provider Status Aggregation --------------------------+
  |  - Subscribe to provider status page (RSS/API)         |
  |  - Combine: active + passive + external status         |
  |  - States: HEALTHY / DEGRADED / DOWN                   |
  |  - Auto actions per state:                             |
  |      DEGRADED -> increase timeout, reduce concurrency  |
  |      DOWN -> open circuit, notify merchants            |
  +--------------------------------------------------------+

  +- Contract Testing (runs daily) ------------------------+
  |  - Call sandbox API with known inputs                  |
  |  - Verify response schema matches expected             |
  |  - Detect breaking changes early                       |
  |  - Alert if schema drift detected                      |
  +--------------------------------------------------------+
```

**Specific deliverables:**
- [ ] Active health check scheduler per provider
- [ ] Passive health tracking from real traffic metrics
- [ ] Provider status page integration
- [ ] Contract test suite for each provider (sandbox)
- [ ] Auto-action rules based on provider state

#### Priority 5: Data Reconciliation Jobs

**Why:** Even with retry + idempotency, data can still drift (network partition, bugs, provider errors). Need a mechanism to detect and fix proactively, not wait for merchant complaints.

```
Data Reconciliation System:

  +- Scheduled Reconciliation (hourly/daily) --------------+
  |                                                        |
  |  1. Pull data from provider API (e.g., list shipments) |
  |  2. Compare with data in our system                    |
  |  3. Classify differences:                              |
  |     - MISSING_LOCAL: exists at provider, not in ours   |
  |       -> Auto-sync into our system                     |
  |     - MISSING_REMOTE: exists in ours, not at provider  |
  |       -> Alert, possibly recreate or flag as error     |
  |     - STATUS_MISMATCH: different statuses              |
  |       -> Use provider as source of truth               |
  |     - DATA_CONFLICT: both sides differ, needs review   |
  |       -> Queue for manual review                       |
  |                                                        |
  |  4. Log every reconciliation change                    |
  |  5. Dashboard: diff count per provider per day         |
  +--------------------------------------------------------+

  +- On-Demand Reconciliation -----------------------------+
  |  - Merchant can trigger manual sync                    |
  |  - After incidents -> run reconciliation for all       |
  |    affected merchants                                  |
  |  - Scope: per-merchant or per-provider                 |
  +--------------------------------------------------------+
```

**Specific deliverables:**
- [ ] Reconciliation worker per integration type
- [ ] Diff engine: compare local vs remote data
- [ ] Auto-fix for MISSING_LOCAL and STATUS_MISMATCH
- [ ] Manual review queue for DATA_CONFLICT
- [ ] Reconciliation report dashboard
- [ ] Merchant-triggered sync button

#### Priority 6: Credential Lifecycle Management

**Why:** Credentials (API keys, OAuth tokens) are the "keys" to the connection. If they expire undetected → integration dies silently → merchant loses orders.

```
Credential Lifecycle:

  +- Storage ----------------------------------------------+
  |  - Encrypted vault (AES-256 at rest)                   |
  |  - Namespace: {tenant_id}/{integration}/{key}          |
  |  - Access: integration worker only, read-only          |
  |  - Audit log: who accessed which credential, when      |
  +--------------------------------------------------------+

  +- Monitoring & Rotation --------------------------------+
  |  - Track expiry date for every credential              |
  |  - Alert: 30 days, 7 days, 1 day before expiry         |
  |  - OAuth tokens: auto-refresh before expiry            |
  |    (10% TTL buffer)                                    |
  |  - API keys: notify merchant to rotate                 |
  |  - Failed refresh -> block integration +               |
  |    notify merchant immediately                         |
  +--------------------------------------------------------+

  +- Revocation & Cleanup --------------------------------+
  |  - Merchant disconnect -> revoke credentials           |
  |    immediately                                         |
  |  - Merchant churn -> schedule cleanup after 30         |
  |    days (grace period)                                 |
  |  - Detected compromise -> emergency revoke +           |
  |    notify merchant + log                               |
  |  - Zombie credential scan: weekly job detects          |
  |    credentials with no active merchant                 |
  +--------------------------------------------------------+
```

**Specific deliverables:**
- [ ] Credential vault with per-tenant namespace
- [ ] Expiry tracker + multi-level alerts (30d, 7d, 1d)
- [ ] OAuth auto-refresh middleware
- [ ] Disconnect/cleanup flow when merchant leaves
- [ ] Zombie credential scanner (weekly cron)
- [ ] Audit log for every credential access

#### Priority 7: Webhook Processing Pipeline

**Why:** Webhooks are the primary channel for receiving updates from providers. Lost webhook = lost data = merchant loses money.

```
Webhook Processing Flow:

  [Provider sends webhook]
        |
        v
  +- Receive & Validate ---------------------------+
  |  1. Verify signature/HMAC                       |
  |  2. Check timestamp (reject >5 min old)         |
  |  3. Deduplicate by webhook ID                    |
  |  4. Return 200 OK IMMEDIATELY                    |
  +--------------------------------------------------+
               |
               v
  +- Queue (Async Processing) ---------------------+
  |  - Persist raw webhook payload to DB            |
  |  - Enqueue for processing                       |
  |  - If queue full: write to overflow store       |
  +--------------------------------------------------+
               |
               v
  +- Process ----------------------------------------+
  |  1. Parse & validate payload                     |
  |  2. Map to canonical data model                  |
  |  3. Update merchant data                         |
  |  4. Trigger downstream actions                   |
  |  5. Mark webhook as processed                    |
  +--------------------------------------------------+

  Critical rules:
  - ALWAYS return 200 before processing
  - ALWAYS persist raw payload before processing
  - ALWAYS deduplicate
  - Retry processing: 3 attempts with backoff
```

---

### Month 3: Developer Velocity & Operational Maturity

**Thinking before starting:**

After 2 months, the system is reliable: retry, isolation, monitoring, reconciliation, credential management, webhook pipeline. Merchants can trust it. What's the next problem?

- The team starts getting more requests for new integrations (new shipping providers, new payment gateways). But each integration still takes 2-3 weeks because it's written from scratch → DOESN'T SCALE with a small team.
- Looking back at the 3-5 integrations already built: 70% of the logic is identical (retry, auth, error handling, logging), only 30% is provider-specific. But without abstraction → copy-paste → bug fixed in one place but forgotten elsewhere.
- Each provider calls the same thing by different names (tracking_code vs waybill_no vs shipment_id) → business logic is tangled with mapping logic → hard to read, hard to test.
- Each merchant's config is different but currently managed by... what? Env vars? Unstructured DB rows? → Config errors = integration failures that nobody understands.
- Testing is... manual? Every sandbox is different from production → ship code and pray.

Month 3 is about **investing in long-term development velocity**: standardize data model (P8) → standardize config (P9) → standardize testing (P10) → wrap everything into an SDK (P11) → control operational costs (P12). After Month 3, adding a new integration takes 3-5 days instead of 2-3 weeks.

#### Priority 8: Canonical Data Model

**Why:** Each provider uses different terminology and data structures. Without a shared model, every integration is a "snowflake" — costly effort, prone to bugs, hard to extend.

```
Canonical Model Architecture:

  Provider A (GHN)          Provider B (GHTK)
  +--------------+          +--------------+
  | tracking_code|          | waybill_no   |
  | status: 3    |          | state: "DONE"|
  | receiver_name|          | customer_name|
  +------+-------+          +------+-------+
         |    Adapter/Mapper       |
         +----------+--------------+
                    |
                    v
  +- Canonical Shipment Model ---------------------+
  |  tracking_number: string                        |
  |  status: CREATED|PICKED_UP|IN_TRANSIT           |
  |          |DELIVERED|FAILED|RETURNED              |
  |  recipient_name: string                         |
  |  estimated_delivery: datetime                   |
  |  events: [{time, status, location}]             |
  +-------------------------------------------------+

  Principles:
  1. Business logic ONLY works with canonical model
  2. Provider <-> canonical mapping lives in adapter
  3. Adding a new provider = writing a new adapter,
     NOT modifying business logic
  4. Canonical model has versioning (v1, v2...)
  5. One canonical model per domain:
     - Shipment (shipping integrations)
     - Payment (payment integrations)
     - Notification (email/SMS integrations)
     - Product (catalog sync integrations)
```

**Specific deliverables:**
- [ ] Canonical model for Shipment, Payment, Notification
- [ ] Adapter interface + implementation for each existing provider
- [ ] Validation layer: canonical model must be valid before persisting
- [ ] Migration path for legacy data → canonical format

#### Priority 9: Configuration Management

**Why:** Each merchant has different config (webhook URL, field mapping, retry policy, notification preferences). Hardcoding or scattered management → wrong config → integration fails and is hard to diagnose.

```
Configuration Layers:

  +- Layer 1: System Defaults -------------------------+
  |  Applied to all, rarely changed                     |
  |  - Default retry: 3 attempts, exponential           |
  |  - Default timeout: 30s                             |
  |  - Default rate limit: 100 req/min/tenant           |
  |  - Managed by: engineering team                     |
  +-----------------------------------------------------+
         | overridden by
         v
  +- Layer 2: Per-Provider Config ---------------------+
  |  Config specific to each provider                   |
  |  - Provider rate limit (from docs/headers)          |
  |  - Auth method: API key / OAuth / HMAC              |
  |  - Webhook signature algorithm                      |
  |  - API base URL, version                            |
  |  - Managed by: engineering team                     |
  +-----------------------------------------------------+
         | overridden by
         v
  +- Layer 3: Per-Tenant Config -----------------------+
  |  Config specific to each merchant                   |
  |  - Credentials (in vault)                           |
  |  - Webhook callback URLs                            |
  |  - Field mappings (if custom fields)                |
  |  - Notification preferences                         |
  |  - Retry policy override (if allowed)               |
  |  - Managed by: merchant (via UI) + support          |
  +-----------------------------------------------------+

  Management:
  - Config stored in DB, cached in-memory
  - Config change -> event -> invalidate cache
  - Audit log for every config change
  - Validation: check config is valid before saving
  - Dry-run: test new config before applying
```

**Specific deliverables:**
- [ ] 3-layer config system (system → provider → tenant)
- [ ] Config validation before persist
- [ ] Config change audit log
- [ ] Cache invalidation on config change
- [ ] Merchant UI for basic config management

#### Priority 10: Integration Testing Framework

**Why:** Provider sandboxes often differ from production. Without a testing framework → shipping code without confidence, bugs leak to production. Need automated tests for both happy paths and failure scenarios.

```
Testing Pyramid for Integrations:

  +- Layer 1: Unit Tests -------------------------------+
  |  - Test adapter logic (mapping, validation)         |
  |  - Test retry logic, circuit breaker behavior       |
  |  - Test idempotency key generation                  |
  |  - Mock external APIs completely                    |
  |  - Run: every commit, < 2 minutes                   |
  +-----------------------------------------------------+

  +- Layer 2: Contract Tests ---------------------------+
  |  - Record actual API responses from sandbox         |
  |  - Replay recorded responses in tests               |
  |  - Detect: does adapter parse correctly?            |
  |  - Weekly: call real sandbox, compare schema with   |
  |    recorded -> detect breaking changes              |
  |  - Run: daily, < 10 minutes                         |
  +-----------------------------------------------------+

  +- Layer 3: Chaos/Failure Tests ----------------------+
  |  - Simulate: timeout, 500, rate limit, invalid      |
  |    response, partial response                       |
  |  - Verify: retry works correctly                    |
  |  - Verify: circuit breaker trips at right threshold |
  |  - Verify: DLQ receives messages when exhausted     |
  |  - Verify: idempotency prevents duplicates          |
  |  - Run: every PR, < 5 minutes                       |
  +-----------------------------------------------------+

  +- Layer 4: End-to-End Smoke Tests -------------------+
  |  - Call real sandbox API with test merchant          |
  |  - Full flow: connect -> execute -> webhook          |
  |  - Verify data consistency after full flow           |
  |  - Run: deploy to staging, < 15 minutes              |
  +-----------------------------------------------------+

  Tooling:
  - API response recorder (record sandbox responses)
  - Failure injector (simulate errors)
  - Test merchant factory (provision test tenant quickly)
```

**Specific deliverables:**
- [ ] API response recorder for each provider sandbox
- [ ] Failure injection library (timeout, 500, rate limit, bad response)
- [ ] Contract test suite running daily
- [ ] Chaos test suite running per-PR
- [ ] E2E smoke test for staging deployment
- [ ] Test merchant provisioning script

#### Priority 11: Internal Integration SDK/Framework

**Why:** With canonical model, config management, and testing framework in place — wrap it all into an SDK so that adding new integrations is fast and consistent.

```
Standard Integration Interface:

interface IntegrationProvider {
  // Lifecycle
  connect(credentials: EncryptedCredentials): ConnectionResult
  disconnect(merchantId: string): void
  healthCheck(): HealthStatus
  
  // Core operations
  execute(operation: Operation): Result
  handleWebhook(payload: RawPayload): WebhookResult
  
  // Data mapping
  toCanonical(providerData: any): CanonicalModel
  fromCanonical(canonical: CanonicalModel): any
  
  // Configuration  
  getRequiredCredentials(): CredentialSchema[]
  getSupportedOperations(): OperationSchema[]
  getDefaultConfig(): ProviderConfig
  
  // Built-in (provided by framework, NO implementation needed)
  // - Retry logic (from Priority 1)
  // - Rate limiting (from Priority 1)
  // - Circuit breaker (from Priority 1)
  // - Tenant isolation (from Priority 2)
  // - Metrics collection (from Priority 3)
  // - Credential management (from Priority 6)
  // - Logging with correlation IDs
  // - Idempotency
}
```

**Measurable benefits:**
- Adding new integration: from 2-3 weeks → 3-5 days
- Bug rate decreases: retry/error handling/isolation already built-in
- New dev onboarding: only need to understand interface + write adapter
- Test coverage: testing framework ready, just add test data

#### Priority 12: Cost Control & Data Retention

**Why:** Easy to overlook at early stage, but data grows fast (logs, webhook payloads, metrics, audit trails). Without control → storage costs grow unchecked + queries slow down.

```
Data Retention Policy:

  +- Hot Data (frequently accessed) -------------------+
  |  Stored in: Primary DB / Cache                      |
  |  Retention: 30 days                                 |
  |  - Active integration state                         |
  |  - Recent operations (orders, payments)             |
  |  - Pending DLQ messages                             |
  |  - Active credentials                               |
  +-----------------------------------------------------+

  +- Warm Data (infrequently accessed) ----------------+
  |  Stored in: DB archive table / Object storage       |
  |  Retention: 6 months                                |
  |  - Completed operations history                     |
  |  - Processed webhook payloads                       |
  |  - Reconciliation reports                           |
  |  - Audit logs                                       |
  +-----------------------------------------------------+

  +- Cold Data (long-term storage) --------------------+
  |  Stored in: Object storage (S3/GCS/Azure Blob)     |
  |  Retention: 2 years (or per compliance)             |
  |  - Raw webhook payloads (compressed)                |
  |  - Full audit trail                                 |
  |  - Financial records (payment transactions)         |
  +-----------------------------------------------------+

  +- Purge (permanent deletion) -----------------------+
  |  - Logs > 90 days (except audit)                    |
  |  - Metrics raw data > 30 days (keep aggregated)     |
  |  - Churned merchant data > 90 days after request    |
  |    (GDPR right to deletion)                         |
  |  - Idempotency keys > 48 hours                      |
  +-----------------------------------------------------+

Cost Control Measures:
  - Per-tenant storage tracking (know who costs most)
  - Tiered pricing: free tier has storage limit
  - Auto-archive job: hot -> warm -> cold
  - Compression for webhook payloads and logs
  - DB index cleanup: drop unused indexes quarterly
  - Monthly cost review: storage + compute + API calls
```

**Specific deliverables:**
- [ ] Data retention policy document (described above)
- [ ] Auto-archive cron job: hot → warm → cold
- [ ] Per-tenant storage usage tracking
- [ ] Purge job for expired data
- [ ] Monthly cost dashboard (storage, compute, external API calls)
- [ ] Alert when storage cost increases > 20% vs. previous month

---

## Part 3: Intentionally Postponed Decision

### Postponed: Microservices Architecture

**Decision:** Keep monolith (or modular monolith) for the next 6 months. DO NOT split into microservices.

**Detailed reasoning:**

| Aspect | Microservices (if done now) | Modular Monolith (keep) |
|--------|----------------------------|------------------------|
| **Team size** | Team of 3-5 → overhead of managing services > value gained | One repo, one deploy, easy to manage |
| **Development speed** | 2-3x slower due to infra overhead | Fast, easy refactoring, simple deployment |
| **Debugging** | Complex distributed tracing | Simple stack traces, easy reproduction |
| **Consistency** | Eventual consistency → complex for payment/order | Strong consistency easy to guarantee |
| **Cost** | Multiple services = more infra cost | One service = minimal cost |
| **When to switch** | >10 devs, >50k merchants, clear bottleneck | ← We're not there yet |

**Pre-conditions to revisit this decision:**
1. Team size > 8-10 developers
2. Deploy frequency bottlenecked by conflicts
3. A specific module needs independent scaling (e.g., webhook processing)
4. Monitoring/tracing is mature

**How to prepare for easy migration later:**
```
Modular Monolith Structure:
src/
├── modules/
│   ├── integrations/          # Can be extracted into separate service later
│   │   ├── shipping/
│   │   ├── payment/
│   │   └── notification/
│   ├── merchants/             # Merchant management
│   ├── webhooks/              # Webhook processing  
│   └── core/                  # Shared domain logic
├── shared/
│   ├── messaging/             # Internal event bus (-> message queue later)
│   ├── persistence/           # Data access layer
│   └── infrastructure/        # Cross-cutting concerns

Principles:
- Modules communicate through interfaces, NO direct imports
- Each module has its own DB schema (schema separation)
- Internal events via in-process event bus (easy to swap to queue later)
- Shared contains only utilities, NO business logic
```

---

## Part 4: Standard End-to-End Processes

### 4.1. Process for Adding a New Integration

```
Checklist for adding a new integration:

[] Phase 1: Research (1-2 days)
  - [] Read provider API docs
  - [] Identify operations to support
  - [] Check rate limits, auth method
  - [] Check webhook support & signature verification
  - [] Assess API stability (changelog, versioning)

[] Phase 2: Implementation (3-5 days)
  - [] Implement IntegrationProvider interface
  - [] Credential encryption & storage
  - [] Webhook handler + signature verification
  - [] Error mapping (provider errors -> internal errors)
  - [] Retry config appropriate for provider limits
  - [] Circuit breaker thresholds

[] Phase 3: Testing (2-3 days)
  - [] Unit tests for every operation
  - [] Integration tests with sandbox/staging API
  - [] Chaos testing: simulate timeout, 500, rate limit
  - [] Webhook replay testing
  - [] Idempotency testing (send same request twice)

[] Phase 4: Rollout (1-2 days)
  - [] Feature flag: enable for internal testing first
  - [] Canary: enable for 5% of merchants, monitor 24h
  - [] Gradual rollout: 25% -> 50% -> 100%
  - [] Monitoring alerts configured
  - [] Runbook for on-call team
```

### 4.2. Incident Response Process

```
When an integration fails:

T+0 min:  Alert triggered
          - Auto: Circuit breaker OPEN
          - Auto: Requests go to DLQ
          - Auto: Status page updated

T+5 min:  On-call engineer acknowledges
          - Check: provider status page
          - Check: logs for error pattern
          - Determine: is it our issue or provider's?

T+15 min: Communication
          - If provider issue: notify affected merchants
          - If our issue: begin fix
          - Update internal channel

T+resolve: Recovery
          - Circuit breaker -> HALF-OPEN -> test
          - DLQ drain: process pending operations
          - Verify: data consistency check
          - Post-mortem within 48h
```

### 4.3. Decision Matrix: When to Handle Differently

| Scenario | Action | Reason |
|----------|--------|--------|
| Payment API timeout | Retry BUT check status first | Avoid double charging |
| Shipping API timeout | Retry normally | Creating 2 shipments is less harmful than charging twice |
| Duplicate webhook | Deduplicate by webhook ID | Safe, no side effects |
| Provider deprecated API | Log warning, plan migration | Don't panic, usually 6-12 month buffer |
| Merchant credentials expired | Block integration, notify merchant | Don't retry with bad credentials |
| Rate limit hit | Backoff, queue remaining, notify if prolonged | Provider will block if we continue |

---

## Part 5: Metrics & KPIs for Measuring Success

| Metric | Target | How to measure |
|--------|--------|---------------|
| **Integration uptime** | >99.5% per provider | (successful calls / total calls) x 100 |
| **Webhook processing latency** | p95 < 5 seconds | From webhook received to processing complete |
| **DLQ size** | < 50 messages sustained | Monitor queue depth |
| **Mean time to detect (MTTD)** | < 5 minutes | From error occurrence to alert |
| **Mean time to recover (MTTR)** | < 30 minutes | From detection to service restored |
| **New integration time** | < 5 dev days | Tracking per integration |
| **Merchant-reported issues** | Decrease 50% per month | Support ticket count |

---

## Summary

```
Overall Timeline:

Month 1: Reliability Foundation & Tenant Isolation
          -> P1:  Retry, Rate limiting, Backpressure, Circuit breaker, DLQ, Idempotency
          -> P2:  Multi-tenant isolation (data, credential, resource)
          -> P3:  Metrics & Observability system (tracing, dashboards)
          
Month 2: Data Integrity & Provider Management
          -> P4:  Provider health monitoring (active + passive + contract test)
          -> P5:  Data reconciliation jobs (scheduled + on-demand)
          -> P6:  Credential lifecycle management (expiry, rotation, cleanup)
          -> P7:  Webhook processing pipeline

Month 3: Developer Velocity & Operational Maturity
          -> P8:  Canonical data model (Shipment, Payment, Notification)
          -> P9:  Configuration management (3-layer: system -> provider -> tenant)
          -> P10: Integration testing framework (unit, contract, chaos, E2E)
          -> P11: Internal Integration SDK/Framework
          -> P12: Cost control & data retention policy

Postponed: Microservices
          -> Keep modular monolith
          -> Prepare clear boundaries for future extraction
          -> Revisit when team >8 people or clear bottleneck emerges
```

> **Guiding principle:** Every decision must ensure merchants NEVER lose data or get incorrectly charged. Reliability first, features second.
