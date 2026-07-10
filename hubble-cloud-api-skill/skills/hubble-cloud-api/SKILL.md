---
name: hubble-cloud-api
description: This skill should be used when the user asks to integrate with the Hubble Network Cloud API, e.g. "register devices on Hubble", "retrieve Hubble packets", "stream packet data", "configure a Hubble webhook", "rotate a Hubble API key", "batch update devices", "list Hubble metrics", "Hubble billing/invoices", or mentions Hubble Network, Hubble IoT, api.hubble.com, read-devices/write-devices scopes, or the HTTP-X-HUBBLE-TOKEN header.
---

# Hubble Cloud API Integration

## Overview

Hubble Network connects off-the-shelf Bluetooth chips to a global network of 90M+ gateways. This skill covers integration with the Hubble Cloud API (the Hubble Platform API) for device management, packet retrieval, webhooks, metrics, and organization administration.

- **Base URL**: `https://api.hubble.com`
- **Versioning**: rolling release, continuous deployment, backward compatible

## Domain Model

**Device**: a Bluetooth hardware endpoint registered on Hubble. Identified by a UUID (`device.id`), with an encryption config (`AES-256-CTR`, `AES-128-CTR`, `AES-128-EAX`, or `NONE`), an EID rotation mode (`UNIX_TIME` or `DEVICE_UPTIME`), and custom/platform tags. Every device carries an `_env` platform tag (`production` or `sandbox`).

**Packet**: data received via gateways or satellites. Contains a Base64 decrypted payload, counter and sequence number, location, and a `network_type` of `TERRESTRIAL` or `SATELLITE`.

**Webhook**: an HTTP endpoint that receives packet batches via push. Configurable batch size (10–1000, default 100). Hubble generates the webhook secret at creation.

**Organization**: top-level container (UUID) for devices, users, API keys, webhooks, billing.

**API Key**: bearer token with granular scopes and optional expiration.

### Data flow

1. Device broadcasts a Bluetooth advertisement (or satellite uplink).
2. A gateway (phone, fixed gateway, or satellite) forwards it to Hubble Network.
3. Platform processes and decrypts.
4. Data is delivered via webhook push, API streaming (continuation-token pagination), or metrics endpoints.

## Authentication

Send the API key as a bearer token on every request:

```
Authorization: Bearer <api-key>
```

Generate keys from Hubble Dashboard → Developer Tools → API Tokens, or via `POST /api/org/{org_id}/key`. Keys can't be retrieved after creation; store them in a secret manager or environment variable.

### Scopes

Scopes follow the `read-<resource>` / `write-<resource>` naming pattern:

`read-devices`, `write-devices`, `read-packets`, `read-webhooks`, `write-webhooks`, `read-api-keys`, `write-api-keys`, `read-users`, `write-users`, `read-invitations`, `write-invitations`, `read-organization-metadata`, `write-organization-metadata`, `read-platform-metrics`, `read-billing-invoices`, `read-billing-usage`

**Watch out**: creating a key with no scopes grants ALL scopes (admin-level). Always pass an explicit scope list. For the full catalog with per-endpoint requirements, see `references/api-reference.md`.

## Rate Limits

On `429`, honor the `Retry-After` header (0–300 seconds) and back off exponentially. The packets endpoint also attaches `Retry-After` to `200` responses as a polling hint when you're caught up. Prefer batch endpoints and webhook push over polling to stay under limits.

## API Endpoint Map

For request/response schemas and every parameter, see `references/api-reference.md`. For step-by-step implementation guides, see `references/workflows.md`. For runnable examples, see `references/examples.md`.

### Device Management

- `POST /api/v2/org/{org_id}/devices`: register 1–1,000 devices (`encryption` required; optional `names`, `tags`, `eid_rotation`, `install_locations`, `key_format=hex`)
- `GET /api/org/{org_id}/devices`: list with `filter_tags`, `filter_created_ts`/`filter_most_recent_packet_ts` (`between:{after}:{before}`), `sort_field`, `sort_ascending`, `limit` (10–1000, default 250)
- `GET /api/org/{org_id}/devices/{device_id}`: retrieve one
- `PATCH /api/org/{org_id}/devices/{device_id}`: update one (`set_name`, `set_tags`, `set_install_location`)
- `PATCH /api/org/{org_id}/devices`: batch update (up to 1,000, idempotent)
- `DELETE /api/org/{org_id}/devices`: batch delete via `device_ids` body (up to 1,000)
- `DELETE /api/org/{org_id}/devices/{device_id}`: delete one

