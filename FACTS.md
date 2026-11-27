# Canonical fact sheet: Caramel AI (fictional) — every number in the knowledge base MUST match this file

Caramel AI is a FICTIONAL company. All domains use the reserved `.example` TLD. Never use a real company's name, brand, price or URL.

## Company and product
- Company: Caramel AI. Product: the Caramel Inference API (LLM inference as a service).
- Console (web dashboard): https://console.caramel.example
- Docs: https://docs.caramel.example  — Pricing page: https://caramel.example/pricing — Status page: https://status.caramel.example — Community forum: https://community.caramel.example
- Emails: support@caramel.example, billing@caramel.example, security@caramel.example, sales@caramel.example
- Structure: Organization → Projects → API keys. Rate limits, usage and spend limits are per project. Billing is per organization.

## Base URLs and regions
- Default (us-east, Virginia): https://api.caramel.example/v1
- eu-west (Frankfurt): https://eu-west.api.caramel.example/v1
- ap-south (Mumbai): https://ap-south.api.caramel.example/v1
- A project has one home region chosen at creation; it cannot be changed later (create a new project instead). Calling another region's URL with the key returns 403 `region_mismatch`.
- EU data residency (data processed and stored only in eu-west) is available on Scale and Enterprise tiers.

## API keys and authentication
- Header: `Authorization: Bearer <key>`. SDK env var: `CARAMEL_API_KEY`.
- Key prefixes: `crml_live_` (production) and `crml_test_` (test keys: free, only work with caramel-swift-8b, limited to 10 requests per minute, responses are real but marked `"test": true`).
- Created in Console → Project → Settings → API keys. A key is shown only once at creation.
- Scopes: `inference` (chat, completions, embeddings, batches), `read_usage` (GET /v1/usage only), `full` (everything incl. key management API). Default scope: `inference`.
- Max 20 active keys per project.
- Revocation takes effect within 60 seconds globally.
- Optional key expiry: 30, 90, 180 or 365 days. Expired keys return 401 `api_key_expired`.
- Leaked keys detected on public GitHub are auto-revoked and the org owner is emailed.

## Endpoints (all under /v1)
- POST /v1/chat/completions — main endpoint
- POST /v1/completions — legacy text completions (deprecated, still supported until 2027-06-30)
- POST /v1/embeddings
- GET /v1/models, GET /v1/models/{id}
- POST /v1/batches, GET /v1/batches/{id}, POST /v1/batches/{id}/cancel
- POST /v1/files (batch input upload)
- GET /v1/usage?start=YYYY-MM-DD&end=YYYY-MM-DD&group_by=model|key|day
- POST /v1/moderations
- API version: path version `v1`; optional header `Caramel-Version: 2026-09-01` pins behavior to a dated version; latest dated version is 2026-09-01.

## Request conventions
- Response header `X-Request-Id` on every response; include it in support tickets.
- `Idempotency-Key` header on POST: keys are stored 24 hours; same key + different body → 409 `idempotency_conflict`.
- Max request body for JSON API requests: 10 MB → otherwise 413 `payload_too_large`. Batch input files uploaded to POST /v1/files have their own limit (200 MB per file).
- List endpoints paginate with `limit` (default 20, max 100) and `after` cursor.

