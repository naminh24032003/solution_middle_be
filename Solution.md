# Track B — Middle: Phân Tích Chiến Lược Sản Phẩm SaaS Integration Platform

> **Bối cảnh:** Sản phẩm SaaS giai đoạn đầu, giúp merchants kết nối cửa hàng online với các dịch vụ bên ngoài (shipping, payment, notification, v.v.)

---

## Phần 1: Rủi Ro & Điểm Đau (Risks & Pain Points)

### 1.1. Rủi ro về độ tin cậy của Integration (Reliability)

| Rủi ro | Mô tả | Mức độ nghiêm trọng |
|--------|--------|---------------------|
| **Third-party API downtime** | Các dịch vụ bên ngoài (shipping, payment) có thể ngừng hoạt động bất kỳ lúc nào | Cao |
| **API breaking changes** | Provider thay đổi API version mà không báo trước hoặc deprecate endpoint | Cao |
| **Data inconsistency** | Trạng thái đơn hàng không đồng bộ giữa store và dịch vụ bên ngoài (vd: đã thanh toán nhưng chưa cập nhật) | Cao |
| **Rate limiting** | Bị provider giới hạn số request, ảnh hưởng merchant lớn | Trung bình |
| **Timeout cascading** | Một service chậm kéo theo cả hệ thống chậm | Cao |

**Quy trình xử lý chuẩn:**

```
[Request đến] 
  → [Circuit Breaker kiểm tra trạng thái service]
    → OPEN: trả về cached data / fallback response
    → CLOSED: gọi API bình thường
      → Thành công: cập nhật state, trả kết quả
      → Thất bại: 
        → Retry với exponential backoff (max 3 lần)
        → Vẫn thất bại: đưa vào Dead Letter Queue
        → Gửi alert cho team + thông báo merchant
        → Worker job tự động retry sau 5/15/60 phút
```

### 1.2. Rủi ro về dữ liệu & bảo mật

| Rủi ro | Mô tả | Biện pháp phòng ngừa |
|--------|--------|----------------------|
| **Credential leaking** | API keys, tokens của merchant bị lộ | Mã hóa at-rest (AES-256), không log credentials, vault management |
| **Webhook spoofing** | Kẻ tấn công giả mạo webhook từ provider | Verify signature trên mọi webhook, whitelist IP nếu provider hỗ trợ |
| **PII exposure** | Dữ liệu khách hàng (tên, địa chỉ, SĐT) bị lộ qua logs hoặc error messages | Sanitize logs, mask PII, GDPR compliance từ đầu |
| **Stale tokens** | OAuth tokens hết hạn nhưng không tự refresh | Token refresh middleware tự động, alert khi refresh thất bại |

**Quy trình bảo mật chuẩn cho mỗi integration:**

```
1. Credentials PHẢI được lưu trong encrypted vault (không env vars plain text)
2. Mọi webhook PHẢI verify signature trước khi xử lý
3. Mọi API call ra ngoài PHẢI qua HTTPS
4. Logs PHẢI sanitize: mask API keys, PII
5. Token refresh PHẢI chạy tự động trước khi hết hạn (buffer 10%)
6. Mỗi merchant có isolated credentials — không share giữa các accounts
```

### 1.3. Rủi ro về vận hành & scale

| Rủi ro | Mô tả | Khi nào xảy ra |
|--------|--------|----------------|
| **Thundering herd** | Nhiều merchant cùng sync dữ liệu một lúc (vd: sau downtime) | Khi có >100 merchants |
| **Message queue overflow** | Queue đầy do một provider chết kéo dài | Khi provider down >2 giờ |
| **Schema drift** | Data model thay đổi liên tục do thêm integration mới | Từ integration thứ 5 trở đi |
| **Monitoring blind spots** | Không biết integration nào đang fail cho merchant nào | Ngay từ đầu nếu không invest |

### 1.4. Rủi ro về thiết kế Integration (Integration Design)

| Rủi ro | Mô tả | Hệ quả |
|--------|--------|--------|
| **Tight coupling với provider** | Code gọi thẳng API provider, logic business trộn lẫn với logic gọi API. Không có abstraction layer. | Thay đổi 1 provider = sửa khắp nơi. Không thể swap provider dễ dàng. |
| **Không có standard data model** | Mỗi integration dùng model riêng (vd: shipping provider A gọi "tracking_number", B gọi "waybill_code"). Không có canonical model chung. | Phải viết mapping riêng cho từng cặp, tăng bug, tăng effort maintain. |
| **Thiếu versioning strategy** | Khi provider đổi API v1 → v2, không có cách hỗ trợ cả 2 version song song cho các merchant khác nhau. | Buộc phải migrate tất cả merchant cùng lúc → rủi ro cao, downtime. |
| **Webhook design không chuẩn hóa** | Mỗi integration xử lý webhook theo cách riêng: parse khác, validate khác, store khác. | Code trùng lắp, bug khó phát hiện, khó test. |
| **Thiếu idempotency by design** | Không thiết kế idempotency từ đầu → khi retry hoặc webhook bị gửi lại, dữ liệu bị duplicate. | Charge 2 lần, tạo 2 vận đơn, gửi 2 email — ảnh hưởng trực tiếp merchant. |
| **Không có contract testing** | Không test xem provider API có thay đổi so với expected schema hay không. | Phát hiện breaking change khi merchant đã bị ảnh hưởng, không proactive. |

### 1.5. Rủi ro về Observability

| Rủi ro | Mô tả | Hệ quả |
|--------|--------|--------|
| **Thiếu distributed tracing** | Request đi qua nhiều layer (API → queue → worker → external API) nhưng không có trace ID xuyên suốt. | Không thể trace 1 request từ đầu đến cuối, debug cực khó. |
| **Metrics không đủ hoặc không đúng** | Chỉ monitor server-level (CPU, RAM) mà không monitor business-level (số operation thành công/thất bại per provider, latency per integration). | Không biết integration nào đang degrade cho đến khi merchant phàn nàn. |
| **Log không cấu trúc** | Log dạng text tự do, không structured (JSON). Không gắn context (merchant_id, integration, operation). | Grep log thủ công, tốn hàng giờ để tìm root cause. |
| **Thiếu alerting có ngữ cảnh** | Alert chỉ báo "error rate cao" nhưng không cho biết: provider nào, merchant nào, operation nào. | On-call phải tự điều tra từ đầu, tăng MTTR. |
| **Không có health check per-integration** | Không phân biệt được: hệ thống mình down hay provider down. | Tốn thời gian debug sai hướng. Merchant mất niềm tin vì không biết ai lỗi. |
| **Audit trail không đầy đủ** | Không ghi lại đầy đủ: ai thay đổi gì, lúc nào, kết quả ra sao. | Không thể truy vết khi có dispute (vd: merchant nói đã thanh toán nhưng system nói chưa). |

