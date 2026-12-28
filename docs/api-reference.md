# API Reference

Local development base URL: `http://localhost:8000`  
All payloads and responses use JSON (`Content-Type: application/json`).

## Authentication and common rules

- **Required header on products:** `X-API-Key: <your-key>`, or the RapidAPI
  proxy headers described below when called through RapidAPI.
- **Public routes (no `X-API-Key`):** `/v1/marketplace/azure/landing`,
  `/v1/marketplace/azure/webhook` and `/v1/marketplace/rapidapi/webhook` (the
  RapidAPI webhook requires `X-RapidAPI-Webhook-Secret`).
- **Maximum `text` length:** depends on the plan — `FREE` 2,000, `BASIC` 5,000,
  `PROFESSIONAL` 20,000, `ULTRA`/`MEGA`/`CUSTOM`/`ENTERPRISE` and static keys 50,000
  characters. Texts above the plan limit return `422`.
- **Opt-in audit:** `X-Enable-Audit-Log: true` records metadata only (endpoint,
  customer, count and detected types). The text itself is never stored.
- **Locale:** required in PII Detect, PII Redact, GDPR/LGPD Score and Sensitive Risk
  Classifier; it must be one of the 29 supported locales. It is not used by Content
  Moderation.

### RapidAPI authentication

Requests routed through RapidAPI do not require `X-API-Key`. RapidAPI's runtime
forwards these headers, which the backend validates:

| Header | Required | Purpose |
| --- | --- | --- |
| `X-RapidAPI-Proxy-Secret` | Yes | Must match `RAPIDAPI_PROXY_SECRET`; requests with a missing or wrong secret return `403` |
| `X-RapidAPI-Host` | When `RAPIDAPI_HOST` is set | Must match the configured host; mismatches return `403` |
| `X-RapidAPI-Key` | Yes (or `X-RapidAPI-User`) | Subscriber identity; the value is SHA-256 hashed and never stored raw |
| `X-RapidAPI-User` | Fallback | Used when the proxy does not forward `X-RapidAPI-Key` |
| `X-RapidAPI-Subscription` | No | Mapped to a plan tier via `RAPIDAPI_PLAN_MAPPING`; missing defaults to `FREE` |

Default subscription mapping: `FREE -> FREE`, `BASIC -> BASIC`, `PRO -> PROFESSIONAL`,
`ULTRA -> ULTRA`, `MEGA -> MEGA`, `CUSTOM -> CUSTOM`. Override with
`RAPIDAPI_PLAN_MAPPING` (comma-separated `SUBSCRIPTION=PLAN_TIER`). Unknown
subscriptions and invalid mapping configuration return `403`/`500`.

The mapped plan is applied to the per-second rate limit, the monthly quota and the
maximum text length. When
Redis is configured, the customer record is created or synchronized on each request
if the plan changed. Revoked or suspended customers are rejected with `403` and are
not reactivated by request headers; use the RapidAPI webhook to revoke a subscription
immediately.

## 1. PII Detect

`POST /v1/pii/detect`

Finds occurrences of personal/sensitive data in the text.

**Request**

```json
{
  "text": "My email is ana@company.com",
  "locale": "en-US"
}
```

**Response `200`**

```json
{
  "entities": [
    {
      "entity_type": "EMAIL",
      "value": "ana@company.com",
      "start": 12,
      "end": 27,
      "confidence": 0.95
    }
  ],
  "count": 1,
  "has_findings": true
}
```

Each entity includes `entity_type`, the matched value, `start`/`end` offsets (end is
exclusive) and `confidence` between `0.0` and `1.0`.

## 2. PII Redact

`POST /v1/pii/redact`

Detects and anonymizes the entities found in the text.

**Request**

```json
{
  "text": "My email is ana@company.com",
  "locale": "en-US",
  "strategy": "MASK"
}
```

`strategy` is optional and accepts:

| Value | Effect |
| --- | --- |
| `MASK` (default) | Replaces each entity with `*` repeated to its original length |
| `TOKENIZE` | Replaces with a numbered token per type, e.g. `<EMAIL_1>` |
| `GENERALIZE` | Replaces with a type marker, e.g. `[EMAIL]` |

**Response `200`**

```json
{
  "redacted_text": "My email is ***************",
  "entities_found": 1,
  "entity_types": ["EMAIL"]
}
```

## 3. GDPR/LGPD Score

`POST /v1/gdpr_lgpd/score`

Generates a GDPR/LGPD compliance opinion about a text (privacy policy, form, contract,
etc.). The risk level is calculated **deterministically** from detected entities; the
LLM generates only `score`, `findings` and `recommendations`.

