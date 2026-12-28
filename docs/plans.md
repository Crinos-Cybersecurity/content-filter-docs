# Plans, rate limits and marketplaces

Content Filter combines generic commercial plans with cloud marketplace integrations.
The plan defines the customer's rate limit, monthly quota and maximum text length;
the marketplace defines how the customer is onboarded, billed and controlled.

## Plans and limits

| Plan (`PlanTier`) | Requests per second | Monthly quota | Max text | Best for |
| --- | --- | --- | --- | --- |
| `FREE` | 1 | 100 | 2,000 chars | Evaluation and prototyping |
| `BASIC` | 10 | 1,000 | 5,000 chars | Pilots, testing and low volume |
| `PROFESSIONAL` | 100 | 10,000 | 20,000 chars | Production products and support workflows |
| `ULTRA` | 300 | 50,000 | 50,000 chars | High-volume products |
| `MEGA` | 1,000 | 250,000 | 50,000 chars | Very high volume and multiple replicas |
| `CUSTOM` | 1,000 | 1,000,000 | 50,000 chars | Negotiated custom quotas |
| `ENTERPRISE` | 1,000 | 100,000 | 50,000 chars | Azure Marketplace enterprise tier |

Both limits are counted per API key:

- **Per-second rate limit:** fixed 1-second window.
- **Monthly quota:** request count per calendar month (UTC), resetting at the start of
  each month.

Texts longer than the plan's maximum length are rejected with `422`. When either request limit (per-second or monthly) is exceeded, the API returns `429` with a `Retry-After` header. Static keys use the global 50,000-character limit. Quota
counters use Redis when `REDIS_URL` is configured (shared across replicas); otherwise
they live in process memory (single replica only).

### Static key vs. marketplace customer

- **Static key** (`API_KEYS` in the environment): uses the global limit configured by
  `RATE_LIMIT_MAX_REQUESTS` / `RATE_LIMIT_WINDOW_SECONDS` (default 60 req / 60 s). It is
  intended for admin and development use.
- **Marketplace customer**: uses their own plan limit (`Customer.rate_limit_policy`). A
  suspended or canceled subscription loses access immediately, even with the correct key.

The counter uses **Redis** when `REDIS_URL` is configured — required for multi-replica
deployments. Without Redis, the limit stays in process memory (suitable for a single
instance only).

## Marketplaces

| Marketplace | Status |
| --- | --- |
| `AZURE` | Full integration implemented: landing page, token resolution, activation, operations webhook and acknowledgement |
| `AWS` | Present in the domain (`Marketplace`); onboarding integration pending |
| `GCP` | Present in the domain (`Marketplace`); onboarding integration pending |
| `RAPIDAPI` | Proxy authentication, plan mapping, lazy customer synchronization and subscription lifecycle webhook (immediate revocation/activation) implemented |

Plans (`PlanTier`) are shared across marketplaces; each integration translates the
marketplace `planId` to the corresponding tier. For Azure, the current mapping is:

| Azure `planId` | `PlanTier` |
| --- | --- |
| `free` | `FREE` |
| `basic` | `BASIC` |
| `professional` | `PROFESSIONAL` |
| `enterprise` | `ENTERPRISE` |

An unmapped `planId` raises `UnsupportedPlanError`.

For RapidAPI, the default mapping from `X-RapidAPI-Subscription` is:

| RapidAPI subscription | `PlanTier` |
| --- | --- |
| `FREE` | `FREE` |
| `BASIC` | `BASIC` |
| `PRO` | `PROFESSIONAL` |
| `ULTRA` | `ULTRA` |
| `MEGA` | `MEGA` |
| `CUSTOM` | `CUSTOM` |


## RapidAPI flow

RapidAPI terminates consumer authentication and proxies requests to the backend with
`X-RapidAPI-Proxy-Secret`, `X-RapidAPI-Subscription`, `X-RapidAPI-User` and related
headers. The backend:

1. Detects RapidAPI requests by the presence of supported RapidAPI headers (proxy
   secret, key, subscription, user or host).
2. Validates `X-RapidAPI-Proxy-Secret` against `RAPIDAPI_PROXY_SECRET` (constant-time
   comparison); if the secret is not configured on the server, returns `500`.
3. When `RAPIDAPI_HOST` is configured, validates `X-RapidAPI-Host` (case-insensitive).
4. Derives a stable internal subscriber ID by SHA-256 hashing `X-RapidAPI-Key` (or
   `X-RapidAPI-User` as a fallback). The raw RapidAPI key is never persisted.
5. Maps `X-RapidAPI-Subscription` to `PlanTier` (missing defaults to `FREE`;
   unmapped value returns `403`).
6. Creates or synchronizes the `Customer` (`marketplace=RAPIDAPI`, `plan=<mapped
   tier>`) when Redis is configured and the record is missing or its plan changed. If
   the stored customer is `SUSPENDED` or `UNSUBSCRIBED`, authentication returns `403`
   and does not reactivate it from request headers.
7. Enforces the mapped plan's per-second limit and monthly quota, even when Redis is
   not configured (the customer is kept in the request state for the rate limiter).

### Subscription lifecycle webhook