### 1.6. Rủi ro Multi-tenant SaaS

| Rủi ro | Mô tả | Hệ quả |
|--------|--------|--------|
| **Noisy neighbor** | Một merchant có volume cao (vd: flash sale 10k đơn/giờ) chiếm hết resource, ảnh hưởng tất cả merchant khác. | Merchant nhỏ bị chậm hoặc timeout dù không liên quan. Churn hàng loạt. |
| **Data isolation yếu** | Lỗi code hoặc query không filter đúng tenant → merchant A nhìn thấy data của merchant B. | Vi phạm bảo mật nghiêm trọng, mất uy tín, có thể bị kiện. |
| **Credential cross-contamination** | Dùng nhầm API key của merchant A để gọi API cho merchant B. | Đơn hàng tạo sai account, dữ liệu bên provider bị lẫn lộn. |
| **Per-tenant rate limiting thiếu** | Không giới hạn resource per merchant → 1 merchant abusive ảnh hưởng toàn hệ thống. | Giống noisy neighbor nhưng do merchant cố ý hoặc misconfigured. |
| **Tenant configuration drift** | Mỗi merchant có config khác nhau (webhook URL, field mapping, retry settings) nhưng không có cách quản lý tập trung. | Config sai → integration hoạt động sai, khó debug vì mỗi tenant khác nhau. |
| **Usage tracking & billing** | Không track được merchant nào sử dung bao nhiêu API calls, bandwidth, operations. | Không thể tính phí theo usage, không biết merchant nào tốn resource nhất. |
| **Tenant onboarding/offboarding** | Khi merchant rời đi: credentials không bị revoke, webhook vẫn active, data không bị cleanup. | Zombie connections tốn resource, rủi ro bảo mật từ stale credentials. |

### 1.7. Rủi ro về sản phẩm & business

| Rủi ro | Mô tả |
|--------|--------|
| **Integration breadth vs depth** | Hỗ trợ nhiều provider nhưng mỗi cái đều nông → merchant không hài lòng |
| **Merchant onboarding friction** | Setup integration phức tạp → churn cao |
| **Provider dependency** | Provider thay đổi pricing/terms → ảnh hưởng toàn bộ merchant base |
| **Support burden** | Mỗi integration failure đều thành support ticket → team kiệt sức |

### 1.8. Điểm Đau (Pain Points) — Theo Góc Nhìn Các Bên

Khác với rủi ro (điều **có thể** xảy ra), pain points là những vấn đề **đang xảy ra hoặc gần như chắc chắn xảy ra** ở giai đoạn đầu của sản phẩm dạng này.

#### A. Pain Points của Merchant (Người dùng cuối)

| Pain Point | Mô tả chi tiết | Hệ quả trực tiếp |
|------------|----------------|-------------------|
| **Setup phức tạp, tốn thời gian** | Merchant phải tự tìm API key, cấu hình webhook URL, map fields giữa store và provider. Không có hướng dẫn step-by-step rõ ràng. | Bỏ cuộc giữa chừng, churn ngay từ onboarding. Conversion rate thấp. |
| **Không biết integration có đang hoạt động không** | Sau khi setup xong, merchant không có cách nào biết kết nối có đang chạy tốt hay không. Chỉ phát hiện khi đã mất đơn hàng. | Mất doanh thu, mất niềm tin. Merchant quay lại làm thủ công. |
| **Lỗi xảy ra nhưng không hiểu tại sao** | Error message kỹ thuật ("timeout", "401 unauthorized") — merchant không biết phải làm gì. | Tạo support ticket, chờ hỗ trợ, gián đoạn kinh doanh. |
| **Dữ liệu lệch giữa các hệ thống** | Đơn hàng hiển thị "đã giao" trên shipping provider nhưng trên store vẫn "đang xử lý". Hoặc thanh toán đã trừ tiền nhưng đơn chưa xác nhận. | Merchant phải đối soát thủ công, mất thời gian, dễ sai sót. |
| **Không có cách retry/fix thủ công** | Khi một thao tác fail (vd: tạo vận đơn), merchant không có nút "thử lại" hay cách xử lý ngoài việc liên hệ support. | Phụ thuộc hoàn toàn vào team support, tạo bottleneck. |
| **Thiếu lịch sử hoạt động** | Không có log/history để merchant xem lại: cái gì đã sync, cái gì fail, lúc nào. | Không thể tự debug, không tin tưởng hệ thống. |

#### B. Pain Points của Team Phát Triển (Dev & Ops)

| Pain Point | Mô tả chi tiết | Hệ quả trực tiếp |
|------------|----------------|-------------------|
| **Mỗi integration là một "snowflake"** | Mỗi provider có API khác nhau, auth khác nhau, error format khác nhau. Không có pattern chung → mỗi integration viết từ đầu. | Tốn 2-3 tuần/integration, code khó maintain, bug lặp lại. |
| **Debug integration lỗi rất khó** | Lỗi có thể từ nhiều nguồn: network, provider, data format, credentials hết hạn. Không có structured log → phải đọc raw logs tìm kim trong đống rơm. | MTTR cao, dev mất thời gian debug thay vì build feature. |
| **Không có test environment đáng tin cậy** | Provider sandbox thường khác production, hoặc không có sandbox. Không thể reproduce lỗi production. | Ship code mà không tự tin, bug lọt ra production. |
| **On-call kiệt sức** | Mỗi integration failure = alert + merchant complaint. Team nhỏ, mỗi người on-call thường xuyên. Alert fatigue. | Burnout, giảm chất lượng code, turnover risk. |
| **Thiếu visibility toàn cục** | Không có dashboard tổng hợp: bao nhiêu merchant đang dùng integration nào, health status ra sao, bao nhiêu operation pending. | Ra quyết định dựa trên cảm tính, không data. |

#### C. Pain Points của Business/Product

| Pain Point | Mô tả chi tiết | Hệ quả trực tiếp |
|------------|----------------|-------------------|
| **Tốc độ thêm integration mới chậm** | Merchant yêu cầu provider X nhưng phải chờ 2-4 tuần. Competitor có trước → mất khách. | Mất lợi thế cạnh tranh, chậm GTM (go-to-market). |
| **Churn cao ở giai đoạn onboarding** | 40-60% merchant bỏ cuộc trong quá trình setup integration đầu tiên (ước tính cho sản phẩm giai đoạn đầu). | CAC (chi phí thu hút khách) cao nhưng LTV thấp. |
| **Support cost không scale** | Mỗi merchant mới = thêm support load. Team nhỏ không thể hỗ trợ 1:1 khi merchant base tăng. | Hoặc chất lượng support giảm, hoặc phải tuyển thêm → margin giảm. |
| **Khó đo ROI của từng integration** | Không biết integration nào mang lại nhiều giá trị nhất, nên đầu tư vào đâu tiếp. | Phân bổ resource không tối ưu. |
| **Phụ thuộc vào provider bên thứ 3** | Provider thay đổi API, tăng giá, hoặc ngừng hoạt động → ảnh hưởng toàn bộ merchant dùng provider đó. Mình không kiểm soát được. | Rủi ro business lớn mà không có kế hoạch dự phòng. |