## Chat completions request fields
- `model` (required), `messages` (required; roles: system, user, assistant, tool)
- `max_tokens` default 1024 (cannot exceed the model's max output)
- `temperature` 0–2, default 0.7; `top_p` 0–1, default 1.0
- `stop`: up to 4 sequences
- `stream` (bool, default false); `stream_options: {"include_usage": true}` adds usage to the final chunk
- `seed` (best-effort determinism)
- `response_format`: `{"type":"text"}` (default), `{"type":"json_object"}`, or `{"type":"json_schema","json_schema":{...}}`
- `tools` (max 128 tools), `tool_choice`: auto | none | required | {"type":"function","function":{"name":"..."}}
- `reasoning_effort`: low | medium | high (only caramel-reason-120b; default medium)
- `user`: optional end-user id for abuse monitoring

## Response
- `id`, `object: "chat.completion"`, `created`, `model`, `choices[].message`, `choices[].finish_reason`, `usage {prompt_tokens, completion_tokens, reasoning_tokens, cached_tokens, total_tokens}`
- finish_reason values: `stop`, `length`, `tool_calls`, `content_filter`

## Streaming (SSE)
- `stream: true` → `Content-Type: text/event-stream`; each event line `data: {chunk JSON}`; stream ends with `data: [DONE]`.
- Chunk: `choices[0].delta.content`; reasoning model also sends `choices[0].delta.reasoning_content` before content.
- Heartbeat comment line `: keep-alive` every 15 seconds.
- Server closes the stream if no token is produced for 60 seconds (`stream_idle_timeout`).
- Errors after streaming started arrive as `data: {"error": {...}}` followed by `data: [DONE]`.

## Models
| Model | Type | Context window | Max output | Notes |
|---|---|---|---|---|
| caramel-swift-8b | chat | 32,768 tokens | 4,096 | fastest; typical time to first token ~150 ms |
| caramel-core-70b | chat | 131,072 tokens | 8,192 | general purpose, best default; TTFT ~350 ms |
| caramel-reason-120b | chat, reasoning | 200,000 tokens | 16,384 (incl. reasoning tokens) | step-by-step reasoning; TTFT ~1.2 s (low) to several seconds (high) |
| caramel-coder-34b | chat, code | 65,536 | 8,192 | code generation and review |
| caramel-vision-34b | chat, image input | 65,536 | 4,096 | PREVIEW: images (PNG, JPEG, WebP; max 5 images per request, max 2 MB each, so a full request stays under the 10 MB body limit); not covered by SLA |
| caramel-embed-v2 | embeddings | 8,192 tokens input | — | 1,024 dimensions default; `dimensions` parameter accepts 256, 512 or 1024; vectors are L2-normalized |
- Deprecated: `caramel-core-v1` — deprecated 2026-07-01, RETIRED 2026-12-31. After retirement requests return 404 `model_retired`. Migrate to caramel-core-70b.
- Deprecation policy: at least 90 days notice by email and changelog; deprecated models keep working until the retirement date.
- Aliases: `caramel-core-latest` points to caramel-core-70b.

## Pricing (USD per 1 million tokens) — ONLY these three models are priced in the docs
| Model | Input | Output | Cached input |
|---|---|---|---|
| caramel-swift-8b | $0.10 | $0.30 | $0.025 |
| caramel-core-70b | $0.60 | $1.80 | $0.15 |
| caramel-reason-120b | $2.50 | $10.00 | $0.625 |
- Reasoning tokens are billed as output tokens.
- Prices for caramel-coder-34b, caramel-vision-34b and caramel-embed-v2 are NOT in the docs: "see https://caramel.example/pricing". The docs must NEVER state a number for them.
- Batch API: 50% discount on input and output.
- Prompt caching: cached input billed at 25% of the input price (see column).
- Test keys (`crml_test_`) are free.

## Prompt caching
- Automatic for identical prompt prefixes of at least 1,024 tokens; cache lifetime 5 minutes, refreshed on each hit; `usage.cached_tokens` shows hits. No code change needed. Works on swift, core, reason.

## Batch API
- Upload a JSONL file via POST /v1/files (purpose `batch`), max 50,000 requests or 200 MB per file; create batch with `completion_window: "24h"`; results within 24 hours (most finish in under 2 hours); 50% cheaper; batch requests do not count against RPM/TPM; results kept 30 days.

## Embeddings API
- Input: a string or an array of up to 256 strings; each up to 8,192 tokens. Model caramel-embed-v2. `dimensions` 256/512/1024. `encoding_format`: float (default) or base64.

## Usage tiers and rate limits (per project, per model)
| Tier | How you get it | Requests/min (RPM) | Tokens/min (TPM) | Concurrent streams | Other |
|---|---|---|---|---|---|
| Free | sign up | 20 | 40,000 | 2 | 200 requests per day; $5 trial credit valid 30 days |
| Developer | add a payment method | 500 | 500,000 | 20 | — |
| Scale | automatic after $500 cumulative paid spend AND 14 days since first payment | 3,000 | 4,000,000 | 100 | EU residency available |
| Enterprise | contract with sales | custom | custom | custom | ZDR, 24/7 support |
- caramel-reason-120b RPM and TPM limits are one fifth (1/5) of the table values: Free 4 RPM / 8,000 TPM, Developer 100 RPM / 100,000 TPM, Scale 600 RPM / 800,000 TPM. Concurrent-stream and daily limits are the same as the table.
- Tier upgrades are automatic and checked hourly; no downgrade except on payment failure.
- Rate-limit response headers: `X-RateLimit-Limit-Requests`, `X-RateLimit-Remaining-Requests`, `X-RateLimit-Limit-Tokens`, `X-RateLimit-Remaining-Tokens`, `X-RateLimit-Reset-Requests` and `X-RateLimit-Reset-Tokens` (seconds until reset), and `Retry-After` (seconds) on 429.
- TPM counts prompt tokens + max_tokens at admission time (so lower max_tokens helps), corrected after completion.

## 429 types (all HTTP 429, error.type `rate_limit_error`)
- `rate_limit_exceeded` — RPM or TPM exceeded; wait `Retry-After`.
- `concurrency_limit_exceeded` — too many simultaneous streams.
- `daily_limit_exceeded` — Free tier 200 requests/day; resets 00:00 UTC.
- (spend problems are NOT 429: see 402)
- Recommended retry: exponential backoff with full jitter, base 1 s, factor 2, cap 32 s, max 6 retries; always honor `Retry-After` when present; never retry 400/401/403/404/422.

## Error codes
Body: `{"error": {"type": "...", "code": "...", "message": "...", "param": "...", "request_id": "..."}}`
| HTTP | type | common codes | retry? |
|---|---|---|---|
| 400 | invalid_request_error | invalid_parameter, missing_parameter, invalid_json | no |
| 401 | authentication_error | invalid_api_key, api_key_expired, missing_api_key | no |
| 402 | billing_error | spend_limit_reached, payment_failed, trial_expired | no (fix billing) |
| 403 | permission_error | insufficient_scope, region_mismatch, model_not_enabled | no |
| 404 | not_found_error | model_not_found, model_retired, batch_not_found | no |
| 408 | timeout_error | request_timeout (client sent request too slowly) | yes |
| 409 | conflict_error | idempotency_conflict | no |
| 413 | invalid_request_error | payload_too_large | no |
| 422 | invalid_request_error | context_length_exceeded, max_tokens_too_large | no (shorten) |
| 429 | rate_limit_error | see above | yes, with backoff |
| 500 | api_error | internal_error | yes |
| 502 | api_error | bad_gateway | yes |
| 503 | overloaded_error | model_overloaded, service_unavailable | yes, with backoff |
| 504 | timeout_error | gateway_timeout (generation exceeded 600 s) | yes, or stream / reduce max_tokens |
- Requests that fail with 4xx or 5xx are not billed.

## Timeouts
- Server-side max duration for a non-streaming request: 600 seconds → 504 `gateway_timeout`.
- Stream idle timeout: 60 seconds without a token.
- Recommended client settings: connect timeout 10 s; read timeout 120 s for non-streaming (300 s for caramel-reason-120b with reasoning_effort high); for streaming, a first-token timeout of 30 s and an idle timeout of 60 s.

## Latency guidance
- Typical TTFT (p50, us-east, prompt under 2,000 tokens): swift ~150 ms, core ~350 ms, reason ~1.2 s at low effort.
- Output speed (typical): swift ~180 tokens/s, core ~90 tokens/s, reason ~60 tokens/s.
- Tips: stream; choose the smallest model that works; lower max_tokens; keep stable prompt prefixes ≥1,024 tokens for caching; reuse HTTP connections (keep-alive); call the closest region; use Batch API for offline work; reduce reasoning_effort.

## Billing
- Billed per token, monthly in arrears, per organization; invoice issued on the 1st of each month in USD; card charged automatically; Enterprise can pay by invoice, net 30.
- Prepaid credits: buy $10 to $10,000 in Console; credits are used before the card; expire 12 months after purchase.
- Free trial: $5 credit, expires 30 days after sign-up → 402 `trial_expired` after that until a payment method is added.
- Spend limits per project: email alert at 80% of the monthly limit; at 100% requests return 402 `spend_limit_reached` until the limit is raised or the month resets (00:00 UTC on the 1st).
- Taxes (VAT/GST) added based on billing address.
- Failed requests (4xx/5xx) are not billed. Streams cancelled by the client are billed for tokens generated up to cancellation.
- Billing disputes and refunds: email billing@caramel.example within 30 days of the invoice date.
- Payment failure: 7-day grace period, then the organization drops to Free tier limits.

## Usage monitoring
- Console → Usage: per project/model/key/day, updated every 5 minutes.
- GET /v1/usage requires a key with `read_usage` or `full` scope; data up to 13 months back.
- Usage export as CSV from Console.

## Data, privacy and security
- API inputs and outputs are NOT used to train models.
- Default retention: 30 days for abuse monitoring, then deleted. Zero Data Retention (ZDR) available on Enterprise (nothing stored after the response).
- Encryption: TLS 1.2+ in transit, AES-256 at rest.
- Compliance: SOC 2 Type II, ISO 27001; GDPR Data Processing Agreement available in Console for all paid tiers.
- Console request logs show metadata only (time, model, tokens, status, request id), never prompt content.
- Report vulnerabilities to security@caramel.example.

## Reliability and SLA
- SLA: Enterprise 99.9% monthly uptime; Scale 99.5%; no SLA on Free and Developer; preview models (caramel-vision-34b) excluded.
- Service credits (Enterprise): 10% of monthly fee if uptime < 99.9%, 25% if < 99.0%; Scale: 10% if < 99.5%. Claim within 30 days via support.
- Status page https://status.caramel.example with email/RSS/webhook subscriptions; incident updates every 30 minutes during an incident.

## Support plans
| Tier | Channel | First response target |
|---|---|---|
| Free | community forum | best effort |
| Developer | email support@caramel.example | 2 business days |
| Scale | email + Console chat | 1 business day |
| Enterprise | 24/7 phone, email, shared Slack channel | P1 1 hour, P2 4 hours, P3 1 business day |
- Always include X-Request-Id, timestamp (UTC), model and project id. Never send your API key to support.

## SDKs
- Python: `pip install caramel-ai` (current 2.3.0), `import caramel`, `client = caramel.Client()` reads CARAMEL_API_KEY; `client.chat.completions.create(...)`; built-in retries default 2 (configurable `max_retries`), default timeout 120 s.
- JavaScript/TypeScript: `npm install @caramel-ai/sdk` (2.3.0), `import Caramel from "@caramel-ai/sdk"`, `const client = new Caramel()`; Node 18+.
- Java: Maven `ai.caramel:caramel-java:2.3.0`, Java 17+, `CaramelClient client = CaramelClient.fromEnv();`.
- OpenAI compatibility: chat completions and embeddings accept OpenAI-style requests at base URL https://api.caramel.example/v1, so OpenAI SDKs and Spring AI's OpenAI starter work by changing the base URL and key. Not supported via compatibility: assistants/threads, audio, image generation.
- Spring AI: use spring-ai-starter-model-openai with `spring.ai.openai.base-url=https://api.caramel.example` and `spring.ai.openai.api-key=${CARAMEL_API_KEY}` and `spring.ai.openai.chat.options.model=caramel-core-70b`.

## Safety
- All chat requests pass a content filter; blocked output ends with finish_reason `content_filter`.
- POST /v1/moderations is free and returns category flags (hate, harassment, self_harm, sexual, violence, illicit) with scores 0–1.
- Acceptable Use Policy at https://caramel.example/aup.

## Changelog (2026)
- 2026-02-10: caramel-reason-120b general availability.
- 2026-04-02: Prompt caching launched (automatic).
- 2026-05-20: ap-south (Mumbai) region launched.
- 2026-07-01: caramel-core-v1 deprecated (retirement 2026-12-31).
- 2026-08-15: caramel-vision-34b preview.
- 2026-09-01: API dated version 2026-09-01 (adds reasoning_tokens to usage, json_schema response format GA).
- 2026-10-12: Concurrent stream limits raised (Developer 10 → 20).
- 2026-11-03: SDKs 2.3.0 (Python, JS, Java) with automatic Retry-After handling.