**Request**

```json
{
  "text": "Privacy policy text...",
  "locale": "en-US"
}
```

**Response `200`**

```json
{
  "score": 70,
  "risk_level": "MEDIUM",
  "findings": ["Email collected without an explicit purpose"],
  "recommendations": ["Add a specific-purpose clause"],
  "entities_found": 1
}
```

- `score`: integer between `0` and `100` (100 = fully compliant).
- `risk_level`: `LOW`, `MEDIUM`, `HIGH` or `CRITICAL`.
- `findings` and `recommendations`: up to 5 items each.
- Requires `DEEPSEEK_API_KEY` (primary) and optionally `ANTHROPIC_API_KEY` (backup), according to `LLM_PROVIDER` and `LLM_FALLBACK_PROVIDER`.

## 4. Sensitive Risk Classifier

`POST /v1/risk/classify`

Classifies the risk of a continuous stream snippet (chat, ticket, log) based on the
sensitive entities present.

**Request**

```json
{
  "text": "Patient reports an HIV diagnosis",
  "locale": "en-US"
}
```

**Response `200`**

```json
{
  "risk_level": "CRITICAL",
  "entities_found": 1,
  "entity_types": ["HEALTH_DATA"]
}
```

Classification is deterministic: the final level is the highest severity among the
detected types (`LOW` when no entity is found).

## 5. Content Moderation

`POST /v1/moderation/analyze`

Analyzes abusive/unlawful content via LLM. **Does not require `locale`** and detects
content regardless of the input language.

**Request**

```json
{
  "text": "text to analyze"
}
```

**Response `200`**

```json
{
  "flagged": true,
  "categories": ["HATE_SPEECH", "INSULT_PROFANITY"],
  "findings": [
    {
      "category": "HATE_SPEECH",
      "excerpt": "identified excerpt",
      "explanation": "brief explanation"
    }
  ]
}
```

- `flagged`: `true` when there is at least one finding.
- `categories`: sorted list of unique categories.
- `findings`: individual findings with `category`, optional `excerpt` and optional
  `explanation`.

Possible categories: `SUICIDE_SELF_HARM`, `HOMOPHOBIA`, `XENOPHOBIA`, `PEDOPHILIA`,
`RACISM`, `MISOGYNY`, `VIOLENCE_INCITEMENT`, `HATE_SPEECH`, `INSULT_PROFANITY`,
`SEXUAL_CONTENT`.

## 6. Azure Marketplace — landing

`GET /v1/marketplace/azure/landing?token=<x-ms-marketplace-token>`

**Public** route used as the Landing Page URL in Partner Center. It resolves the opaque
Azure token, maps `planId` to `PlanTier` (`FREE`, `BASIC`, `PROFESSIONAL`, `ENTERPRISE`), creates
or reuses the customer, issues the API key and activates the subscription.

**Response `200`**

```json
{
  "api_key": "service-issued-key",
  "plan": "PROFESSIONAL",
  "subscription_id": "azure-subscription"
}
```

Requires `REDIS_URL` and Azure credentials. An unmapped `planId` returns a domain error
(`UnsupportedPlanError`).

## 7. Azure Marketplace — webhook

`POST /v1/marketplace/azure/webhook`

**Public** route used as the Webhook URL in Partner Center. Receives the operation
notification, fetches the full details from Azure, updates the customer and acknowledges
processing.

**Request**

```json
{
  "id": "operation-id",
  "subscriptionId": "subscription-id"
}
```

**Response `204`** (no body)

Handled operations:

- `Subscribe` / `Reinstate` → customer `ACTIVE`
- `Suspend` → customer `SUSPENDED`
- `Unsubscribe` → customer `UNSUBSCRIBED`
- `ChangePlan` → updates `plan` according to the mapped `planId`
- `ChangeQuantity` → acknowledged and ignored (the product is not seat-licensed)

## 8. RapidAPI subscription webhook

`POST /v1/marketplace/rapidapi/webhook`

**Public** route called by RapidAPI to notify subscription lifecycle changes. It
does not use `X-API-Key`; instead it requires `X-RapidAPI-Webhook-Secret` matching
`RAPIDAPI_WEBHOOK_SECRET` (or `X-RapidAPI-Proxy-Secret` matching
`RAPIDAPI_PROXY_SECRET` as a fallback). Missing/wrong secret returns `403`; an
unconfigured secret returns `500`; a cancellation payload without a subscriber
identifier returns `400`. `REDIS_URL` is required to persist the revocation.

**Request**