Registration auto-generates device IDs and encryption keys. Pick `eid_rotation.counter_source: DEVICE_UPTIME` for devices without a reliable clock; it must match the firmware's mode.

### Packet Retrieval

- `GET /api/org/{org_id}/packets`: stream with continuation-token pagination

Parameters (initial request only): `start`, `end` (UTC **seconds**, default last 7 days; omit `end` for an open stream), `device_id` (troubleshooting only), `filter_tags` (platform tags only: `_env:production`, `_env:sandbox`). Data is retained 30 days.

### Webhook Management

- `POST /api/org/{org_id}/webhooks`: register endpoint (`url`, `name`, `max_batch_size`); response includes the Hubble-generated `secret` (shown once)
- `GET /api/org/{org_id}/webhooks`: list
- `PATCH /api/org/{org_id}/webhooks/{webhook_id}`: update (`set_url`, `set_name`, `set_max_batch_size`)
- `DELETE /api/org/{org_id}/webhooks/{webhook_id}`: remove

### Platform Metrics

- `GET /api/org/{org_id}/api_metrics`: request counts + success rate
- `GET /api/org/{org_id}/packet_metrics`: packet volume (supports `filter_tags`)
- `GET /api/org/{org_id}/webhook_metrics`: delivery success/failure
- `GET /api/org/{org_id}/device_metrics`: registered/active/never-active counts (supports `filter_tags`)

Shared params: `days` (1–365, default 1) and `time_interval` (`hour`/`day`/`month`, auto-selected from `days`). The newest bucket is partial.

### Organization, Users, Invitations

- `GET|PATCH /api/org/{org_id}`: read/update org metadata (PATCH uses `set_name`, `set_address`, `set_contact_info`, `set_timezone`)
- `GET|POST /api/org/{org_id}/users`, `PATCH|DELETE .../users/{user_id}`: manage users (roles: `admin`, `member`; PATCH uses `set_first_name`, `set_last_name`, `set_role`)
- `GET|POST|DELETE /api/org/{org_id}/invitations`: manage invites; revoke by `invitee_email` in the DELETE body, not by ID

### API Keys

- `GET /api/org/{org_id}/check`: validate current key (returns `{ org_id }`)
- `GET|POST /api/org/{org_id}/key`, `PATCH|DELETE .../key/{key_id}`: manage keys; PATCH can change name, scopes, and expiration (`set_name`, `set_scopes`, `set_expires_at_seconds`; 0 = never expires)
- `GET /api/org/{org_id}/key_scopes`: list available scopes

### Billing

- `GET /api/org/{org_id}/billing/invoices`: list invoices (status: `DRAFT` → `PENDING` → `COMPLETED`)
- `GET /api/org/{org_id}/billing/invoices/{invoice_id}/pdf`: download PDF
- `GET /api/org/{org_id}/billing/usage`: Daily/Monthly Active Devices usage records
- `GET /api/org/{org_id}/billing/active-devices`: devices active in the current billing period (paginated)
- `GET /api/org/{org_id}/billing/subscription`: plan snapshot (timestamps in unix **microseconds**)
- `GET /api/org/{org_id}/billing/payment-method`: saved cards

## Packet Structure (Critical)

The packets endpoint returns a **nested** structure. Field locations differ from what naive callers expect, and getting them wrong is the most common integration bug.

```json
{
  "location": {
    "timestamp": 1704153600.123,
    "latitude": 37.7749,
    "longitude": -122.4194,
    "altitude": 12.5,
    "horizontal_accuracy": 8.2,
    "vertical_accuracy": 15.0
  },
  "device": {
    "id": "6ea53e36-b7fb-429f-8c2e-d536cab71089",
    "name": "sensor-001",
    "tags": { "_env": "production" },
    "payload": "SGVsbG8gV29ybGQ=",
    "timestamp": 1704153600.123,
    "rssi": -65.5,
    "counter": 12345,
    "sequence_number": 678
  },
  "network_type": "TERRESTRIAL",
  "gateway": { "gateway_id": "0d9c2f1e-...", "service_id": "fca6" }
}
```

Field locations and semantics:
- Device ID: `packet.device.id`: **not** `packet.device_id`
- RSSI: `packet.device.rssi`: **not** `packet.rssi`
- GPS: `packet.location.latitude`, `packet.location.longitude`
- Timestamps are Unix epoch **seconds** (float); multiply by 1000 for JS `Date`
- `network_type` is `TERRESTRIAL` or `SATELLITE`
- TERRESTRIAL: `location` is the scanning gateway's latest GPS lock; `device.timestamp` is gateway detection time; `device.rssi` is measured by the gateway
- SATELLITE: `location.timestamp` equals `device.timestamp` (satellite detection time)
- `gateway` appears only on self-provided packets (your own gateways) with gateway context at ingest