#### D. Tổng hợp: Ma trận Pain Points theo Mức Độ & Tần Suất

```
              Tần suất cao                    Tần suất thấp
            ┌─────────────────────────────┬─────────────────────────────┐
            │                             │                             │
 Ảnh hưởng  │  [CRITICAL - Fix ngay]      │  [IMPORTANT - Lên kế hoạch] │
 lớn        │  - Data lệch giữa hệ thống │  - Provider ngừng hoạt động │
            │  - Merchant không biết lỗi  │  - API breaking changes     │
            │  - Debug integration khó    │  - Provider tăng giá        │
            │                             │                             │
            ├─────────────────────────────┼─────────────────────────────┤
            │                             │                             │
 Ảnh hưởng  │  [MODERATE - Cải thiện dần] │  [LOW - Theo dõi]           │
 nhỏ        │  - Setup phức tạp          │  - Schema drift             │
            │  - Mỗi integration là       │  - Rate limit bị hit        │
            │    snowflake                │                             │
            │  - Alert fatigue            │                             │
            │                             │                             │
            └─────────────────────────────┴─────────────────────────────┘
```

**Nguyên tắc ưu tiên:** Giải quyết ô CRITICAL trước, sau đó IMPORTANT, rồi mới MODERATE. Ô LOW chỉ theo dõi, chưa cần hành động.

---

## Phần 2: Ưu Tiên Cải Thiện Trong 2–3 Tháng Tới

### Tháng 1: Nền Tảng Tin Cậy (Foundation of Reliability)

**Suy nghĩ trước khi bắt tay vào:**

Tại sao tháng 1 phải là reliability chứ không phải thêm feature hay thêm integration mới?

- Sản phẩm SaaS integration — giá trị cốt lõi là "data đi đúng chỗ, đúng lúc, không mất". Nếu merchant mất 1 đơn hàng vì integration fail mà hệ thống không retry, không thông báo → merchant sẽ quay lại làm thủ công. Không có lần thứ hai.
- Ở giai đoạn đầu, mỗi merchant mất đi là rất đắt (CAC cao, base nhỏ). Giữ chân merchant hiện tại quan trọng hơn thu hút merchant mới.
- Team nhỏ → không đủ người để vừa handle incident vừa build feature. Nếu nền tảng không vững, team sẽ bị kéo vào firefighting liên tục → velocity giảm dần về 0.
- Multi-tenant isolation phải làm sớm vì sửa sau rất đắt: schema migration, refactor query, audit toàn bộ code path. Càng nhiều data, càng khó sửa.

Vì vậy tháng 1 tập trung 3 trụ cột: **xử lý lỗi tin cậy (P1)**, **tenant isolation (P2)**, **nhìn thấy vấn đề khi nó xảy ra (P3)**.

#### Priority 1: Retry, Rate Limiting & Backpressure Framework

**Lý do:** Đây là điểm quyết định merchant có tin tưởng sản phẩm hay không. Một lần mất đơn hàng = mất merchant. Đồng thời phải kiểm soát traffic để không bị provider block hoặc 1 merchant ảnh hưởng toàn hệ thống.

```
Kiến trúc xử lý request:
┌─────────────────────────────────────────────────────────┐
│                    Integration Request                   │
├─────────────────────────────────────────────────────────┤
│  Layer 1: Per-Tenant Rate Limiter                       │
│  ├─ Mỗi merchant có quota riêng (vd: 100 req/phút)    │
│  ├─ Vượt quota → queue lại, không reject ngay          │
│  ├─ Priority queue: payment > shipping > notification  │
│  └─ Merchant dashboard hiển thị usage vs quota         │
│                                                         │
│  Layer 2: Provider Rate Limiter                         │
│  ├─ Respect provider rate limits (đọc từ response      │
│  │   headers: X-RateLimit-Remaining, Retry-After)      │
│  ├─ Global limit per provider (shared across tenants)  │
│  └─ Khi gần limit → giảm tốc, không chờ bị reject    │
│                                                         │
│  Layer 3: Backpressure & Circuit Breaker                │
│  ├─ Track failure rate per provider (sliding window 60s)│
│  ├─ Threshold: >50% failure → OPEN circuit             │
│  ├─ Half-open check: 1 request mỗi 30s                │
│  ├─ Khi OPEN: return cached/fallback                   │
│  ├─ Queue depth monitoring: nếu queue > threshold      │
│  │   → reject new requests với backpressure signal     │
│  └─ Slow-start khi recovery: không burst ngay          │
│                                                         │
│  Layer 4: Retry with Backoff                            │
│  ├─ Attempt 1: immediately                             │
│  ├─ Attempt 2: sau 1s + jitter                         │
│  ├─ Attempt 3: sau 4s + jitter                         │
│  └─ Không retry cho: 400, 401, 403, 422                │
│                                                         │
│  Layer 5: Dead Letter Queue                             │
│  ├─ Sau 3 lần retry thất bại → vào DLQ                │
│  ├─ Background worker retry: 5min, 15min, 1h, 6h       │
│  ├─ Sau 24h không thành công → alert team              │
│  └─ Dashboard để merchant xem pending operations       │
│                                                         │
│  Layer 6: Idempotency                                   │
│  ├─ Mỗi operation có unique idempotency key            │
│  ├─ Prevent duplicate: payment charge, order creation   │
│  └─ TTL cho idempotency key: 48 giờ                    │
└─────────────────────────────────────────────────────────┘
```

**Deliverables cụ thể:**
- [ ] Per-tenant rate limiter (token bucket hoặc sliding window)
- [ ] Provider rate limit tracker (đọc headers, auto-throttle)
- [ ] Backpressure mechanism: reject gracefully khi quá tải
- [ ] Retry middleware dùng chung cho tất cả integrations
- [ ] Circuit breaker per-provider
- [ ] Dead Letter Queue + worker xử lý
- [ ] Idempotency key cho mọi write operation

#### Priority 2: Multi-Tenant Isolation

**Lý do:** Đây là SaaS multi-tenant — nếu không isolate từ đầu, 1 merchant lớn có thể làm sập hệ thống cho tất cả merchant khác, hoặc tệ hơn là data leak giữa các tenant.