`POST /v1/marketplace/rapidapi/webhook` allows immediate revocation instead of
waiting for the next request. It is public relative to `X-API-Key` but requires
`X-RapidAPI-Webhook-Secret` matching `RAPIDAPI_WEBHOOK_SECRET` (or
`X-RapidAPI-Proxy-Secret` matching `RAPIDAPI_PROXY_SECRET` as fallback) and
`REDIS_URL` to persist the status change.

- Cancellation/unsubscription events (`subscription.cancelled`, `canceled`,
  `unsubscribed`, `deleted`, `expired`, or statuses such as `CANCELED`/`INACTIVE`)
  set the customer to `UNSUBSCRIBED`. If the subscriber has no record yet, a revoked
  placeholder is stored so a later request cannot activate it.
- Activation events (`subscription.created`, `activated`, `reinstated`, status
  `ACTIVE`) set the customer back to `ACTIVE`.
- The payload is normalized across common field names (`event`/`type`/`action`,
  `user`/`username`, `api_key`/`rapidapi_key`, `subscription_id`/`subscriptionId`,
  `customer_id`/`customerId`) and nested `data`/`payload`/`subscription` objects.
- The customer is matched by the same SHA-256 identity derivation used by request
  authentication, so raw RapidAPI credentials are never stored. Other events are
  acknowledged with `204` and ignored.

Configure the plan mapping with `RAPIDAPI_PLAN_MAPPING`. Note that RapidAPI's
documented subscription values are `BASIC`, `PRO`, `ULTRA`, `MEGA` and `CUSTOM`; if
your RapidAPI plan uses a FREE or custom name, confirm the header value in a real
request and adjust the mapping.

## Azure Marketplace flow

### Landing page (onboarding)

`GET /v1/marketplace/azure/landing?token=<x-ms-marketplace-token>`

1. Azure delivers an opaque purchase token to the Landing Page URL configured in Partner
   Center.
2. The service resolves the token in the SaaS Fulfillment API, obtaining `subscriptionId`,
   `planId`, `offerId` and `quantity`.
3. The `planId` is translated to `PlanTier`.
4. If the subscription already exists in Redis, the existing customer is reused;
   otherwise a `Customer` is created with `customer_id` and `api_key` generated by
   `secrets`.
5. The subscription is activated in Azure and the response returns `api_key`, `plan` and
   `subscription_id`.

The route is intentionally public: the customer does not have an API key yet during
onboarding. It requires `REDIS_URL` and Azure credentials (`AZURE_TENANT_ID`,
`AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`).

### Operations webhook

`POST /v1/marketplace/azure/webhook`

Azure sends only the operation `id` and `subscriptionId`. The service fetches the full
operation details, applies the transition and acknowledges processing.

| Operation | Effect on customer |
| --- | --- |
| `Subscribe` | `ACTIVE` |
| `Reinstate` | `ACTIVE` |
| `Suspend` | `SUSPENDED` |
| `Unsubscribe` | `UNSUBSCRIBED` |
| `ChangePlan` | Updates `plan` from the mapped `planId` |
| `ChangeQuantity` | Acknowledged and ignored (no seat licensing) |

The route is also public because Azure does not send our API key.

### Customer storage

`RedisCustomerRepository` stores the customer as JSON and maintains two auxiliary
indexes: by `api_key` and by `marketplace_subscription_id`. Updates run in a transactional
pipeline to keep the indexes consistent.

The domain model has:

- `Customer`: `customer_id`, `api_key`, `marketplace`, `marketplace_subscription_id`,
  `plan`, `status`;
- `Marketplace`: `AZURE`, `AWS`, `GCP`, `RAPIDAPI`;
- `PlanTier`: `FREE`, `BASIC`, `PROFESSIONAL`, `ENTERPRISE`;
- `CustomerStatus`: `PENDING_ACTIVATION`, `ACTIVE`, `SUSPENDED`, `UNSUBSCRIBED`.

## Related environment variables

```env
# Global limit for static keys (admin/dev)
RATE_LIMIT_MAX_REQUESTS=60
RATE_LIMIT_WINDOW_SECONDS=60

# Redis: shared rate limit + marketplace customer registry
REDIS_URL=redis://localhost:6379/0

# Azure Marketplace
AZURE_TENANT_ID=
AZURE_CLIENT_ID=
AZURE_CLIENT_SECRET=
AZURE_MARKETPLACE_API_BASE_URL=https://marketplaceapi.microsoft.com/api

# RapidAPI
RAPIDAPI_PROXY_SECRET=
RAPIDAPI_HOST=
RAPIDAPI_WEBHOOK_SECRET=
RAPIDAPI_PLAN_MAPPING=FREE=FREE,BASIC=BASIC,PRO=PROFESSIONAL,ULTRA=ULTRA,MEGA=MEGA,CUSTOM=CUSTOM
```

## Implementation notes

- The Azure gateway also exposes the Metered Billing call (`usageEvent`), but emitting
  usage events is not yet connected to a use case or endpoint.
- The Azure integration should be validated against the current Microsoft documentation
  and tested with a real Partner Center test subscription before production.
- To add AWS or GCP, replicate the marketplace port, gateway, use cases and route
  structure, reusing `Customer`, `PlanTier`, `CustomerStatus` and the customer
  repository.
- RapidAPI revocation is immediate when the webhook is configured and `REDIS_URL` is
  available. Without the webhook, status/plan changes are still synchronized lazily on
  the next request through `X-RapidAPI-Subscription`.