## Pagination

Large-dataset endpoints (`/packets`, `/devices`, `/billing/active-devices`) use the `Continuation-Token` **header**, not offset/cursor query params:

1. Issue the initial request with query parameters.
2. Read up to 1,000 items from the response.
3. Read the `Continuation-Token` response header. On a bounded query (`end` set, or a non-packets list endpoint), an absent or empty token means you're done.
4. If present, reissue with `Continuation-Token: <value>` set in request headers. Once a token is supplied, other query params are ignored; the token carries the query state.
5. On `/packets` with an open stream (`end` omitted), an empty token does NOT mean done. It means "no new packets yet": keep the last non-empty token, honor `Retry-After`, and poll again with that same token. Breaking on empty here silently stops live ingestion.

For a complete streaming loop implementation, see `references/examples.md`.

## Data Encoding

Packet payloads (`device.payload`) and device keys cross JSON as Base64. Decode with the standard library (`base64.b64decode` / `Buffer.from(s, 'base64')`). Device keys can alternatively be requested as hex at registration with `key_format=hex`.

## Webhooks

Hubble POSTs packet batches to your URL. The body is the same shape as the packets endpoint: `{ "packets": [ <packet>, ... ] }` with 1 to `max_batch_size` full packet objects.

Every request carries an `HTTP-X-HUBBLE-TOKEN` header holding the webhook secret Hubble generated when you created the webhook. Validate it before processing, and return 2xx only on successful receipt (any non-2xx triggers automatic retry).

For a receiver with signature validation, see `references/examples.md`. For delivery-failure debugging, see `references/troubleshooting.md`.

## Error Handling

All errors share one JSON shape: `{ "code": 400, "description": "...", "name": "Bad Request" }`. Descriptions are diagnostic and may change; don't program against them.

| Status | Meaning | Action |
|--------|---------|--------|
| 200 | Success | — |
| 400 | Bad request | Check body shape and parameter formats |
| 401 | Missing/invalid token | Verify `Bearer` prefix, key validity, expiration |
| 403 | Forbidden | Key lacks the required scope; confirm org ID |
| 404 | Not found | Validate IDs |
| 429 | Rate limited | Honor `Retry-After` (max 300 s), back off |
| 500 | Server error | Retry with backoff; batch device ops are idempotent, retry whole |

## Quick Diagnostics

Validate the API key and enumerate scopes:

```bash
curl -H "Authorization: Bearer $HUBBLE_API_TOKEN" \
  https://api.hubble.com/api/org/$HUBBLE_ORG_ID/check

curl -H "Authorization: Bearer $HUBBLE_API_TOKEN" \
  https://api.hubble.com/api/org/$HUBBLE_ORG_ID/key_scopes
```

For Python users, the [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) SDK (`pip install pyhubblenetwork`) wraps the common flows: `Organization(org_id, api_token)` gives you `register_device()`, `list_devices()`, `retrieve_packets()`, and `ingest_packet()`, plus local BLE scanning and payload decryption for end-to-end testing without hand-rolling HTTP.

## Best Practices

- Prefer batch endpoints (up to 1,000 items) over N single-item calls.
- Push over poll: use webhooks for real-time data.
- Back off on 429/5xx; never retry tightly. Honor `Retry-After`.
- Always pass explicit `scopes` when creating keys; a scopeless key is an admin key.
- Treat device encryption keys as secrets; Hubble does not store recoverable copies.
- Remember `filter_tags` on packets only supports platform tags (`_env:...`), not custom tags.

## Additional Resources

- **`references/api-reference.md`**: every endpoint with parameters, responses, and examples
- **`references/workflows.md`**: multi-step guides (device onboarding, packet streaming, webhook setup, key rotation, batch operations)
- **`references/examples.md`**: runnable Python code for auth, device management, packets, webhooks, metrics
- **`references/troubleshooting.md`**: symptom-indexed fixes for auth, registration, pagination, Base64, rate-limit, and webhook issues
- **`resources/hubble-openapi.yaml`**: the platform's OpenAPI spec (source of truth for this skill)
- **pyhubblenetwork**: Python SDK + CLI: https://github.com/HubbleNetwork/pyhubblenetwork
- **Hubble API docs**: https://hubble.com/docs/api-specification/hubble-platform-api
- **Support**: support@hubble.com