```
Multi-tenant isolation layers:

┌─────────────────────────────────────────────────────────┐
│  1. Data Isolation                                       │
│  ├─ Mọi DB query PHẢI có tenant_id trong WHERE clause   │
│  ├─ DB-level: Row-Level Security (RLS) nếu dùng         │
│  │   PostgreSQL, hoặc middleware filter                  │
│  ├─ Index trên tenant_id cho mọi bảng                   │
│  └─ Test: query không có tenant_id → block + alert      │
│                                                         │
│  2. Credential Isolation                                │
│  ├─ Mỗi merchant có vault namespace riêng              │
│  ├─ Không bao giờ share credentials giữa merchants     │
│  └─ Key format: vault/{tenant_id}/{integration}/{key}  │
│                                                         │
│  3. Resource Isolation                                   │
│  ├─ Per-tenant rate limiting (xem Priority 1)           │
│  ├─ Per-tenant queue/worker isolation (logical)         │
│  ├─ Noisy neighbor detection: alert khi 1 tenant       │
│  │   chiếm >X% total resource                          │
│  └─ Fair scheduling: round-robin giữa tenants          │
│                                                         │
│  4. Execution Isolation                                  │
│  ├─ Timeout per-tenant per-operation                    │
│  ├─ Tenant context propagation qua tất cả layers       │
│  └─ Lỗi của tenant A KHÔNG cascade sang tenant B       │
└─────────────────────────────────────────────────────────┘
```

**Deliverables cụ thể:**
- [ ] Tenant context middleware (inject tenant_id vào mọi request)
- [ ] DB query guard: block query thiếu tenant_id
- [ ] Per-tenant credential namespace trong vault
- [ ] Noisy neighbor detection + alert
- [ ] Per-tenant resource usage tracking

#### Priority 3: Metrics & Observability System

**Lý do:** Log + alert chưa đủ. Cần metrics định lượng để biết hệ thống đang hoạt động tốt hay đang degrade trước khi merchant phàn nàn.

```
Observability Stack:

┌─ Metrics (Counters, Histograms, Gauges) ────────────┐
│                                                       │
│  Per-Integration Metrics:                             │
│  ├─ integration_request_total{provider, operation,    │
│  │   status, tenant_id}                    [Counter]  │
│  ├─ integration_request_duration_ms{provider,         │
│  │   operation}                          [Histogram]  │
│  ├─ integration_circuit_state{provider}    [Gauge]    │
│  └─ integration_dlq_depth{provider}        [Gauge]    │
│                                                       │
│  Per-Tenant Metrics:                                  │
│  ├─ tenant_api_calls_total{tenant_id, integration}    │
│  ├─ tenant_error_rate{tenant_id, integration}         │
│  └─ tenant_quota_usage{tenant_id}          [Gauge]    │
│                                                       │
│  Webhook Metrics:                                     │
│  ├─ webhook_received_total{provider}                  │
│  ├─ webhook_processing_duration_ms{provider}          │
│  ├─ webhook_duplicate_total{provider}                 │
│  └─ webhook_failed_total{provider, reason}            │
│                                                       │
│  System Metrics:                                      │
│  ├─ queue_depth{queue_name}                           │
│  ├─ worker_processing_rate{worker}                    │
│  └─ credential_expiry_days{tenant_id, integration}    │
└───────────────────────────────────────────────────────┘

┌─ Distributed Tracing ───────────────────────────────┐
│  ├─ Trace ID xuyên suốt: API → Queue → Worker      │
│  │   → External API → Webhook                       │
│  ├─ Correlation: request_id + trace_id + tenant_id  │
│  └─ Span cho mỗi layer: auth, serialize, HTTP call, │
│     parse response                                   │
└───────────────────────────────────────────────────────┘

┌─ Dashboards ────────────────────────────────────────┐
│  1. System Overview: health tất cả providers         │
│  2. Per-Provider: latency, error rate, throughput    │
│  3. Per-Tenant: usage, errors, quota                 │
│  4. Alerts: active incidents, DLQ depth              │
│  5. Business: operations/ngày, merchant active       │
└───────────────────────────────────────────────────────┘
```

**Deliverables cụ thể:**
- [ ] Metrics collector (Prometheus hoặc tương đương)
- [ ] Trace ID propagation middleware
- [ ] 5 dashboards cơ bản (system, provider, tenant, alerts, business)
- [ ] Structured logging với correlation IDs

**Alert rules:**

| Điều kiện | Hành động | Channel |
|-----------|-----------|---------|
| Error rate > 10% trong 5 phút cho 1 provider | Alert team | Slack #incidents |
| Một merchant có > 5 failed operations/giờ | Alert + thông báo merchant | Slack + Email |
| DLQ size > 100 messages | Alert team | Slack #incidents + PagerDuty |
| Circuit breaker OPEN | Alert team + status page update | Slack + Status page |
| Credential expiry < 7 ngày | Alert + notify merchant | Email + Dashboard |
| Tenant chiếm > 30% total throughput | Alert team | Slack #ops |

---

### Tháng 2: Data Integrity & Provider Management

**Suy nghĩ trước khi bắt tay vào:**

Sau tháng 1, hệ thống đã có: retry khi fail, circuit breaker khi provider chết, rate limiting per-tenant, metrics để nhìn thấy vấn đề. Câu hỏi tiếp theo là gì?

- Retry và circuit breaker giải quyết được "khi fail thì làm gì", nhưng chưa giải quyết "làm sao biết fail TRƯỚC khi merchant bị ảnh hưởng" → cần proactive health monitoring.
- Dù retry tốt đến mấy, vẫn có case data lệch (network partition, bug, race condition). Merchant phàn nàn "đơn hàng trên shipping provider ghi đã giao nhưng hệ thống mình vẫn ghi đang giao" → cần reconciliation để phát hiện và sửa chủ động.
- Credential là điểm single point of failure: token hết hạn = integration chết hoàn toàn. Nhưng nó chết IM LẶNG — không có error 500, chỉ có 401 liên tục mà nếu không có credential lifecycle management, developer phải check thủ công.
- Webhook là kênh nhận data quan trọng nhất từ provider. Nếu tháng 1 lo phần outbound (mình gọi ra), tháng 2 phải lo phần inbound (provider gọi vào).

Logic ưu tiên tháng 2: **phát hiện sớm (P4)** → **sửa data lệch (P5)** → **không để credential chết (P6)** → **nhận data đáng tin cậy (P7)**.

#### Priority 4: Provider Health Monitoring

**Lý do:** Phân biệt "hệ thống mình lỗi" vs "provider lỗi" là critical. Không thể fix cái mình không kiểm soát, nhưng phải biết để thông báo merchant đúng.

