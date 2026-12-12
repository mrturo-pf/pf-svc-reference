# API Reference

Complete endpoint documentation for pf-svc-reference: authentication, endpoints, request/response formats, and examples.

## Error classification baseline

Use the [error baseline and adoption checklist](https://github.com/mrturo-pf/pf-improvements/blob/main/improvements/IMP-006-ecosystem-http-error-baseline/adoption-release-checklist.md) when classifying sanitized contract, dependency, application, and infrastructure evidence.

## Request correlation

Every response includes `X-Request-ID`. Clients may provide a canonical UUIDv4 in
that request header; valid uppercase UUIDs are normalized to lowercase. If omitted,
the service generates an ID. Malformed, non-v4, oversized, duplicate, or comma-separated
values return `400 Bad Request` with a generated error-context ID in the response header.
The raw invalid value is never logged or echoed.

Example:

```http
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

## Base URL

**Local development:**
```
http://localhost:8001
```

**Production:** through the API Gateway (`/reference/*`); see
[`deployment.md`](deployment.md#api-gateway-facade). Direct Cloud Run URLs are not a
consumer endpoint.

## Authentication

This service implements **no application-level authentication**: it does not read
or validate `X-API-Key`, an `Authorization` header, or any user token, and it
declares no OpenAPI security scheme. The retired `X-API-Key` / `PF_SVC_API_KEY`
mechanism no longer exists. Access control is applied outside the application:

- **Production:** traffic reaches this service only through the GCP API Gateway and
  `pf-svc-gateway-proxy`, which calls it with its IAM service identity. The proxy
  requires a valid Identity Platform user JWT, or an approved workload token authorized
  for the exact operation (see below), for every business endpoint. Authentication
  does not change the response: reference data (`REF_` tables) is global and is not
  scoped to a user or workspace. Direct Cloud Run URLs are restricted to the
  gateway/proxy path, controlled rollback, and authorized operator diagnostics.
- **Workload access:** a workload (an approved Google service account, for example the
  scheduler runner) reaches this service only through `pf-svc-gateway-proxy`. The proxy
  verifies the workload's Google-signed ID token and authorizes it per scope; a
  workload has no PF user, workspace, or `ACTIVE` status. User access is unchanged: a
  verified Identity Platform user who is `ACTIVE`, checked by the proxy as before.
- **`pf-svc-income`:** currently calls this service directly with a Cloud Run URL and a
  Google identity token. This is a transitional path, not the final architecture.
- **Health probes:** `GET /health` is liveness only and needs no user JWT. Cloud Run
  startup and liveness probes call it natively.
- **Local development:** the service runs unauthenticated on `localhost`; call it
  directly with no credentials.

### Workload authentication and scopes

The proxy decides workload access; this service never does. The proxy emits these
responses for workload requests (this service never emits them):

| Status | Body |
|---|---|
| `401` | `{"detail": "Invalid workload authentication."}` |
| `403` | `{"detail": "Operation not permitted."}` (identical for every denial reason) |
| `502` | `{"detail": "Workload authentication unavailable."}` |

On the workload path the proxy sets the trusted headers `X-PF-Principal-Type`,
`X-PF-Principal`, and `X-PF-Scope`, and never forwards caller-supplied `X-PF-*`
headers. This service **ignores** these headers and makes no authorization decision on
them.

Workload scopes are defined by the proxy policy. Routes below are as this service
receives them (the gateway prefixes them with `/reference`):

| Scope | Routes | Enabled by |
|---|---|---|
| `reference.sync` | `POST /sync` | the workload-authentication improvement IMP-029 (see [pf-improvements](https://github.com/mrturo-pf/pf-improvements)), only after its separate enabling pull request |
| `reference.export` | `POST /exports/financial-data`, `GET /exports/jobs`, `GET /exports/jobs/{job_id}`, `POST /exports/jobs/stop`, `POST /exports/jobs/{job_id}/stop` | IMP-045, not yet enabled |
| `reference.write` | `POST /exchange-rates/refresh`, `POST /economic-indices/refresh`, `POST /income-tax-brackets/refresh` | IMP-046, not yet enabled |

No other route is available to workloads, and only the scopes the proxy enables are
usable: every grant is empty until the enabling pull request of its improvement, so a
workload request is denied by the proxy until then.

**Residual risk (IAM-only boundary).** This service enforces nothing on callers beyond
Cloud Run IAM. Any principal holding `run.invoker` on this service can call
`POST /sync` and the refresh routes directly, bypassing the proxy policy (including
the workload limits on `/sync`). The condition that keeps this acceptable is that only
the `pf-svc-gateway-proxy` runtime service account and the `pf-svc-income` runtime
service account hold `run.invoker` on this service. IMP-046 owns designing
reference-side caller verification for every global write route.

### Calling the service locally

**Swagger UI:** open `http://localhost:8001/docs` and use **Try it out**; there is no
**Authorize** step.

**curl:**
```bash
curl http://localhost:8001/monetary-units
```

**Python requests:**
```python
import requests

response = requests.get("http://localhost:8001/monetary-units")
```

Through the gateway, callers present an Identity Platform user JWT as defined by the
API Gateway and `pf-svc-gateway-proxy` (not by this service). An optional `X-Request-ID` (canonical UUIDv4) is
accepted everywhere and echoed back.

### Response codes

| Code | Meaning |
|---|---|
| `200` | Success |
| `400` | Invalid `X-Request-ID`; reason code is `request_id_malformed` or `request_id_too_long` |
| `401` / `403` | Not returned by this service; the gateway/proxy rejects missing or invalid credentials before the request reaches it |
| `404` | Resource not found |
| `422` | Validation error (invalid parameters) |
| `500` | Internal server error |

## Endpoints

### Health Check

**GET /health**

Service liveness check. No authentication required.

**Response:**
```json
{"status": "ok"}
```

**Example:**
```bash
curl http://localhost:8001/health
```

---

### Monetary units

**GET /monetary-units**

List all monetary units: fiat currencies (`is_fiat: true`, `unit_kind: "currency"`) and
index units like UF/UTM (`is_fiat: false`, `unit_kind: "index_unit"`) -- both share the
same `REF_RATE_UNIT` table (see `docs/database.md`). Renamed from `/currencies` since the
old name implied it only returned fiat currencies.

**Authentication:** Required

**Response:**
```json
[
  {"code": "USD", "name": "US Dollar", "is_fiat": true, "unit_kind": "currency"},
  {"code": "UF", "name": "Unidad de Fomento", "is_fiat": false, "unit_kind": "index_unit"}
]
```

**Example:**
```bash
curl http://localhost:8001/monetary-units
```

---

### Exchange Rates

#### List exchange rates

**GET /exchange-rates**

List all exchange rates, optionally filtered by currency.

**Authentication:** Required

**Query Parameters:**
- `currency_code` (optional): Filter by currency (e.g., `USD`)

**Response:**
```json
[
  {
    "id": 1,
    "currency_code": "USD",
    "rate_date": "2024-01-15",
    "value_clp": "897.5000"
  },
  {
    "id": 2,
    "currency_code": "USD",
    "rate_date": "2024-01-16",
    "value_clp": "895.2000"
  }
]
```

**Example:**
```bash
# All rates
curl http://localhost:8001/exchange-rates

# USD only
curl http://localhost:8001/exchange-rates?currency_code=USD
```

#### Get exchange rate value

**GET /exchange-rates/value**

Get the CLP value for a currency on a specific date.

**Authentication:** Required

**Query Parameters:**
- `currency_code` (required): Currency code (e.g., `USD`)
- `rate_date` (required): Date in `YYYY-MM-DD` format

**Response:**
```json
{
  "currency_code": "USD",
  "rate_date": "2024-01-15",
  "value_clp": "897.5000"
}
```

**Example:**
```bash
curl "http://localhost:8001/exchange-rates/value?currency_code=USD&rate_date=2024-01-15"
```

#### Batch exchange rate values

**POST /exchange-rates/values**

Resolve up to 500 currency/date pairs in one request. Each result preserves
its input pair and returns `null` when that individual value cannot be
resolved; one missing pair does not fail the rest of the batch.

**Authentication:** Required

**Request Body:**
```json
{
  "pairs": [
    { "currency_code": "USD", "rate_date": "2024-01-15" },
    { "currency_code": "EUR", "rate_date": "2024-01-15" },
    { "currency_code": "UF", "rate_date": "2024-02-15" }
  ]
}
```

**Response:**
```json
{
  "results": [
    { "currency_code": "USD", "rate_date": "2024-01-15", "value_clp": "897.5000" },
    { "currency_code": "EUR", "rate_date": "2024-01-15", "value_clp": null },
    { "currency_code": "UF", "rate_date": "2024-02-15", "value_clp": "36500.2500" }
  ]
}
```

Results preserve the request order. Exchange rates use the same database
and provider fallback chain as `GET /exchange-rates/value`.


#### Refresh exchange rates

**POST /exchange-rates/refresh**

Upsert exchange rates, either from values you supply yourself ("manual"
entries) or by asking pf-svc-reference to fetch the value from its configured
provider chain for you ("provider fetch" entries). Both can be combined
in the same request; if the same `(currency_code, rate_date)` pair
appears in both lists, the manual entry wins.

**Authentication:** Required

**Request Body:**
```json
{
  "exchange_rates": [
    {
      "currency_code": "USD",
      "rate_date": "2024-01-15",
      "value_clp": "897.5000",
      "source": "manual"
    }
  ],
  "fetch_exchange_rates": [
    { "currency_code": "USD", "rate_date": "2024-01-16" }
  ]
}
```

Both arrays default to empty and are optional individually, but at least
one entry (in either array) is required across the whole request.
`exchange_rates[].source` defaults to `"manual"` if omitted.

**Response** (same shape for `/exchange-rates/refresh` and
`/economic-indices/refresh` -- see `RefreshRatesResponse`; whichever
field doesn't apply to the endpoint you called is always `0`):
```json
{
  "upserted_exchange_rates": 2,
  "upserted_economic_indices": 0
}
```

**Errors:**
- `400` if neither `exchange_rates` nor `fetch_exchange_rates` has any entries.
- `502` if a `fetch_exchange_rates` entry can't be resolved by any
  configured provider. **The whole request is rejected and nothing is
  persisted** -- even entries earlier in the same request that resolved
  fine. For a large batch (e.g. a multi-year historical backfill), split
  it into smaller requests (e.g. one per year) so one bad date doesn't
  discard an otherwise-successful batch.
- `503` if `fetch_exchange_rates` has entries but no provider chain is configured.

**Example (manual entry):**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"exchange_rates": [{"currency_code": "USD", "rate_date": "2024-01-15", "value_clp": "897.50"}]}' \
  http://localhost:8001/exchange-rates/refresh
```

**Example (provider fetch -- pf-svc-reference resolves the value itself):**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"fetch_exchange_rates": [{"currency_code": "USD", "rate_date": "2024-01-16"}]}' \
  http://localhost:8001/exchange-rates/refresh
```

#### Export combined exchange-rate + economic-index data to Google Drive

**POST /exports/financial-data**

Build a single CSV covering both exchange rates (REF_RATE_VALUE) and
economic indices (REF_ECON_INDEX) and upload it to a pre-configured
Google Drive folder. This is the only CSV-export trigger endpoint
pf-svc-reference exposes -- the original exchange-rates-only
`POST /exchange-rates/export` was removed once `pf-sheets` fully
migrated to this combined export.

Requires `PF_SVC_REFERENCE_GDRIVE_EXPORT_FOLDER_ID` to be configured, and that
folder shared as Editor with the service's identity (see `.env.example`
for local dev, [`deployment.md`](deployment.md) for production, and
[`google-drive-credentials-setup.md`](google-drive-credentials-setup.md)
for the full setup and its accepted trade-off).

**Authentication:** Required

CSV shape (uniform across both series types):
```
series_type,code,period_date,value
EXCHANGE_RATE,USD,2024-06-14,950.12
ECONOMIC_INDEX,IPC_CL,2024-06-14,125.50
```

`series_type` is `EXCHANGE_RATE` or `ECONOMIC_INDEX`. Exchange-rate rows
are resolved for every non-CLP currency/index (`USD`, `EUR`, `UF`, `UTM`)
across the requested rolling window, using the same fallback chain as
`GET /exchange-rates/value`; dates that cannot be resolved (mostly future
dates for `USD`/`EUR`) are simply omitted from the CSV. Economic-index
rows are expanded from REF_ECON_INDEX's monthly storage to one row per
calendar day in the window -- the same pattern used for `UTM` --
repeating that month's value for every day in it. A month with nothing
stored simply has its days omitted from the CSV, same "omit what can't
be resolved" behavior exchange rates already use.

**Request Body** (all fields optional):
```json
{
  "lookback_days": 90,
  "forward_days": 30,
  "async": false
}
```

Set the async field to true to trigger the export in the background
instead of waiting for it (see below) -- recommended for large windows
(e.g. a multi-year historical backfill), where a synchronous call risks
the request timing out before the CSV finishes uploading. Async jobs
from this endpoint are monitored through the `GET/POST /exports/jobs/...`
endpoints.

**Response (synchronous, default):**
```json
{
  "rows_written": 412,
  "file_id": "1AbCdEfGhIjKlMnOpQrStUvWxYz"
}
```

**Response (async mode -- 202 Accepted):**
```json
{
  "job_id": 42,
  "status": "pending",
  "monitor_url": "/exports/jobs/42"
}
```

**Errors:**
- `503` if Google Drive export is not configured yet -- either
  `PF_SVC_REFERENCE_GDRIVE_EXPORT_FOLDER_ID` is unset/the folder isn't shared as
  Editor with the service's identity, or no Application Default
  Credentials are available (see
  [`google-drive-credentials-setup.md`](google-drive-credentials-setup.md)).
  Both preconditions map to the same 503 so callers see one consistent
  "not configured" failure mode either way. Returned immediately even in
  async mode, before any job row is created -- a job would otherwise be
  guaranteed to fail as soon as it ran in the background.

**Example (synchronous):**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{}' \
  http://localhost:8001/exports/financial-data
```

**Example (async, large historical backfill):**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"lookback_days": 6100, "forward_days": 30, "async": true}' \
  http://localhost:8001/exports/financial-data
```

#### Check an async export job status

**GET /exports/jobs/{job_id}**

Return the current state of a previously-triggered async export job.
Status is one of pending, running, succeeded, failed, cancelled. Job state is
persisted in Postgres (REF_EXPORT_JOB), not in process memory, so it
survives Cloud Run scaling to zero or routing the poll to a different
instance than the one that ran the job.

While a job is running, `processed_items`/`total_items`/`progress_percent`
report how far the export loop has gotten. `total_items` is the number of
(currency, date) pairs the run will visit, resolved once at the start of
execution; `progress_percent` is derived from the two counts on every
response rather than stored directly, so it can never drift out of sync
with them. Both item counts are `null`/`0` before a job starts running and
hold their final value once a job reaches a terminal status.

**Authentication:** Required

**Response:**
```json
{
  "job_id": 42,
  "status": "succeeded",
  "lookback_days": 6100,
  "forward_days": 30,
  "rows_written": 13429,
  "file_id": "1AbCdEfGhIjKlMnOpQrStUvWxYz",
  "error_message": null,
  "cancel_requested_at": null,
  "total_items": 24404,
  "processed_items": 24404,
  "progress_percent": 100.0,
  "created_at": "2026-09-13T18:00:00Z",
  "updated_at": "2026-09-13T18:04:12Z"
}
```

While it is still running, the same shape looks like this instead:
```json
{
  "job_id": 42,
  "status": "running",
  "lookback_days": 6100,
  "forward_days": 30,
  "rows_written": null,
  "file_id": null,
  "error_message": null,
  "cancel_requested_at": null,
  "total_items": 24404,
  "processed_items": 9750,
  "progress_percent": 40.0,
  "created_at": "2026-09-13T18:00:00Z",
  "updated_at": "2026-09-13T18:02:31Z"
}
```

**Errors:**
- `404` if no job exists with that id.

**Example:**
```bash
curl http://localhost:8001/exports/jobs/42
```

---

### Export job management

#### List export jobs

**GET /exports/jobs**

List export jobs, newest first, optionally filtered by status and/or a
`created_at` date range. Backed by the same `REF_EXPORT_JOB` table. Each
entry has the same shape as the single-job GET above, including
`processed_items`/`total_items`/`progress_percent` for whichever jobs are
currently `running`.

**Authentication:** Required

**Query parameters** (all optional):
| Param | Type | Notes |
|---|---|---|
| `status` | string | One of `pending`, `running`, `succeeded`, `failed`, `cancelled`. `400` if anything else. |
| `created_from` | ISO 8601 datetime | Inclusive lower bound on `created_at`. |
| `created_to` | ISO 8601 datetime | Inclusive upper bound on `created_at`. |
| `limit` | int | Default 100, max 500. |
| `offset` | int | Default 0. |

**Example:**
```bash
curl "http://localhost:8001/exports/jobs?status=failed&limit=20"
```

#### Stop a running/pending export job

**POST /exports/jobs/{job_id}/stop**

Request cooperative cancellation of a single job. pf-svc-reference has no message
queue in front of it (Cloud Run + BackgroundTasks only, by deliberate cost
choice -- see [`AGENTS.md`](../AGENTS.md)), so this does not kill the job
synchronously: it sets a DB-side flag (`cancel_requested_at`) that the
running export loop polls periodically and stops on at its next
checkpoint (typically within a few seconds, never mid-CSV-upload -- a
partial file is never uploaded, since the export filename is stable and
would otherwise silently overwrite the last good export). Calling this
twice on the same job is safe (idempotent).

**Authentication:** Required

**Response:**
```json
{
  "job_id": 42,
  "status": "running",
  "cancel_requested_at": "2026-09-14T18:05:00Z"
}
```

**Errors:**
- `404` if no job exists with that id.
- `409` if the job is already in a terminal state (`succeeded`, `failed`,
  or `cancelled`) -- nothing left to stop.

**Example:**
```bash
curl -X POST \
  http://localhost:8001/exports/jobs/42/stop
```

#### Stop every running/pending export job

**POST /exports/jobs/stop**

Same cooperative-cancellation semantics as above, applied in bulk to
every job currently `pending` or `running`. Jobs that finish in the small
window between listing active jobs and flagging them are silently
omitted from the response rather than reported as stopped.

**Authentication:** Required

**Response:**
```json
{
  "jobs": [
    {"job_id": 42, "status": "running", "cancel_requested_at": "2026-09-14T18:05:00Z"},
    {"job_id": 43, "status": "pending", "cancel_requested_at": "2026-09-14T18:05:00Z"}
  ]
}
```

**Example:**
```bash
curl -X POST \
  http://localhost:8001/exports/jobs/stop
```

---

### Economic Indices

#### List economic indices

**GET /economic-indices**

List all economic indices, optionally filtered by code.

**Authentication:** Required

**Query Parameters:**
- `code` (optional): Filter by index code (e.g., `UF`, `UTM`, `IPC`)

**Response:**
```json
[
  {
    "id": 1,
    "code": "UF",
    "year": 2024,
    "month": 1,
    "value": "36500.25"
  },
  {
    "id": 2,
    "code": "UTM",
    "year": 2024,
    "month": 1,
    "value": "65000.00"
  }
]
```

**Example:**
```bash
# All indices
curl http://localhost:8001/economic-indices

# UF only
curl http://localhost:8001/economic-indices?code=UF
```

#### Get economic index value

**GET /economic-indices/value**

Get the value for an economic index in a specific period.

**Authentication:** Required

**Query Parameters:**
- `code` (required): Index code (`UF`, `UTM`, `IPC`)
- `year` (required): Year (e.g., `2024`)
- `month` (required): Month (1-12)

**Response:**
```json
{
  "code": "UF",
  "year": 2024,
  "month": 1,
  "value": "36500.25"
}
```

**Example:**
```bash
curl "http://localhost:8001/economic-indices/value?code=UF&year=2024&month=1"
```

#### Batch economic index values

**POST /economic-indices/values**

Resolve up to 500 economic-index/code-period pairs in one request. Each
result preserves its input pair and returns `null` when that individual
period is not stored; one missing period does not fail the rest of the batch.

**Authentication:** Required

**Request Body:**
```json
{
  "pairs": [
    { "code": "IPC_CL", "period_year": 2024, "period_month": 1 },
    { "code": "IPC_CL", "period_year": 2024, "period_month": 2 }
  ]
}
```

**Response:**
```json
{
  "results": [
    { "code": "IPC_CL", "period_year": 2024, "period_month": 1, "index_value": "125.50" },
    { "code": "IPC_CL", "period_year": 2024, "period_month": 2, "index_value": null }
  ]
}
```

Results preserve the request order. The endpoint reads stored index values;
it does not trigger provider fallback.


#### Refresh economic indices

**POST /economic-indices/refresh**

Upsert economic indices, either from values you supply yourself ("manual"
entries) or by asking pf-svc-reference to fetch the value from its configured
provider chain for you ("provider fetch" entries). Both can be combined
in the same request; if the same `(code, period_year, period_month)`
triple appears in both lists, the manual entry wins. This is the
endpoint to use for a historical backfill of `REF_ECON_INDEX` (e.g.
`IPC_CL` since 2010) -- `POST /sync` does NOT work for this: its
`lookback_days` only applies to exchange rates, economic indices there
are always limited to a fixed rolling 12-month window regardless of what
you pass. `POST /exports/financial-data` doesn't help either -- it's
read-only, it exports what's already in the DB to a CSV, it never writes
to `REF_ECON_INDEX`.

**Authentication:** Required

**Request Body:**
```json
{
  "economic_indices": [
    {
      "code": "IPC_CL",
      "period_year": 2024,
      "period_month": 1,
      "index_value": "125.50",
      "source": "manual"
    }
  ],
  "fetch_economic_indices": [
    { "code": "IPC_CL", "period_year": 2013, "period_month": 1 },
    { "code": "IPC_CL", "period_year": 2013, "period_month": 2 }
  ]
}
```

Both arrays default to empty and are optional individually, but at least
one entry (in either array) is required across the whole request.
`economic_indices[].source` defaults to `"manual"`,
`economic_indices[].base_period` defaults to `"DIC-2018"` if omitted (only
applies to manual entries -- see the note below for `fetch_economic_indices`).
`period_year` must be between 1990 and 2100.

> **`IPC_CL` provider coverage:** as of 2026-09, the configured providers
> (BCCh + SII, chained) only have `IPC_CL` data from **2013-01 onward**.
> `2010-01` through `2012-12` reliably fail with a `502` -- this was
> confirmed by direct probing, not assumed, so don't retry that range
> expecting a transient failure.
>
> **`base_period` for fetched entries:** INE Chile rebases the IPC index
> roughly every five years. `SiiIndicatorsProvider` resolves the correct
> historical `base_period` label per `(period_year, period_month)` instead
> of using a single fixed value -- e.g. `2013-01` is labeled `DIC-2008`,
> `2015-06` is labeled `DIC-2013`, `2026-08` is labeled `DIC-2023`. See
> `_IPC_BASE_PERIODS` in `official_providers.py` for the full chronology
> (sourced from INE's published rebasing history).

**Response:** same shape as [`/exchange-rates/refresh`](#refresh-exchange-rates)
(see above) -- `upserted_exchange_rates` will always be `0` here, since
this endpoint never touches exchange rates:
```json
{
  "upserted_exchange_rates": 0,
  "upserted_economic_indices": 2
}
```

**Errors:**
- `400` if neither `economic_indices` nor `fetch_economic_indices` has any entries.
- `502` if a `fetch_economic_indices` entry can't be resolved by any
  configured provider (e.g. a period the provider never published, such
  as `IPC_CL` before 2013-01 -- see the coverage note above).
  **The whole request is rejected and nothing is persisted** -- even
  entries earlier in the same request that resolved fine. For a large
  batch (e.g. a multi-year historical backfill), split it into smaller
  requests (e.g. one per year, 12 months at a time) so one bad period
  doesn't discard an otherwise-successful batch.
- `503` if `fetch_economic_indices` has entries but no provider chain is configured.

**Example (manual entry):**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"economic_indices": [{"code": "IPC_CL", "period_year": 2024, "period_month": 1, "index_value": "125.50"}]}' \
  http://localhost:8001/economic-indices/refresh
```

**Example (provider fetch -- historical backfill, one year at a time):**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"fetch_economic_indices": [
    {"code": "IPC_CL", "period_year": 2013, "period_month": 1},
    {"code": "IPC_CL", "period_year": 2013, "period_month": 2},
    {"code": "IPC_CL", "period_year": 2013, "period_month": 3}
  ]}' \
  http://localhost:8001/economic-indices/refresh
```

---

### Income Tax Brackets

#### Get matching bracket

**GET /income-tax-brackets**

Get the tax bracket matching a reference date and taxable base.

**Authentication:** Required

**Query Parameters:**
- `reference_date` (required): Date in `YYYY-MM-DD` format
- `taxable_base_utm` (required): Taxable base in UTM

**Response:**
```json
{
  "id": 1,
  "year": 2024,
  "lower_bound_utm": "0.00",
  "upper_bound_utm": "13.50",
  "rate": "0.00",
  "rebate_utm": "0.00"
}
```

**Example:**
```bash
curl "http://localhost:8001/income-tax-brackets?reference_date=2024-01-15&taxable_base_utm=10.5"
```

#### List brackets for a year

**GET /income-tax-brackets/list**

List all tax brackets for a specific year.

**Authentication:** Required

**Query Parameters:**
- `year` (required): Year (e.g., `2024`)

**Response:**
```json
[
  {
    "id": 1,
    "year": 2024,
    "lower_bound_utm": "0.00",
    "upper_bound_utm": "13.50",
    "rate": "0.00",
    "rebate_utm": "0.00"
  },
  {
    "id": 2,
    "year": 2024,
    "lower_bound_utm": "13.50",
    "upper_bound_utm": "30.00",
    "rate": "0.04",
    "rebate_utm": "0.54"
  }
]
```

**Example:**
```bash
curl "http://localhost:8001/income-tax-brackets/list?year=2024"
```

#### Refresh income tax brackets

**POST /income-tax-brackets/refresh**

Fetch and persist official tax brackets for a year.

**Authentication:** Required

**Request Body:**
```json
{
  "year": 2024
}
```

**Response:**
```json
{
  "inserted": 8,
  "updated": 0,
  "total": 8
}
```

**Example:**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"year": 2024}' \
  http://localhost:8001/income-tax-brackets/refresh
```

---

### Sync

**POST /sync**

Rolling sync of missing market data. Fetches exchange rates, economic
indices (`IPC_CL`), and income tax brackets for the requested window. The
monthly window (economic indices and the years considered for brackets) is
derived from `lookback_days` (`max(1, lookback_days // 30)` months ending at
the current month; see `SyncRecentMarketData._build_monthly_dates` in
`src/rates/application/use_cases/sync_recent_market_data.py`). A bracket year
is skipped only when brackets are stored for every expected month (all 12 for
past years, months 1 through the current month for the current year);
otherwise the whole year is refetched and upserted idempotently. A year
with any expected month the provider does not publish (for example the latest
month, before it is released) is therefore refetched on every sync (harmless,
since upserts are idempotent). This
endpoint is meant for routine "catch up on what's missing recently"
syncs (e.g. a daily/weekly cron); for a deep historical backfill of
`REF_ECON_INDEX` use
[`POST /economic-indices/refresh`](#refresh-economic-indices) with
`fetch_economic_indices` instead.

**Authentication:** Required. Callers are an `ACTIVE` user (unchanged) or a workload
holding the `reference.sync` scope, both through `pf-svc-gateway-proxy` (see
[Authentication](#authentication)). A workload sends no body (empty or `{}`) and no
query string, so it always gets the defaults (365-day lookback, 35-day forward
window); any other body or query string is denied by the proxy with `403`. Backfills
beyond that window stay a user operation.

**Request Body (optional):**
```json
{
  "lookback_days": 365,
  "forward_days": 35
}
```

**Defaults:**
- `lookback_days`: 365 (max `MAX_LOOKBACK_DAYS`, 7300)
- `forward_days`: 35 (exchange rates only, e.g. pre-published `UF` values)

**Response:**
```json
{
  "exchange_rates_upserted": 730,
  "economic_indices_upserted": 24,
  "brackets_upserted": 1
}
```

`brackets_upserted` counts every row upserted for a refetched year, including
rows already stored (a year missing one month reports the whole year's rows).

**Example:**
```bash
# Use defaults
curl -X POST http://localhost:8001/sync

# Custom lookback/forward window
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"lookback_days": 180, "forward_days": 60}' \
  http://localhost:8001/sync
```

**Note:** UF includes pre-published future values (Banco Central publishes UF up to 3 months ahead).
The JSON property names must be quoted. For example:

```bash
curl --location 'http://localhost:8001/sync' \
  --header 'Content-Type: application/json' \
  --data '{"lookback_days": 365, "forward_days": 35}'
```

---

## Error Responses

### 401 / 403 (not emitted by this service)

This service does not authenticate callers. A `401` or `403` seen in production comes
from the API Gateway, `pf-svc-gateway-proxy`, or Cloud Run IAM, not from this
application.

### 404 Not Found

**Cause:** Resource does not exist

**Response:**
```json
{
  "detail": "Exchange rate not found for USD on 2024-01-15"
}
```

### 422 Validation Error

**Cause:** Invalid JSON or request parameters.

**Response:**
```json
{
  "detail": "Request validation failed.",
  "errors": [
    {
      "loc": ["body"],
      "msg": "JSON decode error",
      "type": "json_invalid"
    }
  ]
}
```

### 500 Unexpected server error

**Cause:** An unhandled service or infrastructure failure.

The response includes the exception type and message to make diagnosis
possible, while the complete traceback is recorded in structured service logs:

```json
{
  "detail": "Unexpected server error. RuntimeError: database connection failed",
  "path": "/sync"
}
```

If the response detail contains credentials or other sensitive data, redact it
before sharing it. Credentials are never included by this handler.

## Interactive Documentation

For interactive API exploration:

- **Swagger UI:** `http://localhost:8001/docs`
- **ReDoc:** `http://localhost:8001/redoc`

Both provide:
- Try-it-out functionality
- Request/response schemas
- Example values

## Client Libraries

### Python Example

```python
import requests
from decimal import Decimal
from datetime import date

class PfSvcReferenceClient:
    def __init__(self, base_url: str, headers: dict[str, str] | None = None):
        self.base_url = base_url
        # Local: no headers needed. Via the gateway: the gateway-defined JWT header.
        self.headers = headers or {}
    
    def get_exchange_rate(self, currency: str, rate_date: date) -> Decimal:
        response = requests.get(
            f"{self.base_url}/exchange-rates/value",
            headers=self.headers,
            params={"currency_code": currency, "rate_date": rate_date.isoformat()}
        )
        response.raise_for_status()
        return Decimal(response.json()["value_clp"])
    
    def get_uf_value(self, year: int, month: int) -> Decimal:
        response = requests.get(
            f"{self.base_url}/economic-indices/value",
            headers=self.headers,
            params={"code": "UF", "year": year, "month": month}
        )
        response.raise_for_status()
        return Decimal(response.json()["value"])

# Usage
client = PfSvcReferenceClient("http://localhost:8001")
usd_rate = client.get_exchange_rate("USD", date(2024, 1, 15))
uf_value = client.get_uf_value(2024, 1)
```

## Rate Limits

Currently, pf-svc-reference does not enforce rate limits. In production, consider adding:
- Per-client rate limiting (e.g., 100 requests/minute)
- Caching layer (Redis) for frequently accessed data
- CDN for static reference data (currencies list)

## See also

- [Getting Started](getting-started.md) - Installation and setup
- [Development Guide](development.md) - Local development workflow
- [Database Guide](database.md) - Data sources and table ownership
- [Deployment Guide](deployment.md) - Production deployment