```http
POST /v1/marketplace/rapidapi/webhook
X-RapidAPI-Webhook-Secret: <secret>
Content-Type: application/json

{
  "event": "subscription.cancelled",
  "user": "rapidapi-username"
}
```

Accepted identifier fields (aliases and identifiers nested under `data`, `payload`
or `subscription` are also accepted): `user`/`username`/`rapidapi_user`,
`api_key`/`rapidapi_key`, `subscription_id`/`subscriptionId` and
`customer_id`/`customerId`. The internal subscriber ID is derived with the same
SHA-256 scheme used for RapidAPI authentication; raw keys are never stored.

- **Revocation events:** event/status containing `cancel`, `unsubscribe`, `revoke`,
  `expired`, `delete` or `inactive` (for example `subscription.cancelled`,
  `subscription.canceled`, `subscription.unsubscribed`, `subscription.deleted` or
  status `CANCELED`) mark the customer as `UNSUBSCRIBED` immediately. If the
  subscriber has not made a request yet, a revoked placeholder record is created so
  a later request cannot activate it.
- **Activation events:** `subscription.created`, `subscription.activated`,
  `subscription.reinstated` or status `ACTIVE` mark the customer as `ACTIVE`, allowing
  a new subscription to lift a prior revocation.
- **Other events** are acknowledged idempotently as `204` without changes.

**Response `204`** (no body)

After revocation, the next product request from that subscriber is rejected with
`403` (`{"detail": "RapidAPI subscription is not active."}`) before rate limiting
or product processing.

## Error codes

| Status | Meaning |
| --- | --- |
| `400` | Domain error (e.g. unknown subscription, unmapped planId, webhook payload without subscriber identifier) |
| `401` | Missing `X-API-Key` or RapidAPI subscriber identity |
| `403` | Invalid API key, inactive/suspended/revoked customer, invalid RapidAPI proxy secret/host/webhook secret or unknown RapidAPI subscription |
| `422` | Invalid payload, empty text, text above the plan maximum length or invalid locale |
| `429` | Rate limit exceeded; `Retry-After` header gives the seconds to wait |
| `500` | Missing/invalid server configuration (e.g. API key, `RAPIDAPI_PROXY_SECRET`, `RAPIDAPI_WEBHOOK_SECRET`, `RAPIDAPI_PLAN_MAPPING`, missing `REDIS_URL` for the RapidAPI webhook or LLM key) |
| `502` | Unexpected AI provider error or upstream failure |
| `503` | AI provider unavailable, timeout or connection failure |

Error format:

```json
{
  "detail": "descriptive message"
}
```

## Rate limit

The limit is counted per API key in a fixed window:

- Static keys (`API_KEYS`): use `RATE_LIMIT_MAX_REQUESTS` /
  `RATE_LIMIT_WINDOW_SECONDS` (default 60 req / 60 s).
- Marketplace customers (including RapidAPI subscribers mapped to a plan): use their plan limits:
  - `FREE`: 1 request/s, 100 requests/month, 2,000 chars max
  - `BASIC`: 10 requests/s, 1,000 requests/month, 5,000 chars max
  - `PROFESSIONAL`: 100 requests/s, 10,000 requests/month, 20,000 chars max
  - `ULTRA`: 300 requests/s, 50,000 requests/month, 50,000 chars max
  - `MEGA`: 1,000 requests/s, 250,000 requests/month, 50,000 chars max
  - `CUSTOM`: 1,000 requests/s, 1,000,000 requests/month, 50,000 chars max
  - `ENTERPRISE`: 1,000 requests/s, 100,000 requests/month, 50,000 chars max

The per-second limit uses a fixed 1-second window. The monthly quota is counted per
calendar month (UTC); exceeding either limit returns `429` with `Retry-After`.

The counter uses Redis when `REDIS_URL` is configured; otherwise it stays in memory
(suitable for a single replica only).

## LLM (GDPR/LGPD Score and Content Moderation)

The provider order is configured by the admin via `LLM_PROVIDER` (default `deepseek`)
and `LLM_FALLBACK_PROVIDER` (default `anthropic`). When the primary provider is
unavailable, rate limited, misconfigured or returns an error, the request is retried
automatically on the backup provider. Calls use structured output and map errors to the
HTTP statuses above. No detection, redaction or risk result depends on an LLM.

Successful LLM responses are cached by a SHA-256 key derived from the text hash, locale
(when applicable), product, and provider/model identity. The cache TTL is controlled by
`RESPONSE_CACHE_TTL_SECONDS` (default 3600 seconds; `0` disables caching). Redis is used
when `REDIS_URL` is configured, otherwise an in-memory cache is used.