```
Provider Health System:

  ┌─ Active Health Check (chạy mỗi 30s) ──────────┐
  │  ├─ Gọi health/ping endpoint của provider      │
  │  ├─ Đo latency, check response format          │
  │  ├─ Phát hiện degradation trước khi ảnh hưởng  │
  │  │   merchant (proactive, không đợi fail)       │
  │  └─ Kết quả → update circuit breaker state      │
  └─────────────────────────────────────────────────┘

  ┌─ Passive Health Check (từ real traffic) ───────┐
  │  ├─ Track success/failure rate từ actual calls  │
  │  ├─ Sliding window 1 phút, 5 phút, 1 giờ      │
  │  ├─ Detect: latency tăng dần (trending)         │
  │  └─ So sánh với baseline để phát hiện anomaly   │
  └─────────────────────────────────────────────────┘

  ┌─ Provider Status Aggregation ──────────────────┐
  │  ├─ Subscribe provider status page (RSS/API)   │
  │  ├─ Combine: active + passive + external status│
  │  ├─ Trạng thái: HEALTHY / DEGRADED / DOWN      │
  │  └─ Auto actions per state:                     │
  │       DEGRADED → tăng timeout, giảm concurrency│
  │       DOWN → open circuit, notify merchants     │
  └─────────────────────────────────────────────────┘

  ┌─ Contract Testing (chạy hàng ngày) ───────────┐
  │  ├─ Gọi sandbox API với known inputs           │
  │  ├─ Verify response schema khớp expected       │
  │  ├─ Phát hiện breaking changes sớm             │
  │  └─ Alert nếu schema drift detected            │
  └─────────────────────────────────────────────────┘
```

**Deliverables cụ thể:**
- [ ] Active health check scheduler per provider
- [ ] Passive health tracking từ real traffic metrics
- [ ] Provider status page integration
- [ ] Contract test suite cho mỗi provider (sandbox)
- [ ] Auto-action rules theo provider state

#### Priority 5: Data Reconciliation Jobs

**Lý do:** Dù có retry + idempotency, data vẫn có thể lệch (network partition, bug, provider lỗi). Cần cơ chế phát hiện và sửa chủ động, không đợi merchant phàn nàn.

```
Data Reconciliation System:

  ┌─ Scheduled Reconciliation (chạy mỗi giờ/ngày) ─┐
  │                                                   │
  │  1. Pull data từ provider API (vd: list shipments)│
  │  2. So sánh với data trong hệ thống mình          │
  │  3. Phân loại khác biệt:                          │
  │     ├─ MISSING_LOCAL: có ở provider, không ở mình │
  │     │   → Auto-sync về hệ thống                   │
  │     ├─ MISSING_REMOTE: có ở mình, không ở provider│
  │     │   → Alert, có thể tạo lại hoặc flag lỗi    │
  │     ├─ STATUS_MISMATCH: trạng thái khác nhau      │
  │     │   → Lấy provider làm source of truth        │
  │     └─ DATA_CONFLICT: cả 2 bên khác, cần review   │
  │         → Queue cho manual review                  │
  │                                                   │
  │  4. Ghi log mọi thay đổi reconciliation           │
  │  5. Dashboard: số lượng diff per provider per ngày│
  └───────────────────────────────────────────────────┘

  ┌─ On-Demand Reconciliation ────────────────────────┐
  │  ├─ Merchant có thể trigger sync thủ công         │
  │  ├─ Sau incident → chạy reconciliation cho         │
  │  │   tất cả merchants bị ảnh hưởng                │
  │  └─ Scope: per-merchant hoặc per-provider          │
  └───────────────────────────────────────────────────┘
```

**Deliverables cụ thể:**
- [ ] Reconciliation worker per integration type
- [ ] Diff engine: so sánh local vs remote data
- [ ] Auto-fix cho MISSING_LOCAL và STATUS_MISMATCH
- [ ] Manual review queue cho DATA_CONFLICT
- [ ] Reconciliation report dashboard
- [ ] Merchant-triggered sync button

#### Priority 6: Credential Lifecycle Management

**Lý do:** Credentials (API keys, OAuth tokens) là "chìa khóa" kết nối. Nếu hết hạn mà không phát hiện → integration chết im lặng → merchant mất đơn.

```
Credential Lifecycle:

  ┌─ Storage ──────────────────────────────────────┐
  │  ├─ Encrypted vault (AES-256 at rest)          │
  │  ├─ Namespace: {tenant_id}/{integration}/{key} │
  │  ├─ Access: chỉ integration worker, read-only  │
  │  └─ Audit log: ai truy cập credential nào, lúc │
  │     nào                                         │
  └─────────────────────────────────────────────────┘

  ┌─ Monitoring & Rotation ────────────────────────┐
  │  ├─ Track expiry date cho mọi credential        │
  │  ├─ Alert: 30 ngày, 7 ngày, 1 ngày trước expiry│
  │  ├─ OAuth tokens: auto-refresh trước khi hết hạn│
  │  │   (buffer 10% TTL)                           │
  │  ├─ API keys: notify merchant cần rotate        │
  │  └─ Failed refresh → block integration +        │
  │     notify merchant ngay                        │
  └─────────────────────────────────────────────────┘

  ┌─ Revocation & Cleanup ────────────────────────┐
  │  ├─ Merchant disconnect → revoke credentials   │
  │     ngay lập tức                                │
  │  ├─ Merchant churn → schedule cleanup sau 30    │
  │     ngày (grace period)                         │
  │  ├─ Detected compromise → emergency revoke +   │
  │     notify merchant + log                       │
  │  └─ Zombie credential scan: weekly job phát    │
  │     hiện credentials không còn merchant active  │
  └─────────────────────────────────────────────────┘
```

**Deliverables cụ thể:**
- [ ] Credential vault với per-tenant namespace
- [ ] Expiry tracker + multi-level alerts (30d, 7d, 1d)
- [ ] OAuth auto-refresh middleware
- [ ] Disconnect/cleanup flow khi merchant rời đi
- [ ] Zombie credential scanner (weekly cron)
- [ ] Audit log cho mọi credential access

#### Priority 7: Webhook Processing Pipeline

**Lý do:** Webhook là cách chính nhận cập nhật từ providers. Mất webhook = mất dữ liệu = merchant mất tiền.

