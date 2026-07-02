# SiloLedger REST API Reference

**base URL:** `https://api.siloledgr.io/v2`

**last updated:** 2026-06-28 (actually probably earlier, Renata keeps forgetting to update this date)

> NOTE: v1 endpoints are still alive but deprecated. stop using /v1/silo/query — it lies about partial fills. see #CR-2291

auth header on everything: `Authorization: Bearer <token>`

---

## Authentication

tokens come from the `/auth/token` endpoint (not documented here yet, check the internal wiki or ask Pete). for testing use the sandbox key below.

```
sandbox_token: slgr_dev_9fKx2mTqB8vNpR4wL0cJ7yA3hE6dI1uO5sP
```

prod keys are in 1password under "siloledgr-prod-api" — DO NOT hardcode them like I did in the worker scripts (yes I know, yes it's fixed, mostly)

webhook signing secret (staging): `wh_sec_mK3bX9pL7qR2tN8vY4cA6dJ0wF5hG1eI`

---

## Silo Occupancy

### GET /silos/{silo_id}/occupancy

returns current occupancy state for a given silo hole. "hole" and "silo" are used interchangeably in this API which is a mistake I made in v1 and now we're stuck with forever. lo siento.

**path params:**
- `silo_id` — string, internal silo identifier (format: `{facility_code}-{bin_number}`, e.g. `KNX-04B`)

**query params:**
- `as_of` — ISO8601 datetime, defaults to now. use this for historical snapshots. caveat: data before 2024-11-01 is probably wrong because of the import from the old Access database (don't ask)
- `units` — `bushels` | `metric_tons` | `cwt`. default `bushels`. cwt support was added for Tereza's client and honestly it was a pain in the ass
- `include_pending` — boolean, default `false`. if true, includes scale tickets that are received but not yet confirmed. these are "soft" entries and can disappear

**response:**

```json
{
  "silo_id": "KNX-04B",
  "facility": "Knox County Terminal",
  "grain_type": "CORN_YC",
  "gross_capacity_bu": 125000,
  "current_fill_bu": 98340.5,
  "fill_pct": 78.67,
  "moisture_avg": 13.8,
  "test_weight_avg": 56.1,
  "pending_inbound_bu": 1200.0,
  "as_of": "2026-06-28T03:22:11Z",
  "lot_count": 4,
  "status": "ACTIVE"
}
```

**error codes:**
- `404` — silo not found. also returned if you don't have read access to that facility, which was a bad security decision but here we are (see TODO below)
- `409` — silo is locked for physical inventory. try again later or call the elevator

<!-- TODO: split 404 into actual 404 and 403 — Dmitri said he'd handle it in Q2, it's now Q3, I'm doing it myself -->

---

### GET /silos/{silo_id}/occupancy/history

paginated history of occupancy snapshots. snapshots are taken every 4 hours or on any scale ticket event, whichever comes first.

**query params:**
- `from` — required, ISO8601
- `to` — ISO8601, defaults to now
- `page` — int, default 1
- `page_size` — int, default 50, max 500

response is a standard paginated envelope:

```json
{
  "data": [ ...occupancy objects... ],
  "page": 1,
  "page_size": 50,
  "total": 312,
  "next_cursor": "eyJsYXN0X2lkIjoiMTIz..."
}
```

cursor-based pagination will replace page-based eventually. blocked since March 14. #JIRA-8827

---

### GET /silos

list all silos you have access to.

**query params:**
- `facility_code` — filter by facility
- `grain_type` — filter by commodity. see appendix for grain type codes. yes there's a difference between `WHEAT_HRW` and `WHEAT_SRW` and no I won't explain it here
- `status` — `ACTIVE` | `INACTIVE` | `SEALED` | `FUMIGATING`
- `min_fill_pct` — float, 0-100
- `max_fill_pct` — float, 0-100

response: array of occupancy objects (same shape as single GET, minus some detail fields)

---

## Lot Ownership

this is the part people actually care about. quien tiene el grano.

### GET /lots/{lot_id}

**path params:**
- `lot_id` — UUID or legacy alphanumeric ID (format: `LT-{YYYYMMDD}-{seq}`, e.g. `LT-20260315-0042`)

**response:**

```json
{
  "lot_id": "LT-20260315-0042",
  "owner": {
    "entity_id": "ent_8f3k2m",
    "name": "Harrington Grain Partners LLC",
    "type": "COMMERCIAL"
  },
  "grain_type": "SOYBEANS",
  "grade": "US #2",
  "net_bu": 14820.75,
  "moisture": 11.9,
  "splits": [],
  "silo_allocations": [
    {
      "silo_id": "KNX-04B",
      "allocated_bu": 9200.0,
      "position": "TOP_THIRD"
    },
    {
      "silo_id": "KNX-07A",
      "allocated_bu": 5620.75,
      "position": "BOTTOM_HALF"
    }
  ],
  "received_at": "2026-03-15T14:33:00Z",
  "ticket_refs": ["TK-20260315-0887", "TK-20260315-0888"],
  "status": "STORED",
  "futures_hedged": false
}
```

`position` is a best-effort field, don't use it for anything contractual. it's basically vibes based on the order tickets came in. nadie sabe realmente dónde está el grano

### GET /lots

query lots by owner, facility, grain type, date range, etc.

**query params:**
- `owner_entity_id` — filter by owner
- `silo_id` — lots with any allocation in this silo
- `grain_type`
- `status` — `STORED` | `PENDING` | `WITHDRAWN` | `TRANSFERRED` | `SPLIT`
- `received_from` / `received_to` — date range
- `futures_hedged` — boolean
- `page` / `page_size`

> heads up: querying without `owner_entity_id` will be rate-limited to 10 req/min per API key starting next release. not rate-limited yet but Renata is implementing it. plan accordingly.

### POST /lots/{lot_id}/transfer

transfer ownership of a lot (or portion) to another entity.

```json
{
  "to_entity_id": "ent_9q7p1n",
  "bu_quantity": 5000.0,
  "effective_date": "2026-07-01",
  "memo": "partial sale per contract #4481-B"
}
```

if `bu_quantity` is less than the full lot, a split is created automatically. splits inherit the parent `lot_id` with a `-S{n}` suffix. this whole split system is held together with tape and I'm sorry.

**response:** `201` with the new lot object(s). if partial transfer, returns array with [remaining_lot, transferred_lot].

---

## Scale Tickets

### GET /tickets/{ticket_id}

**response:**

```json
{
  "ticket_id": "TK-20260628-1103",
  "facility_code": "KNX",
  "direction": "INBOUND",
  "vehicle_id": "IL-847-TRK",
  "driver": "Marcus Vollstedt",
  "gross_weight_lbs": 122400,
  "tare_weight_lbs": 34600,
  "net_weight_lbs": 87800,
  "net_bu": 1567.86,
  "grain_type": "CORN_YC",
  "moisture": 14.2,
  "test_weight": 55.8,
  "damage_pct": 0.3,
  "dockage": 0.0,
  "assigned_lot_id": "LT-20260628-0019",
  "assigned_silo_id": "KNX-02A",
  "scale_operator": "jvillareal",
  "timestamp": "2026-06-28T07:41:22Z",
  "status": "CONFIRMED",
  "grade_factors": {
    "heat_damaged_kernels": 0.0,
    "broken_corn_fines": 1.2,
    "total_damaged_kernels": 2.8
  }
}
```

conversion factor used: **56 lbs/bu for corn, 60 lbs/bu for beans, 60 lbs/bu wheat**. don't @ me if these are wrong for your state, you can override per-facility in the admin console

### GET /tickets

filter tickets. all the usual query params. adding `unassigned=true` gets you tickets not yet attached to a lot — useful for finding the ones that fell through the cracks. there are always some that fall through the cracks.

**query params:**
- `facility_code`
- `direction` — `INBOUND` | `OUTBOUND`
- `grain_type`
- `from` / `to` — datetime range on `timestamp`
- `status` — `PENDING` | `CONFIRMED` | `VOIDED`
- `operator` — scale operator username
- `vehicle_id`
- `unassigned` — boolean
- `lot_id`

### POST /tickets

create a scale ticket manually (for corrections, legacy imports, or the one scale house that still faxes us things — looking at you Pottawattamie County)

```json
{
  "facility_code": "KNX",
  "direction": "INBOUND",
  "gross_weight_lbs": 118200,
  "tare_weight_lbs": 33400,
  "grain_type": "SOYBEANS",
  "moisture": 12.1,
  "test_weight": 59.3,
  "timestamp": "2026-06-27T16:00:00Z",
  "scale_operator": "system_import",
  "note": "manual entry from paper ticket #4471"
}
```

`ticket_id` is auto-generated. `status` will be `PENDING` until confirmed via PATCH.

### PATCH /tickets/{ticket_id}

update a ticket. mostly used for confirming pending tickets or voiding bad ones. you can edit `assigned_lot_id` and `assigned_silo_id` here too — the occupancy figures recalculate async, usually within ~3 seconds but no guarantees if the queue is backed up (it backs up on Monday mornings, idk why, #441)

only include fields you want to change. immutable after `CONFIRMED` status — you have to void and re-enter. I know. I know.

---

## Futures Sync / Webhooks

### POST /webhooks/register

register a webhook endpoint to receive events. głównie potrzebne do synchronizacji z systemami hedgingowymi.

```json
{
  "url": "https://yourapp.example.com/siloledger/events",
  "events": ["lot.created", "lot.transferred", "lot.status_changed", "ticket.confirmed", "occupancy.threshold_crossed"],
  "facility_codes": ["KNX", "WAB"],
  "secret": "your_secret_for_signature_verification",
  "description": "hedging system sync"
}
```

**event types:**

| event | fires when |
|---|---|
| `lot.created` | new lot is created (from ticket assignment or manual) |
| `lot.transferred` | ownership transfer confirmed |
| `lot.status_changed` | lot status changes (e.g. STORED → WITHDRAWN) |
| `ticket.confirmed` | scale ticket moves from PENDING to CONFIRMED |
| `ticket.voided` | ticket is voided |
| `occupancy.threshold_crossed` | silo fill % crosses a configured threshold (see below) |
| `futures.price_applied` | futures settle price applied to a lot (if futures module enabled) |

<!-- TODO: add lot.split event — right now you have to infer it from lot.created with a parent_lot_id field. ask Dmitri. again. -->

webhook payloads are signed with HMAC-SHA256. header: `X-SiloLedgr-Signature: sha256=<hex_digest>`. verify it or I will judge you.

**response:**

```json
{
  "webhook_id": "wh_7k2mP9qR",
  "status": "active",
  "created_at": "2026-06-28T03:44:00Z"
}
```

### GET /webhooks

list registered webhooks for your account.

### DELETE /webhooks/{webhook_id}

deregister. note: in-flight deliveries may still arrive for ~30 seconds after deletion. design for idempotency. please.

### POST /webhooks/{webhook_id}/test

fires a test event to your endpoint. useful for verifying your signature check works before going live.

---

## Futures Sync (CME)

> this whole section requires the Futures Module addon. if you get 402 on these endpoints, talk to your account rep.

we pull settlement prices from CME nightly at ~18:30 CT. you can also push your own hedge positions for lot-level P&L tracking.

### GET /futures/positions

get current hedge positions on record, linked to lots where applicable.

### POST /futures/positions

```json
{
  "contract": "ZCN26",
  "direction": "SHORT",
  "contracts": 10,
  "price": 452.25,
  "linked_lot_id": "LT-20260315-0042",
  "note": "hedge for Harrington corn"
}
```

1 futures contract = 5000 bushels. we don't validate this against your lot size. that's intentional. don't ask me why, it was a client requirement from someone who left the company (#JIRA-8827, same ticket, different complaint)

### POST /webhooks/register (futures events)

same endpoint as above, just include futures event types like `futures.price_applied` and `futures.settlement_received` in the `events` array.

---

## Occupancy Threshold Alerts

configure alert thresholds that fire `occupancy.threshold_crossed` webhooks.

### POST /silos/{silo_id}/thresholds

```json
{
  "metric": "fill_pct",
  "operator": "gte",
  "value": 90.0,
  "cooldown_minutes": 60,
  "note": "alert before we overfill KNX-04B again"
}
```

`metric` options: `fill_pct`, `fill_bu`, `moisture_avg`. `operator`: `gte`, `lte`, `gt`, `lt`.

cooldown prevents alert storms. minimum 15 minutes. the 847-second minimum I had in the old codebase was a bug, not a feature. it was calibrated against nothing.

---

## Rate Limits

| tier | req/min | req/day |
|---|---|---|
| sandbox | 60 | 1,000 |
| standard | 300 | 50,000 |
| enterprise | 2,000 | unlimited* |

*"unlimited" means we won't stop you but we will call you if you do something insane

headers on every response: `X-RateLimit-Remaining`, `X-RateLimit-Reset`

`429` response includes `Retry-After` header in seconds.

---

## Grain Type Codes

partial list. full list in the admin console under Reference Data. I keep meaning to put it here.

| code | description |
|---|---|
| `CORN_YC` | Yellow Corn |
| `SOYBEANS` | Soybeans (no, not SOYBEAN_YS, just SOYBEANS, legacy reasons) |
| `WHEAT_HRW` | Hard Red Winter Wheat |
| `WHEAT_SRW` | Soft Red Winter Wheat |
| `WHEAT_HRS` | Hard Red Spring Wheat |
| `WHEAT_W` | White Wheat |
| `SORGHUM` | Grain Sorghum / Milo |
| `OATS` | Oats |
| `SUNFLOWER` | Sunflower seeds (oil type) |
| `CANOLA` | Canola / Rapeseed |

custom commodity codes available on enterprise tier. Tereza's team uses `CWT_CUSTOM_01` for something I've never fully understood.

---

## Errors

all errors follow this shape:

```json
{
  "error": {
    "code": "LOT_NOT_FOUND",
    "message": "Lot LT-20260101-9999 does not exist or is not accessible",
    "request_id": "req_4mKp9xT2"
  }
}
```

`request_id` — include this when you open a support ticket. seriously. it's the only way I can find anything in the logs.

common error codes not already mentioned:
- `FACILITY_LOCKED` — physical inventory in progress
- `INSUFFICIENT_QUANTITY` — tried to transfer more bushels than exist in the lot
- `GRAIN_TYPE_MISMATCH` — you're trying to add beans tickets to a corn lot, stop it
- `WEBHOOK_UNREACHABLE` — your endpoint returned non-2xx during registration test
- `FUTURES_MODULE_REQUIRED` — see above

---

## Changelog

### v2.3.1 (2026-06-10)
- fixed moisture_avg calculation (was averaging averages, which is wrong, has been wrong since launch, I'm fine)
- added `FUMIGATING` silo status
- webhook retry logic: now 5 attempts with exponential backoff, was 3 linear

### v2.3.0 (2026-05-02)
- futures module endpoints
- threshold alert system
- `futures_hedged` field on lots

### v2.2.x (2025-...)
- too many things, most of them Renata's work, she should write this section

### v2.0.0 (2025-08-15)
- complete rewrite. don't look at v1. please.

---

*questions: pete@siloledgr.io or #api-support in slack. I'm usually awake.*