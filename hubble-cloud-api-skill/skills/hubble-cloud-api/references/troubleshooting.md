# Hubble Cloud API - Troubleshooting Guide

Common errors, their causes, and solutions when working with the Hubble Cloud API.

## Table of Contents

- [Authentication Errors](#authentication-errors)
- [Device Registration Errors](#device-registration-errors)
- [Device Update Failures](#device-update-failures)
- [Packet Retrieval Issues](#packet-retrieval-issues)
- [Packet Parsing Bugs](#packet-parsing-bugs)
- [Webhook Problems](#webhook-problems)
- [Rate Limiting](#rate-limiting)
- [Pagination Issues](#pagination-issues)
- [Metrics Gotchas](#metrics-gotchas)
- [Base64 Encoding Errors](#base64-encoding-errors)
- [Network and Connectivity](#network-and-connectivity)

---

## Error Response Shape

Every error uses one JSON shape:

```json
{ "code": 400, "description": "human-readable detail", "name": "Bad Request" }
```

`name` is one of: `Bad Request`, `Unauthorized`, `Not Found`, `Too Many Requests`, `Internal Server Error`. Descriptions are diagnostic and can change over time, so don't parse or branch on them.

---

## Authentication Errors

### 401 Unauthorized - Invalid Token

**Symptom**: All API requests return `401 Unauthorized`

**Possible Causes**:
1. Missing `Authorization` header
2. Invalid token format
3. Expired API key
4. Deleted API key

**Solutions**:

**Check header format**:
```python
# ❌ Wrong
headers = {"Authorization": "your-token"}

# ✓ Correct
headers = {"Authorization": "Bearer your-token"}
```

**Verify the key is valid**:
```bash
curl -X GET "https://api.hubble.com/api/org/YOUR_ORG_ID/check" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

A valid key returns `{ "org_id": "..." }`. A `401` means the key is missing, invalid, or expired.

**Check expiration**: keys have an `expires_at_seconds` field (0 means never expires). List your keys with `GET /api/org/{org_id}/key` and check whether the key expired. You can extend it with `PATCH /api/org/{org_id}/key/{key_id}` and `{"set_expires_at_seconds": 0}`, or generate a new key from Dashboard → Developer Tools → API Tokens.

### 403 Forbidden - Insufficient Permissions

**Symptom**: Specific endpoints return `403 Forbidden`

**Possible Causes**:
1. API key lacks the required scope
2. Attempting to access resources from a different organization
3. Feature not enabled for the org (e.g. satellite filtering on billing endpoints)

**Solutions**:

**List available scopes**:
```bash
curl -X GET "https://api.hubble.com/api/org/YOUR_ORG_ID/key_scopes" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Response shape: `{ "scopes": [ { "scope_id": "read-devices", "display_name": "..." } ] }`

**Required scopes by operation**:
- Register/update/delete devices: `write-devices`
- List devices: `read-devices`
- Query packets: `read-packets`
- Create/update/delete webhooks: `write-webhooks`
- View metrics: `read-platform-metrics`

**Fix**: update the key's scopes in place with `PATCH /api/org/{org_id}/key/{key_id}` and `{"set_scopes": [...]}`, or create a new key with the right scopes.

**Watch out**: a key created with no explicit `scopes` gets ALL scopes (admin-level access). That's not an error you'll see, it's a footgun. Always pass an explicit scope list when provisioning keys.

**Verify organization ID**: make sure the `org_id` in the URL matches the org the key belongs to.

---

## Device Registration Errors

Registration is `POST /api/v2/org/{org_id}/devices`. The API generates device IDs and keys; you never upload key material.

### 400 Bad Request - Missing encryption

**Symptom**: Registration fails with `400 Bad Request`

**Cause**: `encryption` is the only required field, and it's missing or invalid.

**Solution**:
```python
# ✓ Minimal valid request
payload = {"encryption": "AES-256-CTR"}

# Valid encryption values:
# AES-256-CTR (32-byte key), AES-128-CTR (16-byte key),
# AES-128-EAX (16-byte key, IN100 protocol), NONE
```

### 400 Bad Request - Array length mismatch

**Symptom**: `400` when passing `names`, `tags`, or `install_locations`

**Cause**: These optional arrays must have exactly `n_devices` entries.

```python
# ❌ Wrong: 3 devices, 2 names
payload = {"n_devices": 3, "encryption": "AES-128-CTR", "names": ["a", "b"]}

# ✓ Correct
payload = {"n_devices": 3, "encryption": "AES-128-CTR", "names": ["a", "b", "c"]}
```

### 400 Bad Request - Invalid period_exponent

**Symptom**: `400` when setting `eid_rotation.period_exponent`

**Cause**: `period_exponent` only applies to `AES-128-EAX` (IN100 protocol) and must be 10 to 15 inclusive.

### Lost device keys

**Symptom**: You need a device's encryption key after registration

**Cause**: Keys are returned once, in the registration response. There's no retrieval endpoint and Hubble doesn't store a recoverable copy.

**Fix**: register a replacement device, store the new key securely, and reflash the firmware with it.

### Device transmits but packets won't decrypt

**Symptom**: Device is broadcasting, gateway picks it up, but no usable packets arrive

**Cause**: The firmware's counter mode doesn't match the registered `eid_rotation.counter_source`. A device registered with `UNIX_TIME` (the default) must maintain accurate epoch time; a device using its uptime counter must be registered with `DEVICE_UPTIME`.

**Fix**: confirm the registered mode (`GET /api/org/{org_id}/devices/{device_id}`, check `eid_rotation`) matches the firmware configuration. If they differ, re-register the device with the right mode.

---

## Device Update Failures

### PATCH doesn't update anything

**Symptom**: `PATCH /api/org/{org_id}/devices/{device_id}` returns an error or the device is unchanged

**Cause**: Update fields use a `set_` prefix. Sending `{"name": ..., "tags": ...}` isn't the API's shape.

```python
# ❌ Wrong
requests.patch(url, headers=headers, json={"name": "Sensor 1", "tags": {"location": "warehouse-a"}})

# ✓ Correct
requests.patch(url, headers=headers, json={"set_name": "Sensor 1", "set_tags": {"location": "warehouse-a"}})
```

`set_tags` replaces the device's custom tags with the map you send. Devices allow up to 10 tags (keys ≤ 32 chars, values ≤ 128 chars).

### Batch operation failed mid-way

**Symptom**: Batch update (`PATCH /devices`) or batch delete (`DELETE /devices` with `{"device_ids": [...]}`) returned a `5xx`

**Cause**: On an internal error, some items in the batch may have applied and others not.

**Fix**: each item is idempotent, so retry the whole request. Re-applying an already-applied update or delete is safe and converges the batch.

---

## Packet Retrieval Issues

### No Packets Returned

**Symptom**: API returns an empty `packets` array

**Possible Causes**:
1. Devices haven't transmitted yet
2. `start`/`end` sent in the wrong format
3. Time range outside the 30-day retention window
4. Filtering by a custom tag (unsupported)
5. Wrong organization ID

**Solutions**:

**Check the timestamp format first.** `start` and `end` are UTC Unix timestamps in integer **seconds**. Passing ISO-8601 strings or milliseconds is the most common cause of empty results:

```python
from datetime import datetime, timedelta, timezone

# ❌ Wrong: ISO-8601 string
params = {"start": "2024-01-15T00:00:00Z"}

# ❌ Wrong: milliseconds
params = {"start": 1705276800000}

# ✓ Correct: integer seconds
start = int((datetime.now(timezone.utc) - timedelta(days=7)).timestamp())
params = {"start": start}
```

**Mind the retention window**: granular packet data is available up to 30 days back. Queries entirely before that return nothing.

**Check tag filters**: `filter_tags` only supports platform tags (`_env:production`, `_env:sandbox`). Filtering by a custom tag isn't supported on packets, so it won't match what you expect. Drop the filter and re-query.

**Check whether the device ever transmitted**:
```python
response = requests.get(
    f"https://api.hubble.com/api/org/{ORG_ID}/devices/{DEVICE_ID}",
    headers={"Authorization": f"Bearer {TOKEN}"}
)
device = response.json()
print(device.get("most_recent_packet"))  # empty if the device never transmitted
```

**Remove filters temporarily**: query without `device_id` to see whether any packets exist for the org.

### Empty response but you expect a live stream

**Symptom**: `packets` is empty and the `Continuation-Token` header is an empty string

**Cause**: That's not an error. An empty-string token means you're caught up with the stream.

**Fix**: keep your last non-empty token, wait the number of seconds in the `Retry-After` response header (0 to 300), and poll again with that token.

---

## Packet Parsing Bugs

The packet object is nested, and reading fields from the wrong level is the most common integration bug.

```python
packet = response.json()["packets"][0]

# ✓ Correct field locations
device_id = packet["device"]["id"]          # not packet["device_id"]
rssi = packet["device"].get("rssi")          # not packet["rssi"]
lat = packet["location"]["latitude"]
lon = packet["location"]["longitude"]
payload_b64 = packet["device"]["payload"]    # Base64 of the DECRYPTED payload

# Timestamps are Unix seconds as floats
ts_ms = packet["device"]["timestamp"] * 1000  # for JS Date interop

# network_type is TERRESTRIAL or SATELLITE
if packet["network_type"] == "TERRESTRIAL":
    ...

# gateway is OPTIONAL: only on self-provided packets with gateway context
gw = packet.get("gateway")            # don't assume it exists
if gw:
    print(gw.get("gateway_id"), gw.get("service_id"))  # service_id e.g. "fca6"
```

### Location looks stale or coarse

**Symptom**: TERRESTRIAL packet locations are older or less precise than expected

**Cause**: For TERRESTRIAL packets, `location` is the scanning gateway's most recent GPS lock, not a fix taken at detection time. `location.timestamp` tells you when that lock happened; compare it with `device.timestamp` (when the gateway detected the packet) to see the gap.

---

## Webhook Problems

### Webhook Not Receiving Packets

**Symptom**: Webhook endpoint never receives POST requests

**Possible Causes**:
1. Webhook URL not publicly accessible
2. Firewall blocking requests
3. HTTPS certificate issues
4. No devices transmitting
5. Webhook deleted

**Diagnostic Steps**:

**1. Verify the webhook is registered**:
```bash
curl -X GET "https://api.hubble.com/api/org/YOUR_ORG_ID/webhooks" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Note: the list response has `webhook_id`, `name`, `url`, `max_batch_size`. It has no delivery stats; use webhook metrics for that.

**2. Check delivery health via metrics**:
```python
response = requests.get(
    f"https://api.hubble.com/api/org/{ORG_ID}/webhook_metrics",
    headers={"Authorization": f"Bearer {TOKEN}"},
    params={"days": 1, "time_interval": "hour"}
)
metrics = response.json()
print(f"Requests: {metrics['total_requests']}")
print(f"Success rate: {metrics['success_rate']}")  # 0-1, not a percentage
```

**3. Test endpoint accessibility**:
```bash
# Test from an external location; body shape matches real deliveries
curl -X POST "https://your-domain.com/webhook/hubble" \
  -H "Content-Type: application/json" \
  -H "HTTP-X-HUBBLE-TOKEN: your-secret" \
  -d '{"packets": []}'
```

**4. Check the HTTPS certificate**:
```bash
curl -v https://your-domain.com/webhook/hubble
# Look for SSL/TLS errors
```

### Lost the webhook secret

**Symptom**: You need the secret to validate `HTTP-X-HUBBLE-TOKEN` but didn't store it

**Cause**: Hubble generates the secret at webhook creation and returns it once. List responses never include it.

**Fix**: delete the webhook and create a new one, then store the new secret from the creation response.

### Webhook Receiving 403 Errors

**Symptom**: Deliveries failing, your endpoint returns 403

**Cause**: Token validation failing

**Solution**:
```python
@app.route('/webhook/hubble', methods=['POST'])
def webhook():
    # Header name is HTTP-X-HUBBLE-TOKEN; frameworks expose it differently.
    # Flask/werkzeug:
    token = request.headers.get('HTTP-X-HUBBLE-TOKEN')

    if token != WEBHOOK_SECRET:
        abort(403)

    # Body shape: {"packets": [ <full packet objects> ]}
    packets = request.json.get('packets', [])
    return '', 200
```

### Webhook Timeouts

**Symptom**: High failure rate, timeout errors

**Cause**: Endpoint takes too long to respond. Non-2xx responses (including timeouts) trigger retries.

**Solution**: validate, queue, and return 200 immediately; process asynchronously.

```python
from queue import Queue
from threading import Thread

packet_queue = Queue()

def process_packets_worker():
    while True:
        packet = packet_queue.get()
        try:
            process_packet(packet)  # slow processing
        finally:
            packet_queue.task_done()

worker = Thread(target=process_packets_worker, daemon=True)
worker.start()

@app.route('/webhook/hubble', methods=['POST'])
def webhook():
    token = request.headers.get('HTTP-X-HUBBLE-TOKEN')
    if token != WEBHOOK_SECRET:
        abort(403)

    for packet in request.json.get('packets', []):
        packet_queue.put(packet)

    return '', 200  # respond fast; process in the background
```

---

## Rate Limiting

### 429 Too Many Requests

**Symptom**: `429 Too Many Requests` response

**Solutions**:

**Honor Retry-After**: the response carries a `Retry-After` header (0 to 300 seconds). On the packets endpoint it also appears on `200` responses as a polling hint once you're caught up.

```python
import time

def make_request_with_retry(url, headers, max_retries=5):
    """Make request honoring Retry-After with exponential backoff"""
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)

        if response.status_code != 429:
            return response

        retry_after = int(response.headers.get('Retry-After', 2 ** attempt))
        print(f"Rate limited. Waiting {retry_after}s... (attempt {attempt + 1}/{max_retries})")
        time.sleep(retry_after)

    raise Exception("Max retries exceeded")
```

**Use batch operations**:
```python
# ❌ Bad: 1000 individual requests
for device_id in device_ids:
    update_device(device_id)

# ✓ Good: 1 batch request (max 1000 per batch)
batch_update_devices(updates)
```

**Prefer push over poll**: webhooks deliver packets without any polling budget.

---

## Pagination Issues

### Only getting the first page

**Symptom**: Only getting up to 1,000 results

**Cause**: Not implementing continuation-token pagination

**Solution**:
```python
def fetch_all_packets(url, headers, params):
    """Fetch all results using continuation tokens"""
    all_results = []
    token = None

    while True:
        h = dict(headers)
        if token:
            h['Continuation-Token'] = token

        # Once a token is set, query params are ignored; only send them initially
        response = requests.get(url, headers=h, params=None if token else params)
        response.raise_for_status()

        all_results.extend(response.json().get('packets', []))

        token = response.headers.get('Continuation-Token')
        if not token:   # header absent or empty string: done / caught up
            break

    return all_results
```

### Changing query parameters mid-stream does nothing

**Symptom**: You adjusted `start`, `end`, or `device_id` but results didn't change

**Cause**: Once you pass a `Continuation-Token`, the API ignores all other query parameters. The token carries the original query's configuration.

**Fix**: to change the query, drop the token and start a fresh request with new parameters.

### Continuation token rejected

**Symptom**: `400 Bad Request` when reusing an old token

**Fix**: restart the query from the beginning with fresh parameters. Don't park tokens for long periods.

---

## Metrics Gotchas

### The newest bucket looks like a drop in traffic

**Symptom**: The most recent metrics bucket shows far lower values

**Cause**: The newest bucket is partial; it doesn't span a full `time_interval` yet. Older buckets are complete.

Also note: on `device_metrics`, the partial bucket returns empty values entirely, except when using the `hour` interval.

### Wrong parameter names

The metrics endpoints take `days` (1 to 365, default 1) and `time_interval` (`hour`, `day`, `month`). If you omit `time_interval`, it's auto-selected from `days` (1 day → hour, 2-31 → day, 32-365 → month). Total buckets are capped at 365, which further restricts `days` at small intervals.

### Success rate looks tiny

`success_rate` is a 0-1 fraction, not a percentage. `0.991` means 99.1%. With zero requests it defaults to 1.0.

---

## Base64 Encoding Errors

### Invalid Base64 String

**Symptom**: `binascii.Error: Invalid base64-encoded string`

**Solutions**:

**Add padding if missing**:
```python
def fix_base64_padding(b64_string):
    """Add missing padding to Base64 string"""
    missing_padding = len(b64_string) % 4
    if missing_padding:
        b64_string += '=' * (4 - missing_padding)
    return b64_string

payload_b64 = fix_base64_padding(packet['device']['payload'])
payload = base64.b64decode(payload_b64)
```

**Validate before decoding**:
```python
import base64
import binascii

def is_valid_base64(s):
    try:
        base64.b64decode(s, validate=True)
        return True
    except binascii.Error:
        return False
```

**Prefer hex if that's easier for your pipeline**: device keys can be requested as lowercase hex at registration with `key_format=hex`.

### String vs Bytes Confusion

**Symptom**: `TypeError: expected bytes-like object`

**Solution**:
```python
# Encoding (binary → Base64 string)
binary_data = b'Hello'
b64_string = base64.b64encode(binary_data).decode('utf-8')  # ✓ String

# Decoding (Base64 string → binary)
b64_string = "SGVsbG8="
binary_data = base64.b64decode(b64_string)  # ✓ Bytes
```

---

## Network and Connectivity

### Connection Timeout

**Symptom**: `requests.exceptions.ConnectTimeout`

**Solutions**:

**Increase timeout**:
```python
response = requests.get(url, headers=headers, timeout=30)
```

**Check network connectivity**:
```bash
nslookup api.hubble.com
ping api.hubble.com
curl -v https://api.hubble.com
```

### SSL Certificate Errors

**Symptom**: `SSLError: certificate verify failed`

**Solutions**:

**Update CA certificates**:
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install ca-certificates

# macOS
brew install openssl
```

**Temporary workaround (not for production)**:
```python
# ⚠ Disable SSL verification (development only!)
response = requests.get(url, headers=headers, verify=False)
```

---

## Debugging Checklist

When troubleshooting issues, follow this checklist:

### API Calls

- [ ] Authorization header includes "Bearer " prefix
- [ ] Organization ID is correct
- [ ] API key has the required scope (`read-*` / `write-*` names) and hasn't expired
- [ ] Request body is valid JSON
- [ ] Content-Type header set to "application/json"
- [ ] Timestamps are Unix seconds (integers for query params, floats in responses)
- [ ] `Retry-After` honored on 429s
- [ ] Continuation tokens used for pagination

### Device Registration

- [ ] `encryption` field present (AES-256-CTR, AES-128-CTR, AES-128-EAX, or NONE)
- [ ] `names`/`tags`/`install_locations` arrays match `n_devices` length
- [ ] Returned device keys stored immediately (shown once, unrecoverable)
- [ ] Firmware counter mode matches registered `eid_rotation.counter_source`

### Device Updates

- [ ] PATCH bodies use `set_name` / `set_tags` / `set_install_location`
- [ ] Batch requests capped at 1,000 items; whole batch retried on 5xx

### Webhooks

- [ ] URL is publicly accessible (not localhost)
- [ ] HTTPS with valid certificate
- [ ] Endpoint returns 200 quickly; slow work is queued
- [ ] HTTP-X-HUBBLE-TOKEN validated against the Hubble-generated secret
- [ ] Body parsed as `{"packets": [...]}`

### Packets

- [ ] Devices are registered and have transmitted (check `most_recent_packet`)
- [ ] `start`/`end` are integer UTC seconds within the last 30 days
- [ ] `filter_tags` uses platform tags only (`_env:...`)
- [ ] Fields read from `packet.device.*` / `packet.location.*` (nested, not flat)
- [ ] `gateway` treated as optional

---

## Getting Help

If issues persist after trying these solutions:

1. **Check API Status**: [status.hubble.com](https://status.hubble.com)

2. **Contact Support**:
   - Email: support@hubble.com
   - Include: timestamp, API endpoint, full error response (`code`, `name`, `description`)

3. **GitHub Issues**: [github.com/HubbleNetwork/agent-plugins/issues](https://github.com/HubbleNetwork/agent-plugins/issues)

4. **Documentation**: [hubble.com/docs](https://hubble.com/docs)

---

## Additional Resources

- [api-reference.md](./api-reference.md) - Complete endpoint documentation
- [workflows.md](./workflows.md) - Step-by-step implementation guides
- [examples.md](./examples.md) - Working code examples
- [../SKILL.md](../SKILL.md) - Core skill overview