```
Webhook Processing Flow:
                                                    
  [Provider gửi webhook]                            
        |                                            
        v                                            
  +- Receive & Validate ----------------------+     
  |  1. Verify signature/HMAC                  |     
  |  2. Check timestamp (reject >5 min old)    |     
  |  3. Deduplicate by webhook ID              |     
  |  4. Return 200 OK NGAY LAP TUC            |     
  +--------------------------------------------+     
               |                                      
               v                                      
  +- Queue (Async Processing) ----------------+     
  |  - Persist raw webhook payload to DB       |     
  |  - Enqueue for processing                  |     
  |  - Neu queue full: write to overflow store |     
  +--------------------------------------------+     
               |                                      
               v                                      
  +- Process ------------------------------+     
  |  1. Parse & validate payload               |     
  |  2. Map to canonical data model            |     
  |  3. Update merchant data                   |     
  |  4. Trigger downstream actions             |     
  |  5. Mark webhook as processed              |     
  +--------------------------------------------+     

  Quan trong:
  - LUON return 200 truoc khi process  
  - LUON luu raw payload truoc khi xu ly  
  - LUON deduplicate  
  - Retry processing: 3 lan voi backoff  
```

---

### Tháng 3: Developer Velocity & Operational Maturity

**Suy nghĩ trước khi bắt tay vào:**

Sau 2 tháng, hệ thống đã đáng tin cậy: retry, isolation, monitoring, reconciliation, credential management, webhook pipeline. Merchant có thể tin tưởng dùng. Vấn đề tiếp theo là gì?

- Team bắt đầu nhận yêu cầu thêm integration mới nhiều hơn (shipping provider mới, payment gateway mới). Nhưng mỗi integration vẫn tốn 2-3 tuần vì viết từ đầu → KHÔNG SCALE được với team nhỏ.
- Nhìn lại code 3-5 integrations đã viết: 70% logic giống nhau (retry, auth, error handling, logging), chỉ 30% là logic riêng per-provider. Nhưng vì không có abstraction → copy-paste → bug fix ở 1 chỗ mà quên chỗ khác.
- Mỗi provider gọi cùng một thứ bằng tên khác nhau (tracking_code vs waybill_no vs shipment_id) → business logic bị trộn lẫn với mapping logic → khó đọc, khó test.
- Config mỗi merchant mỗi khác nhưng đang quản lý bằng... cái gì? Env vars? DB rows không cấu trúc? → Lỗi config = integration fail mà không ai hiểu tại sao.
- Test thì... manual? Sandbox nào cũng khác production → ship code rồi cầu nguyện.

Tháng 3 là tháng **đầu tư vào tốc độ phát triển dài hạn**: chuẩn hóa data model (P8) → chuẩn hóa config (P9) → chuẩn hóa test (P10) → bọc tất cả thành SDK (P11) → kiểm soát chi phí vận hành (P12). Sau tháng 3, thêm 1 integration mới chỉ cần 3-5 ngày thay vì 2-3 tuần.

#### Priority 8: Canonical Data Model

**Lý do:** Mỗi provider dùng thuật ngữ và cấu trúc dữ liệu khác nhau. Nếu không có model chung, mỗi integration là một "snowflake" — tốn effort, dễ bug, khó mở rộng.

```
Canonical Model Architecture:

  Provider A (GHN)          Provider B (GHTK)
  ┌──────────────┐          ┌──────────────┐
  │ tracking_code│          │ waybill_no   │
  │ status: 3    │          │ state: "DONE"│
  │ receiver_name│          │ customer_name│
  └──────┬───────┘          └──────┬───────┘
         │    Adapter/Mapper       │
         └──────────┬──────────────┘
                    │
                    v
  ┌─ Canonical Shipment Model ─────────────┐
  │  tracking_number: string                │
  │  status: CREATED|PICKED_UP|IN_TRANSIT   │
  │          |DELIVERED|FAILED|RETURNED      │
  │  recipient_name: string                 │
  │  estimated_delivery: datetime           │
  │  events: [{time, status, location}]     │
  └─────────────────────────────────────────┘

  Nguyên tắc:
  1. Business logic CHỈ làm việc với canonical model
  2. Mapping provider ↔ canonical nằm trong adapter
  3. Thêm provider mới = viết adapter mới, KHÔNG sửa
     business logic
  4. Canonical model có versioning (v1, v2...)
  5. Mỗi domain 1 canonical model:
     ├─ Shipment (shipping integrations)
     ├─ Payment (payment integrations)
     ├─ Notification (email/SMS integrations)
     └─ Product (catalog sync integrations)
```

**Deliverables cụ thể:**
- [ ] Canonical model cho Shipment, Payment, Notification
- [ ] Adapter interface + implementation cho mỗi provider hiện có
- [ ] Validation layer: canonical model phải valid trước khi persist
- [ ] Migration path cho data cũ → canonical format

#### Priority 9: Configuration Management

**Lý do:** Mỗi merchant có config khác nhau (webhook URL, field mapping, retry policy, notification preferences). Hardcode hoặc quản lý rời rạc → sai config → integration fail mà khó phát hiện.

```
Configuration Layers:

  ┌─ Layer 1: System Defaults ────────────────────┐
  │  Áp dụng cho tất cả, ít khi thay đổi          │
  │  ├─ Default retry: 3 attempts, exponential     │
  │  ├─ Default timeout: 30s                       │
  │  ├─ Default rate limit: 100 req/min/tenant     │
  │  └─ Managed by: engineering team               │
  └────────────────────────────────────────────────┘
         │ override bởi
         v
  ┌─ Layer 2: Per-Provider Config ────────────────┐
  │  Config riêng cho từng provider                │
  │  ├─ Provider rate limit (từ docs/headers)      │
  │  ├─ Auth method: API key / OAuth / HMAC        │
  │  ├─ Webhook signature algorithm                │
  │  ├─ API base URL, version                      │
  │  └─ Managed by: engineering team               │
  └────────────────────────────────────────────────┘
         │ override bởi
         v
  ┌─ Layer 3: Per-Tenant Config ──────────────────┐
  │  Config riêng cho từng merchant                │
  │  ├─ Credentials (trong vault)                  │
  │  ├─ Webhook callback URLs                      │
  │  ├─ Field mappings (nếu có custom fields)      │
  │  ├─ Notification preferences                   │
  │  ├─ Retry policy override (nếu cho phép)       │
  │  └─ Managed by: merchant (qua UI) + support    │
  └────────────────────────────────────────────────┘

  Quản lý:
  - Config stored trong DB, cached in-memory
  - Config change → event → invalidate cache
  - Audit log cho mọi config change
  - Validation: check config hợp lệ trước khi save
  - Dry-run: test config mới trước khi apply
```

**Deliverables cụ thể:**
- [ ] 3-layer config system (system → provider → tenant)
- [ ] Config validation trước khi persist
- [ ] Config change audit log
- [ ] Cache invalidation khi config thay đổi
- [ ] Merchant UI để quản lý config cơ bản

#### Priority 10: Integration Testing Framework

**Lý do:** Provider sandbox thường khác production. Không có testing framework → ship code không tự tin, bug lọt ra production. Cần test tự động cho cả happy path và failure scenarios.

