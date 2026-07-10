# Hubble Cloud API Reference

Complete reference for the Hubble Platform API (`https://api.hubble.com`), generated from the platform's OpenAPI spec. See [../resources/hubble-openapi.yaml](../resources/hubble-openapi.yaml) for the machine-readable version.

## Table of Contents

- [Base URL & Authentication](#base-url--authentication)
- [Authorization Scopes](#authorization-scopes)
- [API Key Management](#api-key-management)
- [Device Management](#device-management)
- [Packet Retrieval](#packet-retrieval)
- [Webhooks](#webhooks)
- [Platform Metrics](#platform-metrics)
- [Organization Management](#organization-management)
- [User Management](#user-management)
- [Invitation Management](#invitation-management)
- [Billing](#billing)
- [Errors](#errors)

## Base URL & Authentication

**Base URL**: `https://api.hubble.com`

All endpoints require Bearer token authentication:

```http
Authorization: Bearer <api-key>
```

Generate API keys from the Hubble Dashboard (Developer Tools → API Tokens) or via the key provisioning endpoint below. You'll also need your `org_id`, shown in the same Dashboard sections.

## Authorization Scopes

Every endpoint's required scope is listed with it below. The complete scope enum:

| Scope | Grants |
|---|---|
| `read-api-keys` / `write-api-keys` | List/validate keys; provision, update, delete keys |
| `read-devices` / `write-devices` | List/get devices; register, update, delete devices |
| `read-packets` | Retrieve packet data |
| `read-webhooks` / `write-webhooks` | List webhooks; create, update, delete webhooks |
| `read-users` / `write-users` | List users; add, update, remove users |
| `read-invitations` / `write-invitations` | List invites; create and revoke invites |
| `read-organization-metadata` / `write-organization-metadata` | Read/update org metadata |
| `read-platform-metrics` | API, packet, webhook, and device metrics |
| `read-billing-invoices` | Invoices, invoice PDFs, subscription, payment methods |
| `read-billing-usage` | Usage records and billing-period active devices |

**Important**: If you create a key with no scopes specified, it gets ALL scopes (admin-level access). Always pass an explicit scope list for least privilege.

## API Key Management

### Validate an API Key

**Endpoint**: `GET /api/org/{org_id}/check`

Confirms the calling key is valid for the organization. Response is minimal:

```json
{ "org_id": "7db20441-a04c-49ba-8089-1197b3a66a4b" }
```

A `401` means the key is missing, invalid, or expired.

---

### Provision an API Key

**Endpoint**: `POST /api/org/{org_id}/key` (scope: `write-api-keys`)

**Request body** (all fields optional; body itself optional):

```json
{
  "name": "Production API Key",
  "scopes": ["read-devices", "write-devices", "read-packets"],
  "expires_at_seconds": 1767225600
}
```

- `scopes`: omit and the key is created with **all scopes** (admin-level). Pass a list for least privilege.
- `expires_at_seconds`: UTC seconds. Set `0` for a key that never expires.

**Response** (200):

```json
{
  "key_id": "key_1234567890abcdef",
  "key_name": "Production API Key",
  "created_at": 1704067200,
  "expires_at_seconds": 1767225600,
  "scopes": ["read-devices", "write-devices", "read-packets"],
  "key": "eyJhbGc..."
}
```

The `key` field is returned only at creation. Store it securely; it can't be retrieved later.

---

### List API Keys

**Endpoint**: `GET /api/org/{org_id}/key` (scope: `read-api-keys`)

Returns `{ "keys": [ ... ] }` of key metadata (`key_id`, `key_name`, `created_at`, `expires_at_seconds`, `scopes`). Key material is never returned.

---

### Update an API Key

**Endpoint**: `PATCH /api/org/{org_id}/key/{key_id}` (scope: `write-api-keys`)

Update fields use a `set_` prefix. Scopes and expiration CAN be changed in place:

```json
{
  "set_name": "Renamed Key",
  "set_scopes": ["read-devices", "read-packets"],
  "set_expires_at_seconds": 0
}
```

`set_expires_at_seconds: 0` removes expiration.

---

### Delete an API Key

**Endpoint**: `DELETE /api/org/{org_id}/key/{key_id}` (scope: `write-api-keys`)

Permanent and immediate; systems using the key start getting `401`s. Response: `{ "key_id": "..." }`.

---

### List Key Scopes

**Endpoint**: `GET /api/org/{org_id}/key_scopes` (scope: `read-api-keys`)

Returns every available scope with a display name:

```json
{ "scopes": [ { "scope_id": "read-devices", "display_name": "Read Devices" } ] }
```

## Device Management

### Register New Devices

**Endpoint**: `POST /api/v2/org/{org_id}/devices` (scope: `write-devices`)

Registers 1–1,000 devices in one call. The API generates device IDs and encryption keys.

**Query parameters**:
- `key_format`: `base64` (default) or `hex` for the returned `key` encoding

**Request body** (`encryption` is the only required field):

```json
{
  "n_devices": 2,
  "encryption": "AES-256-CTR",
  "names": ["sensor-001", "sensor-002"],
  "tags": [{ "location": "warehouse-a" }, { "location": "warehouse-b" }],
  "eid_rotation": { "counter_source": "DEVICE_UPTIME" },
  "install_locations": [{ "lat": 47.61, "long": -122.32, "location_name": "Seattle HQ" }]
}
```

- `n_devices`: 1–1000, default 1.
- `encryption`: `AES-256-CTR` (32-byte key), `AES-128-CTR` (16-byte key), `AES-128-EAX` (16-byte key, IN100 protocol), or `NONE`. Match your firmware's encryption library.
- `names`, `tags`, `install_locations`: optional arrays; if provided, length must equal `n_devices`.
- `eid_rotation.counter_source`: `UNIX_TIME` (default; device needs accurate epoch time, e.g. an RTC) or `DEVICE_UPTIME` (timeless encryption, no clock needed). This mirrors the Device SDK's encryption mode and must match what the firmware uses.
- `eid_rotation.period_exponent`: AES-128-EAX only. Base-2 exponent of the EID rotation period in seconds, 10–15 inclusive, default 15 (32,768 s ≈ 9 h).

**Response** (200):

```json
{
  "devices": [
    {
      "device_id": "6ea53e36-b7fb-429f-8c2e-d536cab71089",
      "name": "sensor-001",
      "created_ts": 1734567890,
      "tags": { "_env": "production" },
      "protocol": { "terrestrial": { "version": 0 } },
      "eid_rotation": { "counter_source": "DEVICE_UPTIME" },
      "key": "YWJjZGVmZw=="
    }
  ]
}
```

Store each `key` immediately: Hubble doesn't keep a recoverable copy. Every device always carries an `_env` platform tag (`production` or `sandbox`).

---

### List Devices

**Endpoint**: `GET /api/org/{org_id}/devices` (scope: `read-devices`)

For inventory management, not packet data (use Retrieve Organization Packets for that).

**Query parameters**:
- `limit`: page size, 10–1000, default 250
- `filter_tags`: platform tag match, e.g. `filter_tags=_env:production` (repeatable)
- `filter_created_ts`: `between:{after}:{before}` in Unix seconds; `after` inclusive, `before` exclusive
- `filter_most_recent_packet_ts`: same `between` operator; recent-packet values update periodically, not in real time
- `sort_field`: `created_ts` or `most_recent_packet_ts`
- `sort_ascending`: boolean, default `true`
- `Continuation-Token` **header** for paging

**Useful filter recipes**:
- Never-active devices: `filter_most_recent_packet_ts=between:0:1`
- Active in last 24 h: `filter_most_recent_packet_ts=between:{now-86400}:{now}`
- Registered in last 24 h: `filter_created_ts=between:{now-86400}:{now}`

**Response** (200): `{ "devices": [ ... ] }` of device objects:

```json
{
  "name": "sensor-001",
  "id": "6ea53e36-b7fb-429f-8c2e-d536cab71089",
  "created_ts": 1734567890,
  "tags": { "_env": "production", "location": "warehouse-a" },
  "encryption": "AES-256-CTR",
  "eid_rotation": { "counter_source": "UNIX_TIME" },
  "install_location": { "lat": 47.61, "long": -122.32 },
  "most_recent_packet": {
    "terrestrial": { "timestamp": 1704153598.456, "location": { "latitude": 37.775, "longitude": -122.4195 } },
    "satellite": null
  }
}
```

`most_recent_packet` is a periodically refreshed sample, empty for devices that have never transmitted. When sorting by `most_recent_packet_ts`, pagination can return duplicates (ascending) or skip devices (descending) if new packets arrive mid-pagination.

---

### Get Device

**Endpoint**: `GET /api/org/{org_id}/devices/{device_id}` (scope: `read-devices`)

Returns a single device object (same shape as List Devices). Device keys are never returned after registration.

---

### Update Device

**Endpoint**: `PATCH /api/org/{org_id}/devices/{device_id}` (scope: `write-devices`)

Update fields use the `set_` prefix:

```json
{
  "set_name": "sensor-001-renamed",
  "set_tags": { "location": "warehouse-b" },
  "set_install_location": { "lat": 47.62, "long": -122.33, "location_name": "New site" }
}
```

- `set_tags` **replaces** the device's custom tags with the provided map (up to 10 tags; keys ≤ 32 chars, values ≤ 128 chars).
- To clear an install location, send `lat`/`long` of `0,0`.

Response: the updated device object.

---

### Batch Update Devices

**Endpoint**: `PATCH /api/org/{org_id}/devices` (scope: `write-devices`)

Up to 1,000 updates per request:

```json
{
  "updates": [
    { "device_id": "6ea53e36-...", "set_name": "Device 1" },
    { "device_id": "7fb64f47-...", "set_tags": { "location": "warehouse-b" } }
  ]
}
```

Each update is idempotent. On a `5xx`, some updates may have applied and others not; retry the whole request to converge. Response: `{ "devices": [ ... ] }` with the updated device objects.

---

### Batch Delete Devices

**Endpoint**: `DELETE /api/org/{org_id}/devices` (scope: `write-devices`)

```json
{ "device_ids": ["6ea53e36-...", "7fb64f47-..."] }
```

Up to 1,000 IDs. Idempotent per delete; retry the whole batch after a `5xx`. Response: `200` with an empty object. Deletion is permanent.

---

### Delete Device

**Endpoint**: `DELETE /api/org/{org_id}/devices/{device_id}` (scope: `write-devices`)

Deletes one device. Response: `200` with an empty object.

## Packet Retrieval

### Retrieve Organization Packets

**Endpoint**: `GET /api/org/{org_id}/packets` (scope: `read-packets`)

This endpoint acts as a **data stream**. Packets return in ascending order by when Hubble detected them. Granular packet data is available up to **30 days** back.

**Query parameters** (initial request only):
- `start`: UTC timestamp in **seconds** (integer). Defaults to 7 days ago.
- `end`: UTC seconds. Omit to leave the stream open and keep polling for new packets.
- `device_id`: filter to one device. For troubleshooting only, not high-volume retrieval; single-device streams close when they reach current time.
- `filter_tags`: **platform tags only** (`_env:production`, `_env:sandbox`). Custom tags aren't queryable here. Repeat the param for multiple tags: AND across different keys, OR across the same key.

**Pagination / streaming**:
1. Make the initial request with query params.
2. Read the `Continuation-Token` **response header**. Max page size is 1,000 packets.
3. Pass it back as a **request header** on the next call. Once a token is supplied, all other query params are ignored (the token carries the query state).
4. An empty-string token means no new packets right now. If the stream is open (`end` omitted), keep the last non-empty token and poll again later.
5. Honor the `Retry-After` response header (0–300 s): on a `200` it's the suggested wait before the next poll; on a `429` it's the backoff to avoid repeat rate-limiting.

**Packet object**:

```json
{
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "altitude": 12.5,
    "horizontal_accuracy": 8.2,
    "vertical_accuracy": 15.0,
    "timestamp": 1704153600.123
  },
  "device": {
    "id": "6ea53e36-b7fb-429f-8c2e-d536cab71089",
    "name": "sensor-001",
    "tags": { "_env": "production" },
    "payload": "SGVsbG8gV29ybGQ=",
    "rssi": -65.5,
    "timestamp": 1704153600.123,
    "counter": 12345,
    "sequence_number": 678
  },
  "network_type": "TERRESTRIAL",
  "gateway": { "gateway_id": "0d9c2f1e-...", "service_id": "fca6" }
}
```

Field semantics:
- `network_type`: `TERRESTRIAL` or `SATELLITE`.
- **TERRESTRIAL**: `location.*` is the scanning gateway's most recent GPS lock (`location.timestamp` is the lock time). `device.timestamp` is when the gateway detected the packet; `device.rssi` is the gateway-measured signal strength.
- **SATELLITE**: `location.timestamp` and `device.timestamp` are identical (satellite detection time).
- `device.payload`: the decrypted payload, Base64-encoded.
- `gateway`: present only on **self-provided** packets (your own gateways, `provider_id == org_id`) that carried gateway context at ingest. `gateway_id` is the UUID issued at gateway registration; `service_id` is the scanned BLE service UUID (`fca6` for Hubble).
- Timestamps are Unix epoch **seconds** (floating point). Multiply by 1000 for JS `Date`.

## Webhooks

### Webhook Delivery Format

Hubble POSTs packet batches to your endpoint. The body is the same `{ "packets": [ ... ] }` shape as the packets endpoint above (1 to `max_batch_size` packets per request). Every delivery carries the header:

```
HTTP-X-HUBBLE-TOKEN: <your webhook secret>
```

Validate it before processing. Return `200` on success; non-2xx responses are retried. (The spec documents this contract as the example endpoint `POST /api/webhook/testBatch`.)

---

### Create a Webhook Endpoint

**Endpoint**: `POST /api/org/{org_id}/webhooks` (scope: `write-webhooks`)

```json
{
  "url": "https://your-domain.com/webhook/hubble",
  "name": "Production Webhook",
  "max_batch_size": 100
}
```

- `max_batch_size`: 10–1000, default 100.
- You do NOT supply the secret. **Hubble generates it** and returns it once in the creation response:

```json
{
  "webhook_id": "wh_...",
  "org_id": "7db20441-...",
  "name": "Production Webhook",
  "url": "https://your-domain.com/webhook/hubble",
  "max_batch_size": 100,
  "secret": "generated-secret-value"
}
```

Store the secret immediately; list responses don't include it.

---

### List Registered Webhooks

**Endpoint**: `GET /api/org/{org_id}/webhooks` (scope: `read-webhooks`)

Returns `{ "webhooks": [ ... ] }` with `webhook_id`, `org_id`, `name`, `url`, `max_batch_size`. No secret, no delivery stats (use Webhook Metrics for delivery health).

---

### Update a Webhook Endpoint

**Endpoint**: `PATCH /api/org/{org_id}/webhooks/{webhook_id}` (scope: `write-webhooks`)

```json
{ "set_name": "Renamed", "set_url": "https://new.example.com/hook", "set_max_batch_size": 500 }
```

---

### Delete a Webhook Endpoint

**Endpoint**: `DELETE /api/org/{org_id}/webhooks/{webhook_id}` (scope: `write-webhooks`)

Stops all traffic to the endpoint. Response: `200` with an empty object.

## Platform Metrics

All four metrics endpoints share the same time parameters, scope `read-platform-metrics`:

- `days`: 1–365, default 1. Max is further restricted so total buckets ≤ 365.
- `time_interval`: `hour`, `day`, or `month`. Defaults by `days`: 1 day → `hour`, 2–31 → `day`, 32–365 → `month`.

The most recent bucket is **partial** (it doesn't span a full interval yet); older buckets are complete. `success_rate` is 0–1 and defaults to 1.0 when there are no requests.

### Get Organization API Metrics

**Endpoint**: `GET /api/org/{org_id}/api_metrics`

```json
{
  "total_requests": 15234,
  "success_rate": 0.991,
  "buckets": [ { "timestamp": "2025-04-25T14:00:00Z", "total_requests": 523, "success_rate": 0.99 } ]
}
```

### Get Organization Packet Metrics

**Endpoint**: `GET /api/org/{org_id}/packet_metrics` (scope: `read-platform-metrics`, also accepts `filter_tags`)

```json
{ "total_packets": 256789, "buckets": [ { "timestamp": "2025-04-25T14:00:00Z", "total_packets": 1523 } ] }
```

### Get Organization Webhook Metrics

**Endpoint**: `GET /api/org/{org_id}/webhook_metrics`

Same shape as API metrics (`total_requests`, `success_rate`, `buckets`).

### Get Organization Device Metrics

**Endpoint**: `GET /api/org/{org_id}/device_metrics` (scope: `read-platform-metrics`, also accepts `filter_tags`)

```json
{
  "buckets": [
    { "timestamp": "2025-04-25T00:00:00Z", "registered_devices": 127, "active_devices": 119, "never_active_devices": 8 }
  ],
  "total_active_devices": 119,
  "total_registered_devices": 127,
  "total_never_active_devices": 8
}
```

Active = transmitted at least one packet in the interval. Never active = registered, awaiting first transmission. Except at `hour` interval, the partial (most recent) bucket returns empty values.

## Organization Management

### Retrieve / Update Organization Metadata

**Endpoints**: `GET /api/org/{org_id}` (scope `read-organization-metadata`), `PATCH /api/org/{org_id}` (scope `write-organization-metadata`)

Organization object:

```json
{
  "org_id": "7db20441-...",
  "name": "Acme IoT Solutions",
  "contact_info": { "phoneNumber": "+15550100", "email": "ops@acme.com" },
  "address": { "street_address": "123 Main St", "city": "San Francisco", "state": "CA", "country": 840 },
  "timezone": "America/Los_Angeles"
}
```

Note `country` is a numeric ISO-3166 code, and `timezone` an IANA string. PATCH uses `set_` fields (at least one required): `set_name`, `set_address`, `set_contact_info`, `set_timezone`.

## User Management

Roles are `admin` or `member`.

### List Organization Users

**Endpoint**: `GET /api/org/{org_id}/users` (scope: `read-users`)

Params: `page_number` (default 0), `page_size` (5–100, default 10). Returns `{ "users": [ ... ] }`:

```json
{
  "user_id": "u_...",
  "email": "jane@acme.com",
  "email_confirmed": true,
  "first_name": "Jane",
  "last_name": "Doe",
  "created_at": 1704067200,
  "last_active_at": 1704153600,
  "role": "admin"
}
```

### Add User to Organization

**Endpoint**: `POST /api/org/{org_id}/users` (scope: `write-users`)

```json
{ "email": "newuser@example.com", "role": "member" }
```

Adds directly, no invitation created. The user must already have a Hubble account; otherwise use Invitations.

### Update User in Organization

**Endpoint**: `PATCH /api/org/{org_id}/users/{user_id}` (scope: `write-users`)

```json
{ "set_first_name": "John", "set_last_name": "Doe", "set_role": "admin" }
```

### Delete User from Organization

**Endpoint**: `DELETE /api/org/{org_id}/users/{user_id}` (scope: `write-users`)

Removes the user's membership. Response: `200` empty object.

## Invitation Management

### List Pending Invites

**Endpoint**: `GET /api/org/{org_id}/invitations` (scope: `read-invitations`)

Params: `page_number`, `page_size`. Response:

```json
{
  "invites": [
    { "invitee_email": "new@example.com", "inviter_email": "jane@acme.com", "created_at": 1704067200, "expires_at": 1704672000, "role": "member" }
  ],
  "total_invites": 1
}
```

### Invite User to Organization

**Endpoint**: `POST /api/org/{org_id}/invitations` (scope: `write-invitations`)

```json
{ "invitee_email": "new@example.com", "role": "member" }
```

### Delete Invitation

**Endpoint**: `DELETE /api/org/{org_id}/invitations` (scope: `write-invitations`)

Revocation is **by email in the request body**, not by an invitation ID in the path:

```json
{ "invitee_email": "new@example.com" }
```

## Billing

### Get Recent Invoices

**Endpoint**: `GET /api/org/{org_id}/billing/invoices` (scope: `read-billing-invoices`)

```json
{
  "invoices": [
    {
      "invoice_id": "in_...",
      "invoice_number": "ACME-0042",
      "issue_timestamp": 1704067200.0,
      "due_timestamp": 1706745600.0,
      "status": "PENDING",
      "total_balance": 1250.0,
      "remaining_balance": 1250.0
    }
  ]
}
```

`status`: `DRAFT` → `PENDING` (ready to pay) → `COMPLETED` (paid).

### Get Invoice PDF

**Endpoint**: `GET /api/org/{org_id}/billing/invoices/{invoice_id}/pdf` (scope: `read-billing-invoices`)

Returns binary `application/pdf`.

### Get Billing Usage

**Endpoint**: `GET /api/org/{org_id}/billing/usage` (scope: `read-billing-usage`)

```json
{
  "usage": [
    { "usage_timestamp": "2025-04-25T00:00:00Z", "usage_type": "Daily Active Devices", "usage_value": 119 }
  ]
}
```

`usage_type` is `Daily Active Devices` or `Monthly Active Devices`.

### List Active Devices for the Current Billing Period

**Endpoint**: `GET /api/org/{org_id}/billing/active-devices` (scope: `read-billing-usage`)

A device is active if its most recent packet falls in the current Stripe billing period. Params: `limit`, `network_type` (`terrestrial` | `satellite`; satellite requires satellite access), `Continuation-Token` header pagination.

```json
{
  "devices": [
    { "device_id": "6ea53e36-...", "name": "sensor-001", "network_type": "terrestrial", "last_active": 1704153600.5 }
  ],
  "period_start": "2025-04-01T00:00:00Z",
  "period_end": "2025-05-01T00:00:00Z"
}
```

### Get Current Subscription / Plan

**Endpoint**: `GET /api/org/{org_id}/billing/subscription` (scope: `read-billing-invoices`)

Plan tiers: `GROWTH`, `SCALE`, `ENTERPRISE`, `SANDBOX`. Careful with timestamps here: they're Hubble unix-**microsecond** integers, unlike the second-precision timestamps elsewhere.

### List Saved Card Payment Methods

**Endpoint**: `GET /api/org/{org_id}/billing/payment-method` (scope: `read-billing-invoices`)

Returns `{ "payment_methods": [ { "id": "pm_...", "type": "card", "brand": "visa", "last4": "4242", ... } ], "default_payment_method_id": "pm_..." }`. The default may be empty even when cards exist.

## Errors

Error responses share one shape:

```json
{ "code": 400, "description": "human-readable detail", "name": "Bad Request" }
```

`name` is one of: `Bad Request`, `Unauthorized`, `Not Found`, `Too Many Requests`, `Internal Server Error`. Descriptions are diagnostic and can change; don't program against them.

| Status | Meaning | Action |
|--------|---------|--------|
| 200 | Success | — |
| 400 | Bad request | Check body shape and parameter formats |
| 401 | Unauthorized | Verify `Bearer` prefix, key validity, expiration |
| 403 | Forbidden | Key lacks the required scope, or feature not enabled for org |
| 404 | Not found | Validate IDs |
| 429 | Rate limited | Honor `Retry-After` (max 300 s), back off |
| 5xx | Server error | Retry with backoff; batch device operations are idempotent and safe to retry whole |

## Common Patterns

### Continuation-token pagination

The termination rule differs by mode. For a **bounded query** (`end` set), an absent or empty token means the range is fully consumed. For an **open stream** (`end` omitted), an empty token means "caught up, nothing new yet": keep your last non-empty token, wait `Retry-After`, and poll again. Breaking on empty in an open stream silently stops live ingestion.

```python
def fetch_bounded(url, headers, params):
    """Bounded query: params include 'end'. Terminates when the range is consumed."""
    token = None
    while True:
        h = dict(headers)
        if token:
            h["Continuation-Token"] = token   # query params are ignored once a token is set
        resp = requests.get(url, headers=h, params=None if token else params)
        yield from resp.json().get("packets", [])
        token = resp.headers.get("Continuation-Token")
        if not token:          # bounded mode only: absent/empty means done
            return

def tail_stream(url, headers, params, on_packets):
    """Open stream: params omit 'end'. Never terminates; polls when caught up."""
    token = None
    while True:
        h = dict(headers)
        if token:
            h["Continuation-Token"] = token
        resp = requests.get(url, headers=h, params=None if token else params)
        wait = int(resp.headers.get("Retry-After", 3))
        if resp.status_code == 429:
            time.sleep(wait)
            continue
        on_packets(resp.json().get("packets", []))
        new_token = resp.headers.get("Continuation-Token")
        if new_token:
            token = new_token   # keep the LAST non-empty token; empty = caught up
        else:
            time.sleep(wait)    # caught up: pause, then re-poll with the same token
```

### Base64 payloads

Packet payloads and device keys cross JSON as Base64. Decode with `base64.b64decode(payload)` / `Buffer.from(payload, 'base64')`.

## Further Reading

- **[../SKILL.md](../SKILL.md)**: quick reference and overview
- **[workflows.md](./workflows.md)**: step-by-step implementation guides
- **[examples.md](./examples.md)**: runnable code examples
- **[troubleshooting.md](./troubleshooting.md)**: common errors and fixes
- **[../resources/hubble-openapi.yaml](../resources/hubble-openapi.yaml)**: the OpenAPI spec this reference is generated from