```
Testing Pyramid cho Integrations:

  ┌─ Layer 1: Unit Tests ──────────────────────────┐
  │  ├─ Test adapter logic (mapping, validation)    │
  │  ├─ Test retry logic, circuit breaker behavior  │
  │  ├─ Test idempotency key generation             │
  │  ├─ Mock external APIs hoàn toàn                │
  │  └─ Chạy: mỗi commit, < 2 phút                │
  └─────────────────────────────────────────────────┘

  ┌─ Layer 2: Contract Tests ──────────────────────┐
  │  ├─ Record actual API responses từ sandbox     │
  │  ├─ Replay recorded responses trong tests      │
  │  ├─ Detect: adapter có parse đúng không         │
  │  ├─ Weekly: gọi sandbox thật, so sánh schema    │
  │  │   với recorded → phát hiện breaking changes  │
  │  └─ Chạy: daily, < 10 phút                     │
  └─────────────────────────────────────────────────┘

  ┌─ Layer 3: Chaos/Failure Tests ─────────────────┐
  │  ├─ Simulate: timeout, 500, rate limit, invalid │
  │  │   response, partial response                 │
  │  ├─ Verify: retry hoạt động đúng                │
  │  ├─ Verify: circuit breaker trip đúng threshold │
  │  ├─ Verify: DLQ nhận message khi exhausted      │
  │  ├─ Verify: idempotency prevent duplicates      │
  │  └─ Chạy: mỗi PR, < 5 phút                    │
  └─────────────────────────────────────────────────┘

  ┌─ Layer 4: End-to-End Smoke Tests ──────────────┐
  │  ├─ Gọi sandbox API thật với test merchant      │
  │  ├─ Full flow: connect → execute → webhook      │
  │  ├─ Verify data consistency sau full flow        │
  │  └─ Chạy: deploy to staging, < 15 phút         │
  └─────────────────────────────────────────────────┘

  Tooling:
  - API response recorder (ghi sandbox responses)
  - Failure injector (tạo lỗi giả lập)
  - Test merchant factory (tạo tenant test nhanh)
```

**Deliverables cụ thể:**
- [ ] API response recorder cho mỗi provider sandbox
- [ ] Failure injection library (timeout, 500, rate limit, bad response)
- [ ] Contract test suite chạy daily
- [ ] Chaos test suite chạy per-PR
- [ ] E2E smoke test cho staging deployment
- [ ] Test merchant provisioning script

#### Priority 11: Internal Integration SDK/Framework

**Lý do:** Khi đã có canonical model, config management, và testing framework — bọc tất cả lại thành SDK để thêm integration mới nhanh và consistent.

```
Integration Interface chuẩn:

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
  
  // Built-in (provided by framework, KHÔNG cần implement)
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

**Lợi ích đo lường được:**
- Thêm integration mới: từ 2-3 tuần → 3-5 ngày
- Bug rate giảm: retry/error handling/isolation đã built-in
- Onboarding dev mới: chỉ cần hiểu interface + viết adapter
- Test coverage: testing framework có sẵn, chỉ cần thêm test data

#### Priority 12: Cost Control & Data Retention

**Lý do:** Giai đoạn đầu dễ bỏ qua, nhưng data tăng nhanh (logs, webhook payloads, metrics, audit trails). Không kiểm soát → storage cost tăng vô kiểm soát + query chậm dần.

```
Data Retention Policy:

  ┌─ Hot Data (truy cập thường xuyên) ─────────────┐
  │  Lưu trong: Primary DB / Cache                  │
  │  Retention: 30 ngày                              │
  │  ├─ Active integration state                     │
  │  ├─ Recent operations (đơn hàng, thanh toán)     │
  │  ├─ Pending DLQ messages                         │
  │  └─ Active credentials                           │
  └─────────────────────────────────────────────────┘

  ┌─ Warm Data (truy cập không thường xuyên) ──────┐
  │  Lưu trong: DB archive table / Object storage    │
  │  Retention: 6 tháng                              │
  │  ├─ Completed operations history                 │
  │  ├─ Processed webhook payloads                   │
  │  ├─ Reconciliation reports                       │
  │  └─ Audit logs                                   │
  └─────────────────────────────────────────────────┘

  ┌─ Cold Data (lưu trữ lâu dài) ─────────────────┐
  │  Lưu trong: Object storage (S3/GCS/Azure Blob)  │
  │  Retention: 2 năm (hoặc theo compliance)         │
  │  ├─ Raw webhook payloads (nén)                   │
  │  ├─ Full audit trail                             │
  │  └─ Financial records (payment transactions)     │
  └─────────────────────────────────────────────────┘

  ┌─ Purge (xóa vĩnh viễn) ───────────────────────┐
  │  ├─ Logs > 90 ngày (trừ audit)                  │
  │  ├─ Metrics raw data > 30 ngày (giữ aggregated) │
  │  ├─ Churned merchant data > 90 ngày sau request  │
  │  │   (GDPR right to deletion)                    │
  │  └─ Idempotency keys > 48 giờ                   │
  └─────────────────────────────────────────────────┘

Cost Control Measures:
  ├─ Per-tenant storage tracking (biết ai tốn nhất)
  ├─ Tiered pricing: free tier có storage limit
  ├─ Auto-archive job: hot → warm → cold
  ├─ Compression cho webhook payloads và logs
  ├─ DB index cleanup: drop unused indexes quarterly
  └─ Monthly cost review: storage + compute + API calls
```

**Deliverables cụ thể:**
- [ ] Data retention policy document (đã mô tả ở trên)
- [ ] Auto-archive cron job: hot → warm → cold
- [ ] Per-tenant storage usage tracking
- [ ] Purge job cho expired data
- [ ] Monthly cost dashboard (storage, compute, external API calls)
- [ ] Alert khi storage cost tăng > 20% so với tháng trước

---

## Phần 3: Quyết Định CỐ TÌNH Hoãn Lại

### Hoãn: Microservices Architecture

**Quyết định:** Giữ monolith (hoặc modular monolith) trong 6 tháng tới. KHÔNG tách thành microservices.

**Lý do chi tiết:**

| Khía cạnh | Microservices (nếu làm bây giờ) | Modular Monolith (giữ lại) |
|------------|----------------------------------|---------------------------|
| **Team size** | Team 3-5 người → overhead quản lý services > value | Một repo, một deploy, dễ quản lý |
| **Tốc độ phát triển** | Chậm hơn 2-3x do infra overhead | Nhanh, refactor dễ, deploy đơn giản |
| **Debug** | Distributed tracing phức tạp | Stack trace đơn giản, reproduce dễ |
| **Consistency** | Eventual consistency → phức tạp cho payment/order | Strong consistency dễ đảm bảo |
| **Cost** | Nhiều services = nhiều infra cost | Một service = cost tối thiểu |
| **Khi nào nên chuyển** | >10 devs, >50k merchants, bottleneck rõ ràng | ← Hiện tại chưa đến mức này |

**Pre-condition để xem xét lại quyết định này:**
1. Team size > 8-10 developers
2. Deploy frequency bị bottleneck vì conflict
3. Một module cụ thể cần scale độc lập (vd: webhook processing)
4. Đã có monitoring/tracing mature

**Cách chuẩn bị để chuyển đổi dễ dàng sau này:**
```
Modular Monolith Structure:
src/
├── modules/
│   ├── integrations/          # Có thể tách thành service riêng sau
│   │   ├── shipping/
│   │   ├── payment/
│   │   └── notification/
│   ├── merchants/             # Merchant management
│   ├── webhooks/              # Webhook processing  
│   └── core/                  # Shared domain logic
├── shared/
│   ├── messaging/             # Internal event bus (→ message queue sau)
│   ├── persistence/           # Data access layer
│   └── infrastructure/        # Cross-cutting concerns

Nguyên tắc:
• Modules giao tiếp qua interfaces, KHÔNG import trực tiếp
• Mỗi module có schema DB riêng (schema separation)
• Internal events qua in-process event bus (dễ swap sang queue sau)
• Shared chỉ chứa utilities, KHÔNG chứa business logic
```

---

## Phần 4: Quy Trình Chuẩn End-to-End

### 4.1. Quy trình thêm Integration mới

```
Checklist khi thêm integration mới:

□ Phase 1: Research (1-2 ngày)
  ├─ □ Đọc API docs của provider
  ├─ □ Xác định operations cần hỗ trợ
  ├─ □ Kiểm tra rate limits, auth method
  ├─ □ Kiểm tra webhook support & signature verify
  └─ □ Đánh giá API stability (changelog, versioning)

□ Phase 2: Implementation (3-5 ngày)
  ├─ □ Implement IntegrationProvider interface
  ├─ □ Credential encryption & storage
  ├─ □ Webhook handler + signature verification
  ├─ □ Error mapping (provider errors → internal errors)
  ├─ □ Retry config phù hợp với provider limits
  └─ □ Circuit breaker thresholds

□ Phase 3: Testing (2-3 ngày)
  ├─ □ Unit tests cho mọi operation
  ├─ □ Integration tests với sandbox/staging API
  ├─ □ Chaos testing: simulate timeout, 500, rate limit
  ├─ □ Webhook replay testing
  └─ □ Idempotency testing (gửi cùng request 2 lần)

□ Phase 4: Rollout (1-2 ngày)
  ├─ □ Feature flag: bật cho internal testing trước
  ├─ □ Canary: bật cho 5% merchants, monitor 24h
  ├─ □ Gradual rollout: 25% → 50% → 100%
  ├─ □ Monitoring alerts đã configure
  └─ □ Runbook cho on-call team
```

### 4.2. Quy trình xử lý Incident

```
Khi integration bị lỗi:

T+0 min:  Alert triggered
          ├─ Auto: Circuit breaker OPEN
          ├─ Auto: Requests vào DLQ
          └─ Auto: Status page cập nhật

T+5 min:  On-call engineer acknowledge
          ├─ Kiểm tra: provider status page
          ├─ Kiểm tra: logs cho error pattern
          └─ Xác định: issue bên mình hay provider?

T+15 min: Communication
          ├─ Nếu provider issue: thông báo merchants affected
          ├─ Nếu our issue: bắt đầu fix
          └─ Update internal channel

T+resolve: Recovery
          ├─ Circuit breaker → HALF-OPEN → test
          ├─ DLQ drain: process pending operations
          ├─ Verify: data consistency check
          └─ Post-mortem trong 48h
```

### 4.3. Ma trận quyết định: Khi nào cần handle riêng

| Tình huống | Hành động | Lý do |
|------------|-----------|-------|
| Payment API timeout | Retry NHƯNG check trạng thái trước | Tránh charge 2 lần |
| Shipping API timeout | Retry bình thường | Tạo 2 shipment ít hại hơn charge 2 lần |
| Webhook trùng lặp | Deduplicate bằng webhook ID | An toàn, không side effect |
| Provider deprecated API | Log warning, plan migration | Không panic, thường có 6-12 tháng buffer |
| Merchant credentials expired | Block integration, notify merchant | Không retry với bad credentials |
| Rate limit hit | Backoff, queue remaining, notify nếu kéo dài | Provider sẽ block nếu tiếp tục |

---

## Phần 5: Metrics & KPIs Để Đo Lường Thành Công

| Metric | Target | Cách đo |
|--------|--------|---------|
| **Integration uptime** | >99.5% per provider | (successful calls / total calls) × 100 |
| **Webhook processing latency** | p95 < 5 giây | Từ lúc nhận webhook → xử lý xong |
| **DLQ size** | < 50 messages sustained | Monitor queue depth |
| **Mean time to detect (MTTD)** | < 5 phút | Từ lúc lỗi xảy ra → alert |
| **Mean time to recover (MTTR)** | < 30 phút | Từ lúc detect → service restored |
| **New integration time** | < 5 ngày dev | Tracking per integration |
| **Merchant-reported issues** | Giảm 50% mỗi tháng | Support ticket count |

---

## Tổng Kết

```
Timeline tổng quan:

Tháng 1: Nền tảng tin cậy & Tenant Isolation
          → P1: Retry, Rate limiting, Backpressure, Circuit breaker, DLQ, Idempotency
          → P2: Multi-tenant isolation (data, credential, resource)
          → P3: Metrics & Observability system (tracing, dashboards)
          
Tháng 2: Data Integrity & Provider Management
          → P4: Provider health monitoring (active + passive + contract test)
          → P5: Data reconciliation jobs (scheduled + on-demand)
          → P6: Credential lifecycle management (expiry, rotation, cleanup)
          → P7: Webhook processing pipeline

Tháng 3: Developer Velocity & Operational Maturity
          → P8:  Canonical data model (Shipment, Payment, Notification)
          → P9:  Configuration management (3-layer: system → provider → tenant)
          → P10: Integration testing framework (unit, contract, chaos, E2E)
          → P11: Internal Integration SDK/Framework
          → P12: Cost control & data retention policy

Hoãn lại: Microservices
          → Giữ modular monolith
          → Chuẩn bị boundaries rõ ràng để tách sau
          → Xem xét lại khi team >8 người hoặc có bottleneck rõ
```

> **Nguyên tắc xuyên suốt:** Mỗi quyết định phải đảm bảo merchant KHÔNG BAO GIỜ mất data hoặc bị charge sai. Reliability trước, features sau.
