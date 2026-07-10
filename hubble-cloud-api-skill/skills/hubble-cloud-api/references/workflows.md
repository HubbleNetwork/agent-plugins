# Hubble Cloud API Workflows

Step-by-step implementation guides for common Hubble Cloud API tasks. Each workflow includes prerequisites, detailed steps, code examples, error handling, and verification procedures.

## Table of Contents

- [Device Onboarding](#device-onboarding)
- [Packet Streaming Setup](#packet-streaming-setup)
- [Webhook Configuration](#webhook-configuration)
- [API Key Management](#api-key-management)
- [Device Batch Operations](#device-batch-operations)

---

## Device Onboarding

### Overview

Complete workflow for registering new IoT devices with Hubble Network before deployment.

### Prerequisites

- Active Hubble organization account
- API key with `write-devices` scope (plus `read-devices` and `read-packets` for verification)
- Device hardware with Bluetooth capability

### Step 1: Choose the Encryption Config

Hubble generates device credentials server-side at registration; you don't create or upload keys. What you decide up front:

- `encryption`: `AES-256-CTR` (32-byte key), `AES-128-CTR` (16-byte key), `AES-128-EAX` (16-byte key, IN100 protocol), or `NONE`. Match your firmware's encryption library.
- `eid_rotation.counter_source`: `UNIX_TIME` (default; the device needs accurate epoch time, e.g. an RTC) or `DEVICE_UPTIME` (timeless encryption, no clock required). **This must match what the firmware is built with.**
- For `AES-128-EAX` only: `eid_rotation.period_exponent` (10 to 15, default 15).

### Step 2: Register Device via API

Send the registration request. The response contains the generated device ID and key.

**Python Implementation**:
```python
import requests

def register_devices(api_token, org_id, encryption="AES-256-CTR",
                     names=None, tags=None, eid_rotation=None):
    """Register one or more devices with Hubble Network"""
    url = f"https://api.hubble.com/api/v2/org/{org_id}/devices"

    headers = {
        "Authorization": f"Bearer {api_token}",
        "Content-Type": "application/json"
    }

    payload = {
        "n_devices": len(names) if names else 1,
        "encryption": encryption
    }
    if names:
        payload["names"] = names          # length must equal n_devices
    if tags:
        payload["tags"] = tags            # array of tag maps, one per device
    if eid_rotation:
        payload["eid_rotation"] = eid_rotation

    response = requests.post(url, json=payload, headers=headers)

    if response.status_code == 200:
        devices = response.json()["devices"]
        for d in devices:
            print(f"✓ Registered {d['name'] or d['device_id']}")
            print(f"  Device ID: {d['device_id']}")
            print(f"  Key (Base64): {d['key']}")
        return devices
    else:
        print(f"✗ Registration failed: {response.status_code}")
        print(f"  Error: {response.text}")
        return None

# Example usage: a timeless device (no RTC)
devices = register_devices(
    api_token="your-api-token",
    org_id="7db20441-a04c-49ba-8089-1197b3a66a4b",
    encryption="AES-128-CTR",
    names=["Temperature Sensor #001"],
    tags=[{
        "location": "warehouse-a",
        "sensor_type": "temperature"
    }],
    eid_rotation={"counter_source": "DEVICE_UPTIME"}
)
```

**curl Alternative**:
```bash
curl -X POST "https://api.hubble.com/api/v2/org/YOUR_ORG_ID/devices" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "n_devices": 1,
    "encryption": "AES-256-CTR",
    "names": ["Temperature Sensor #001"],
    "tags": [{
      "location": "warehouse-a",
      "sensor_type": "temperature"
    }]
  }'
```

Need the key as hex for your firmware tooling? Add `?key_format=hex` to the URL.

**Important**:
- The `key` in the response is shown once. Hubble doesn't store a recoverable copy.
- Store it securely (secret manager) and never commit it to version control.
- The binary key gets baked into the device firmware at build/provisioning time.

### Step 3: Verify Registration

Confirm the device exists by fetching it directly.

**Python Implementation**:
```python
def verify_device_registration(api_token, org_id, device_id):
    """Verify device was registered successfully"""
    url = f"https://api.hubble.com/api/org/{org_id}/devices/{device_id}"
    headers = {"Authorization": f"Bearer {api_token}"}

    response = requests.get(url, headers=headers)

    if response.status_code == 200:
        device = response.json()
        print(f"✓ Device verified in system")
        print(f"  Device ID: {device['id']}")
        print(f"  Name: {device['name']}")
        print(f"  Tags: {device.get('tags', {})}")
        print(f"  Encryption: {device.get('encryption')}")
        return True
    else:
        print(f"✗ Device not found: {response.status_code}")
        return False

# Example usage
verify_device_registration(api_token, org_id, devices[0]["device_id"])
```

### Step 4: Flash Firmware

Program the device with the key from Step 2 using the Hubble Device SDK (https://github.com/HubbleNetwork/hubble-device-sdk).

**Conceptual steps** (see the Device SDK docs for your platform: Zephyr, FreeRTOS, ESP-IDF):
1. Decode the Base64 key to its binary form (or register with `key_format=hex`).
2. Provision the key into the firmware build (Kconfig option, build variable, or provisioning step).
3. Build firmware with the matching encryption mode: `DEVICE_UPTIME` firmware needs a `DEVICE_UPTIME` registration.
4. Flash and power on. The device starts broadcasting encrypted advertisements on service UUID `0xFCA6`.

For local verification before involving the cloud, the [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) CLI can scan and decrypt advertisements with the device key:

```bash
pip install pyhubblenetwork
hubblenetwork ble scan --key "BASE64_KEY" --counter-mode DEVICE_UPTIME
```

### Step 5: Test Connectivity

Wait for the device's first packet to reach the cloud. The cheapest check is the device's `most_recent_packet` field.

```python
import time

def wait_for_first_packet(api_token, org_id, device_id, timeout=300):
    """Wait for device's first packet (up to 5 minutes)"""
    url = f"https://api.hubble.com/api/org/{org_id}/devices/{device_id}"
    headers = {"Authorization": f"Bearer {api_token}"}

    start = time.time()
    while time.time() - start < timeout:
        response = requests.get(url, headers=headers)
        if response.status_code == 200:
            recent = response.json().get("most_recent_packet") or {}
            hit = recent.get("terrestrial") or recent.get("satellite")
            if hit:
                print(f"✓ First packet received at {hit['timestamp']}")
                return True

        time.sleep(10)  # most_recent_packet refreshes periodically

    print(f"✗ No packet received within {timeout}s")
    return False
```

To inspect actual payloads, query the packets endpoint filtered to the device (troubleshooting use only):

```python
def fetch_device_packets(api_token, org_id, device_id, since_seconds=3600):
    url = f"https://api.hubble.com/api/org/{org_id}/packets"
    headers = {"Authorization": f"Bearer {api_token}"}
    params = {
        "device_id": device_id,
        "start": int(time.time()) - since_seconds   # UTC seconds, integer
    }
    response = requests.get(url, headers=headers, params=params)
    response.raise_for_status()
    return response.json().get("packets", [])

for p in fetch_device_packets(api_token, org_id, devices[0]["device_id"]):
    print(p["device"]["payload"], p["network_type"])
```

### Error Handling

**400 Bad Request, array length mismatch**:
```python
# names/tags/install_locations must match n_devices
payload = {"n_devices": 2, "encryption": "AES-256-CTR", "names": ["only-one"]}   # ❌
payload = {"n_devices": 2, "encryption": "AES-256-CTR", "names": ["a", "b"]}     # ✓
```

**400 Bad Request, missing encryption**:
```python
# encryption is the only required field
payload = {"n_devices": 1}                                   # ❌
payload = {"n_devices": 1, "encryption": "AES-128-CTR"}      # ✓
```

**Firmware/registration mode mismatch** (packets arrive but won't decrypt): the firmware's counter source and the registration's `eid_rotation.counter_source` disagree. Re-register the device with the right mode; it can't be changed in place.

### Complete Workflow Script

```python
#!/usr/bin/env python3
"""Complete device onboarding workflow"""

import os
import time
import requests

API_TOKEN = os.getenv("HUBBLE_API_TOKEN")
ORG_ID = os.getenv("HUBBLE_ORG_ID")

def onboard_devices(names, tags_per_device, encryption="AES-128-CTR",
                    counter_source="DEVICE_UPTIME"):
    """Complete onboarding workflow for a batch of devices"""
    print(f"\n=== Onboarding {len(names)} device(s) ===\n")

    # Step 1+2: Register (Hubble generates IDs and keys)
    print("Step 1: Registering with Hubble Platform...")
    devices = register_devices(
        API_TOKEN, ORG_ID,
        encryption=encryption,
        names=names,
        tags=tags_per_device,
        eid_rotation={"counter_source": counter_source}
    )
    if not devices:
        return False

    # Step 3: Verify registration
    print("\nStep 2: Verifying registration...")
    for d in devices:
        if not verify_device_registration(API_TOKEN, ORG_ID, d["device_id"]):
            return False

    # Step 4: Flash firmware (manual step)
    print("\nStep 3: Flash firmware to each device")
    for d in devices:
        print(f"  {d['name']}: device_id={d['device_id']} key={d['key']}")
    input("  Press Enter after flashing firmware...")

    # Step 5: Wait for first packets
    print("\nStep 4: Waiting for first packets...")
    ok = all(wait_for_first_packet(API_TOKEN, ORG_ID, d["device_id"]) for d in devices)
    print("\n✓ Onboarding complete!" if ok else "\n✗ Onboarding incomplete")
    return ok

if __name__ == "__main__":
    onboard_devices(
        names=["Temperature Sensor #001", "Temperature Sensor #002"],
        tags_per_device=[
            {"location": "warehouse-a", "type": "temp"},
            {"location": "warehouse-a", "type": "temp"},
        ]
    )
```

---

## Packet Streaming Setup

### Overview

Configure efficient packet retrieval using continuation tokens. The packets endpoint is a stream: packets return in ascending order by detection time, and the token tracks your consumer's position.

### Prerequisites

- API key with `read-packets` scope
- At least one device sending packets
- Storage/database for retrieved packets

Key facts to design around:
- `start`/`end` are UTC timestamps in **integer seconds** (not ISO strings). `start` defaults to 7 days ago.
- Omit `end` to keep the stream open and poll for new packets indefinitely.
- There's no `limit` parameter; pages contain up to 1,000 packets.
- Granular packet data is retained 30 days.

### Step 1: Initial Packet Query

**Python Implementation**:
```python
import requests
import time

def fetch_packet_batch(api_token, org_id, start=None, end=None):
    """Fetch the first page of packets"""
    url = f"https://api.hubble.com/api/org/{org_id}/packets"
    headers = {"Authorization": f"Bearer {api_token}"}

    params = {}
    if start:
        params["start"] = int(start)   # UTC seconds
    if end:
        params["end"] = int(end)

    response = requests.get(url, headers=headers, params=params)
    response.raise_for_status()

    packets = response.json().get("packets", [])
    continuation_token = response.headers.get("Continuation-Token")
    return packets, continuation_token

# Example: packets from the last 24 hours up to now
now = int(time.time())
packets, token = fetch_packet_batch(
    api_token="your-token",
    org_id="your-org-id",
    start=now - 86400,
    end=now
)

print(f"Retrieved {len(packets)} packets")
```

### Step 2: Implement Continuation Token Streaming

Iterate through all pages. Once you pass a token, other query params are ignored (the token carries the query state). An **empty-string** token means you're caught up; a missing token means the bounded query is complete.

**Python Implementation**:
```python
def stream_all_packets(api_token, org_id, start=None, end=None, callback=None):
    """Stream all packets in a bounded time range using continuation tokens"""
    url = f"https://api.hubble.com/api/org/{org_id}/packets"
    headers = {"Authorization": f"Bearer {api_token}"}

    params = {}
    if start:
        params["start"] = int(start)
    if end:
        params["end"] = int(end)

    total_packets = 0
    page_count = 0

    while True:
        response = requests.get(url, headers=headers, params=params)
        response.raise_for_status()

        packets = response.json().get("packets", [])
        if callback and packets:
            callback(packets)

        total_packets += len(packets)
        page_count += 1
        print(f"  Page {page_count}: {len(packets)} packets (total: {total_packets})")

        token = response.headers.get("Continuation-Token")
        if not token:      # absent or empty string: done with this range
            break

        headers["Continuation-Token"] = token
        params = {}        # ignored once a token is set anyway

    return total_packets

# Example usage with callback
import base64

def process_packet_batch(packets):
    for packet in packets:
        payload = base64.b64decode(packet["device"]["payload"])
        save_to_database(packet)

total = stream_all_packets(
    api_token="your-token",
    org_id="your-org-id",
    start=int(time.time()) - 7 * 86400,
    end=int(time.time()),
    callback=process_packet_batch
)
print(f"\nTotal packets streamed: {total}")
```

**Open stream (continuous ingestion)**: omit `end`, persist the last non-empty token, and poll on the server's schedule:

```python
def run_open_stream(api_token, org_id, callback, saved_token=None):
    """Continuously ingest packets; resumes from a persisted token"""
    url = f"https://api.hubble.com/api/org/{org_id}/packets"
    base_headers = {"Authorization": f"Bearer {api_token}"}
    token = saved_token

    while True:
        headers = dict(base_headers)
        params = None
        if token:
            headers["Continuation-Token"] = token
        else:
            params = {"start": int(time.time()) - 3600}  # first run: last hour

        response = requests.get(url, headers=headers, params=params)
        if response.status_code == 429:
            time.sleep(int(response.headers.get("Retry-After", 60)))
            continue
        response.raise_for_status()

        packets = response.json().get("packets", [])
        if packets:
            callback(packets)

        new_token = response.headers.get("Continuation-Token", "")
        if new_token:
            token = new_token
            persist_token(token)    # survive restarts
        else:
            # Caught up. Keep the previous token and wait as suggested.
            time.sleep(int(response.headers.get("Retry-After", 30)))
```

### Step 3: Filter by Device or Tags

**Filter by single device** (troubleshooting only; single-device streams close when they reach current time, so don't build high-volume retrieval on this):

```python
params = {
    "device_id": device_id,
    "start": int(time.time()) - 86400
}
```

**Filter by platform tag** (only platform tags are queryable: `_env:production`, `_env:sandbox`; custom tags aren't supported on this endpoint):

```python
params = {
    "filter_tags": "_env:production",
    "start": int(time.time()) - 86400
}
```

To segment by custom tags, filter client-side on `packet["device"]["tags"]`, or fetch the device list (which returns full tag maps) and route packets by `packet["device"]["id"]`.

### Step 4: Decode and Process Packets

Packets are nested: payload, RSSI, and timestamps live under `packet["device"]`, GPS under `packet["location"]`.

**Python Implementation**:
```python
import base64
import struct

def decode_packet_payload(packet):
    """Decode packet payload based on your data format"""
    device = packet["device"]
    payload_binary = base64.b64decode(device["payload"])

    # Example: 2 bytes temperature (int16), 2 bytes humidity (uint16)
    if len(payload_binary) >= 4:
        temperature_raw, humidity_raw = struct.unpack(">hH", payload_binary[:4])

        return {
            "device_id": device["id"],
            "temperature_c": temperature_raw / 100.0,
            "humidity_percent": humidity_raw / 100.0,
            "timestamp": device["timestamp"],        # unix seconds (float)
            "rssi": device.get("rssi"),              # gateway-measured, TERRESTRIAL only
            "network_type": packet["network_type"],  # TERRESTRIAL | SATELLITE
            "latitude": packet.get("location", {}).get("latitude"),
            "longitude": packet.get("location", {}).get("longitude"),
        }

    return None

def process_and_store(packets):
    for packet in packets:
        decoded = decode_packet_payload(packet)
        if decoded:
            print(f"Device {decoded['device_id']}: "
                  f"{decoded['temperature_c']:.1f}°C, "
                  f"{decoded['humidity_percent']:.1f}%")
            db.insert("sensor_readings", decoded)
```

### Step 5: Run Continuous Ingestion

Prefer the open-stream pattern from Step 2 over timestamp-window polling: the continuation token guarantees you never miss or double-count packets between polls, and the `Retry-After` header tells you when to poll next. If you'd rather not poll at all, use webhooks (next workflow).

### Best Practices

- Persist the continuation token durably (database, not memory) so restarts resume cleanly.
- Honor `Retry-After` on both `200` (caught up) and `429` (rate limited) responses.
- Treat absent-vs-empty token differently: absent = bounded query finished, empty string = open stream caught up.
- Remember the 30-day retention window when backfilling.

---

## Webhook Configuration

### Overview

Set up real-time packet delivery to your HTTP endpoint via webhooks. Hubble POSTs batches of full packet objects (the same shape as the packets endpoint) and signs every request with your webhook's secret in the `HTTP-X-HUBBLE-TOKEN` header.

### Prerequisites

- API key with `write-webhooks` scope (plus `read-platform-metrics` for monitoring)
- Publicly accessible HTTPS endpoint
- Web server capable of handling POST requests

### Step 1: Register Webhook with Hubble

Register first: **Hubble generates the secret** and returns it once in the creation response. You don't supply one.

**Python Implementation**:
```python
def register_webhook(api_token, org_id, webhook_url, name, batch_size=100):
    """Register webhook endpoint with Hubble"""
    url = f"https://api.hubble.com/api/org/{org_id}/webhooks"

    headers = {
        "Authorization": f"Bearer {api_token}",
        "Content-Type": "application/json"
    }

    payload = {
        "url": webhook_url,
        "name": name,
        "max_batch_size": batch_size     # 10 to 1000, default 100
    }

    response = requests.post(url, json=payload, headers=headers)

    if response.status_code == 200:
        webhook = response.json()
        print(f"✓ Webhook registered successfully")
        print(f"  Webhook ID: {webhook['webhook_id']}")
        print(f"  URL: {webhook['url']}")
        print(f"  Secret: {webhook['secret']}")
        print(f"  WARNING: store the secret now; it's not returned again")
        return webhook
    else:
        print(f"✗ Webhook registration failed: {response.status_code}")
        print(f"  Error: {response.text}")
        return None

webhook = register_webhook(
    api_token="your-token",
    org_id="your-org-id",
    webhook_url="https://your-domain.com/webhook/hubble",
    name="Production Webhook",
    batch_size=100
)
```

**curl Alternative**:
```bash
curl -X POST "https://api.hubble.com/api/org/YOUR_ORG_ID/webhooks" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-domain.com/webhook/hubble",
    "name": "Production Webhook",
    "max_batch_size": 100
  }'
```

### Step 2: Implement Webhook Endpoint

Validate the Hubble-generated secret and process the packet batch.

**Flask Example**:
```python
from flask import Flask, request, abort
import base64
import hmac

app = Flask(__name__)
WEBHOOK_SECRET = "secret-from-registration-response"

@app.route('/webhook/hubble', methods=['POST'])
def hubble_webhook():
    # Verify request is from Hubble
    token = request.headers.get('HTTP-X-HUBBLE-TOKEN', '')
    if not hmac.compare_digest(token, WEBHOOK_SECRET):
        abort(403, "Invalid webhook token")

    # Body shape matches the packets endpoint: {"packets": [ ... ]}
    data = request.json
    packets = data.get('packets', [])

    print(f"Received {len(packets)} packets")

    for packet in packets:
        process_packet(packet)

    # Return 200 to acknowledge receipt
    return '', 200

def process_packet(packet):
    """Process a single packet (nested structure)"""
    device = packet['device']
    payload = base64.b64decode(device['payload'])
    print(f"  Device {device['id']}: {len(payload)} bytes "
          f"at {device['timestamp']} via {packet['network_type']}")
    # Store in database, trigger alerts, etc.

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**FastAPI Example**:
```python
from fastapi import FastAPI, Header, HTTPException, Request
import hmac

app = FastAPI()
WEBHOOK_SECRET = "secret-from-registration-response"

@app.post("/webhook/hubble")
async def hubble_webhook(
    request: Request,
    http_x_hubble_token: str = Header(None)
):
    if not (http_x_hubble_token and
            hmac.compare_digest(http_x_hubble_token, WEBHOOK_SECRET)):
        raise HTTPException(status_code=403, detail="Invalid token")

    data = await request.json()
    for packet in data.get('packets', []):
        await process_packet_async(packet)

    return {"status": "ok"}
```

### Step 3: Test Webhook Delivery

Send a packet from a test device (or wait for live traffic), then confirm deliveries via webhook metrics.

```python
def check_webhook_deliveries(api_token, org_id):
    """Snapshot webhook delivery metrics for the last day"""
    url = f"https://api.hubble.com/api/org/{org_id}/webhook_metrics"
    headers = {"Authorization": f"Bearer {api_token}"}
    params = {"days": 1, "time_interval": "hour"}

    response = requests.get(url, headers=headers, params=params)
    response.raise_for_status()
    data = response.json()

    print(f"Total webhook requests: {data['total_requests']}")
    print(f"Success rate: {data['success_rate'] * 100:.1f}%")   # 0-1 scale
    for bucket in data.get("buckets", []):
        print(f"  {bucket['timestamp']}: {bucket['total_requests']} requests, "
              f"{bucket['success_rate'] * 100:.0f}% ok")

check_webhook_deliveries("your-token", "your-org-id")
```

Metrics are org-wide with `days`/`time_interval` params; there's no per-webhook filter, so use distinct URLs per environment if you need separation.

### Step 4: Implement Error Handling

Handle webhook processing failures gracefully. Any non-2xx from your endpoint triggers a Hubble retry, so failed batches aren't lost, but your handler must be idempotent.

**Retry Logic on Server Side**:
```python
@app.route('/webhook/hubble', methods=['POST'])
def hubble_webhook():
    try:
        token = request.headers.get('HTTP-X-HUBBLE-TOKEN', '')
        if not hmac.compare_digest(token, WEBHOOK_SECRET):
            abort(403)

        data = request.json
        for packet in data.get('packets', []):
            try:
                process_packet(packet)
            except Exception as e:
                # Log error but continue processing other packets
                device_id = packet.get('device', {}).get('id')
                logger.error(f"Error processing packet from {device_id}: {e}")

        return '', 200

    except Exception as e:
        logger.error(f"Webhook error: {e}")
        # Return 500 to trigger Hubble retry
        return '', 500
```

**Dead Letter Queue for Failed Packets**:
```python
import redis
import json

redis_client = redis.Redis()

def process_packet(packet):
    """Process packet with DLQ fallback"""
    try:
        decode_and_store(packet)
    except Exception as e:
        redis_client.lpush('packet_dlq', json.dumps(packet))
        logger.error(f"Packet moved to DLQ: {e}")

def process_dlq():
    """Retry failed packets from DLQ"""
    while True:
        packet_json = redis_client.rpop('packet_dlq')
        if packet_json:
            packet = json.loads(packet_json)
            try:
                decode_and_store(packet)
            except Exception:
                redis_client.lpush('packet_dlq', packet_json)
                time.sleep(60)
        else:
            time.sleep(10)
```

**Idempotency tip**: dedupe on `(device.id, device.timestamp, device.sequence_number)`; retried batches redeliver the same packets.

### Step 5: Monitor Webhook Health

```python
def check_webhook_health(api_token, org_id, alert_threshold=0.95):
    """Alert when webhook delivery success rate drops"""
    url = f"https://api.hubble.com/api/org/{org_id}/webhook_metrics"
    headers = {"Authorization": f"Bearer {api_token}"}
    params = {"days": 1}

    response = requests.get(url, headers=headers, params=params)
    if response.status_code != 200:
        send_alert(f"Failed to fetch webhook metrics: {response.status_code}")
        return False

    data = response.json()
    success_rate = data.get('success_rate', 1.0)     # 0-1; defaults to 1.0 with no traffic
    total = data.get('total_requests', 0)

    print(f"Webhook Health: {total} requests, {success_rate * 100:.2f}% success")

    if total > 0 and success_rate < alert_threshold:
        send_alert(f"Webhook success rate low: {success_rate * 100:.2f}%")
        return False

    return True
```

### Managing Webhooks

```python
# List (no secrets returned)
requests.get(f"{BASE}/api/org/{org_id}/webhooks", headers=headers)

# Update: set_ prefixed fields
requests.patch(
    f"{BASE}/api/org/{org_id}/webhooks/{webhook_id}",
    headers=headers,
    json={"set_max_batch_size": 500, "set_name": "Renamed Webhook"}
)

# Delete (stops all traffic to the endpoint)
requests.delete(f"{BASE}/api/org/{org_id}/webhooks/{webhook_id}", headers=headers)
```

### Best Practices

- **Use HTTPS**: webhooks must use secure HTTPS endpoints
- **Validate tokens**: always check `HTTP-X-HUBBLE-TOKEN` with a constant-time compare
- **Return 200 quickly**: enqueue packets and process asynchronously
- **Handle retries**: implement idempotency; retried deliveries repeat packets
- **Monitor metrics**: track the org-wide success rate via `/webhook_metrics`
- **Set appropriate batch size**: larger batches mean fewer requests but larger payloads

---

## API Key Management

### Overview

Securely manage API keys including creation, scoping, rotation, and revocation.

### Step 1: Create API Key with Minimal Scopes

**Critical**: creating a key with NO scopes grants ALL scopes (admin-level access). Always pass an explicit scope list.

**Python Implementation**:
```python
import time

def create_api_key(api_token, org_id, name, scopes, expires_at_seconds=None):
    """Create new API key with specific scopes"""
    url = f"https://api.hubble.com/api/org/{org_id}/key"

    headers = {
        "Authorization": f"Bearer {api_token}",
        "Content-Type": "application/json"
    }

    payload = {"name": name, "scopes": scopes}
    if expires_at_seconds is not None:
        payload["expires_at_seconds"] = expires_at_seconds   # 0 = never expires

    response = requests.post(url, json=payload, headers=headers)

    if response.status_code == 200:
        key_data = response.json()
        print(f"✓ API key created: {key_data['key_id']}")
        print(f"  Key: {key_data['key']}")
        print(f"  WARNING: Save this key now, it won't be shown again!")
        return key_data
    else:
        print(f"✗ Key creation failed: {response.status_code}")
        return None

# Example: read-only analytics key, expires in 90 days
readonly_key = create_api_key(
    api_token="admin-token",
    org_id="your-org-id",
    name="Analytics Read-Only Key",
    scopes=["read-devices", "read-packets", "read-platform-metrics"],
    expires_at_seconds=int(time.time()) + 90 * 86400
)

# Example: webhook management key
webhook_key = create_api_key(
    api_token="admin-token",
    org_id="your-org-id",
    name="Webhook Manager",
    scopes=["read-webhooks", "write-webhooks"]
)
```

### Step 2: Store Keys Securely

Never commit keys to version control.

**Environment Variables (.env file)**:
```bash
# .env (add to .gitignore!)
HUBBLE_API_TOKEN=your-secret-key-here
HUBBLE_ORG_ID=7db20441-a04c-49ba-8089-1197b3a66a4b
```

**Load in Python**:
```python
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')
```

**AWS Secrets Manager**:
```python
import boto3
import json

def get_hubble_credentials():
    """Retrieve credentials from AWS Secrets Manager"""
    client = boto3.client('secretsmanager', region_name='us-east-1')
    response = client.get_secret_value(SecretId='hubble/api-credentials')
    secret = json.loads(response['SecretString'])

    return secret['api_token'], secret['org_id']

API_TOKEN, ORG_ID = get_hubble_credentials()
```

### Step 3: Update Keys In Place

`PATCH` can change a key's name, scopes, and expiration without minting new key material:

```python
def update_api_key(api_token, org_id, key_id, scopes=None, name=None, expires=None):
    """Adjust an existing key's metadata, scopes, or expiration"""
    url = f"https://api.hubble.com/api/org/{org_id}/key/{key_id}"
    headers = {"Authorization": f"Bearer {api_token}"}

    payload = {}
    if name is not None:
        payload["set_name"] = name
    if scopes is not None:
        payload["set_scopes"] = scopes
    if expires is not None:
        payload["set_expires_at_seconds"] = expires   # 0 removes expiration

    response = requests.patch(url, json=payload, headers=headers)
    response.raise_for_status()
    return response.json()

# Example: tighten a key to read-only
update_api_key("admin-token", "org-id", "key-id",
               scopes=["read-devices", "read-packets"])
```

Use this for scope adjustments. Full rotation (next step) is still right when the key material itself may be compromised.

### Step 4: Implement Key Rotation

Rotate keys regularly without downtime.

**Rotation Workflow**:
```python
def rotate_api_key(admin_token, org_id, key_name):
    """Rotate API key with zero downtime"""
    print(f"Rotating key: {key_name}")

    # Step 1: List current keys to get scopes
    url = f"https://api.hubble.com/api/org/{org_id}/key"
    headers = {"Authorization": f"Bearer {admin_token}"}

    response = requests.get(url, headers=headers)
    if response.status_code != 200:
        print(f"✗ Failed to list keys")
        return None

    keys = response.json()['keys']
    old_key = next((k for k in keys if k['key_name'] == key_name), None)

    if not old_key:
        print(f"✗ Key '{key_name}' not found")
        return None

    # Step 2: Create new key with the same scopes
    new_key = create_api_key(admin_token, org_id, key_name, old_key['scopes'])
    if not new_key:
        return None

    print(f"\n✓ New key created")
    print(f"  New Key: {new_key['key']}")
    print(f"\nAction required:")
    print(f"  1. Update applications with the new key")
    print(f"  2. Verify the new key works (GET /api/org/{{org_id}}/check)")
    print(f"  3. Run: revoke_api_key(..., '{old_key['key_id']}')")

    return new_key

# Example usage
rotate_api_key("admin-token", "org-id", "Production API Key")
```

Verify the new key before deleting the old one:

```python
def verify_key(new_key, org_id):
    url = f"https://api.hubble.com/api/org/{org_id}/check"
    response = requests.get(url, headers={"Authorization": f"Bearer {new_key}"})
    return response.status_code == 200 and response.json().get("org_id") == org_id
```

### Step 5: Revoke Compromised Keys

Immediately revoke keys if compromised.

**Python Implementation**:
```python
def revoke_api_key(api_token, org_id, key_id):
    """Immediately revoke an API key"""
    url = f"https://api.hubble.com/api/org/{org_id}/key/{key_id}"
    headers = {"Authorization": f"Bearer {api_token}"}

    response = requests.delete(url, headers=headers)

    if response.status_code == 200:
        print(f"✓ Key {key_id} revoked")
        return True
    else:
        print(f"✗ Revocation failed: {response.status_code}")
        return False

# Emergency revocation
revoke_api_key("admin-token", "org-id", "compromised-key-id")
```

### Step 6: Audit Keys

```python
import time

def audit_api_keys(api_token, org_id):
    """Audit all API keys: scopes and expiration"""
    url = f"https://api.hubble.com/api/org/{org_id}/key"
    headers = {"Authorization": f"Bearer {api_token}"}

    response = requests.get(url, headers=headers)
    if response.status_code != 200:
        print(f"✗ Failed to fetch keys")
        return

    keys = response.json()['keys']

    print("\n=== API Key Audit ===\n")
    for key in keys:
        print(f"Key: {key['key_name']}")
        print(f"  ID: {key['key_id']}")
        print(f"  Created: {key['created_at']}")
        expires = key.get('expires_at_seconds', 0)
        print(f"  Expires: {'never' if not expires else expires}")
        print(f"  Scopes: {', '.join(key.get('scopes', []))}")

        # Flag risky keys
        if not expires:
            print(f"  ⚠ WARNING: key never expires; consider setting an expiration")
        if len(key.get('scopes', [])) >= 16:
            print(f"  ⚠ WARNING: key has all scopes (admin-level)")

        print()

audit_api_keys("admin-token", "org-id")
```

---

## Device Batch Operations

### Overview

Efficiently update or delete multiple devices in a single API request (up to 1,000 devices per call). Batch operations are idempotent: if a `5xx` interrupts a batch, retry the whole request to converge.

### Step 1: List Devices to Update

The device list endpoint filters on platform tags and timestamps server-side. For custom tags, page through devices and filter client-side (the list returns each device's full tag map).

**Python Implementation**:
```python
def list_all_devices(api_token, org_id):
    """Page through every device via Continuation-Token"""
    url = f"https://api.hubble.com/api/org/{org_id}/devices"
    headers = {"Authorization": f"Bearer {api_token}"}
    params = {"limit": 1000}

    devices = []
    while True:
        response = requests.get(url, headers=headers, params=params)
        response.raise_for_status()
        devices.extend(response.json().get('devices', []))

        token = response.headers.get('Continuation-Token')
        if not token:
            break
        headers['Continuation-Token'] = token

    return devices

def find_devices_by_tag(api_token, org_id, tag_key, tag_value):
    """Find all devices with a specific custom tag (client-side filter)"""
    return [
        d for d in list_all_devices(api_token, org_id)
        if d.get('tags', {}).get(tag_key) == tag_value
    ]

# Example: Find all devices in warehouse-a
devices = find_devices_by_tag("token", "org-id", "location", "warehouse-a")
print(f"Found {len(devices)} devices")
```

Server-side filters worth knowing:
```python
# Devices that have never sent a packet
params = {"filter_most_recent_packet_ts": "between:0:1"}

# Devices registered in the last day (unix seconds; after inclusive, before exclusive)
params = {"filter_created_ts": f"between:{int(time.time()) - 86400}:{int(time.time())}"}
```

### Step 2: Prepare Batch Update

Updates use `set_` prefixed fields. `set_tags` **replaces** the device's tag map, so merge with existing tags client-side if you're adding.

**Python Implementation**:
```python
def prepare_batch_update(devices, new_tags=None, name_prefix=None):
    """Prepare batch update payload"""
    updates = []

    for device in devices:
        update = {"device_id": device['id']}

        # set_tags replaces; merge to preserve existing tags
        if new_tags:
            update['set_tags'] = {**device.get('tags', {}), **new_tags}

        if name_prefix:
            update['set_name'] = f"{name_prefix}{device['name']}"

        updates.append(update)

    return updates

# Example: Add deployment tag to all devices
updates = prepare_batch_update(
    devices,
    new_tags={"deployment": "phase-2", "updated_at": "2024-01-21"}
)
```

### Step 3: Execute Batch Update

Send batch update request (max 1,000 devices). The response returns the updated device objects; there's no per-item status list, so a `200` means the batch applied.

**Python Implementation**:
```python
def batch_update_devices(api_token, org_id, updates, max_retries=3):
    """Update multiple devices in a single request"""
    if len(updates) > 1000:
        print(f"⚠ {len(updates)} devices exceed the 1,000 limit. Splitting...")
        return batch_update_devices_chunked(api_token, org_id, updates)

    url = f"https://api.hubble.com/api/org/{org_id}/devices"
    headers = {
        "Authorization": f"Bearer {api_token}",
        "Content-Type": "application/json"
    }

    payload = {"updates": updates}

    for attempt in range(max_retries):
        response = requests.patch(url, json=payload, headers=headers)

        if response.status_code == 200:
            devices = response.json()['devices']
            print(f"✓ Batch update complete: {len(devices)} devices")
            return devices

        if response.status_code >= 500:
            # Updates are idempotent: retry the whole batch to converge
            wait = 2 ** attempt
            print(f"  5xx from server, retrying whole batch in {wait}s...")
            time.sleep(wait)
            continue

        print(f"✗ Batch update failed: {response.status_code} {response.text}")
        return None

    print(f"✗ Batch update failed after {max_retries} retries")
    return None

# Execute update
updated = batch_update_devices("token", "org-id", updates)
```

### Step 4: Handle Large Batches (>1,000 devices)

Split into chunks for batches exceeding 1,000 devices.

**Python Implementation**:
```python
def batch_update_devices_chunked(api_token, org_id, updates, chunk_size=1000):
    """Update devices in chunks of 1,000"""
    all_updated = []

    for i in range(0, len(updates), chunk_size):
        chunk = updates[i:i + chunk_size]
        print(f"\nProcessing chunk {i // chunk_size + 1} ({len(chunk)} devices)")

        updated = batch_update_devices(api_token, org_id, chunk)
        if updated:
            all_updated.extend(updated)

        # Rate limiting: wait between chunks
        if i + chunk_size < len(updates):
            time.sleep(2)

    return all_updated

# Example: Update 5,000 devices
large_updates = prepare_batch_update(all_devices, new_tags={"status": "active"})
results = batch_update_devices_chunked("token", "org-id", large_updates)
```

### Step 5: Batch Delete

Same shape, same limits, same idempotency. The response is an empty object on success.

```python
def batch_delete_devices(api_token, org_id, device_ids):
    """Delete up to 1,000 devices in one request (permanent)"""
    url = f"https://api.hubble.com/api/org/{org_id}/devices"
    headers = {"Authorization": f"Bearer {api_token}"}

    response = requests.delete(url, headers=headers, json={"device_ids": device_ids})

    if response.status_code == 200:
        print(f"✓ Deleted {len(device_ids)} devices")
        return True

    print(f"✗ Batch delete failed: {response.status_code} {response.text}")
    return False
```

### Step 6: Verify Updates

Confirm updates were applied correctly. `GET /devices/{device_id}` returns the device object directly.

**Python Implementation**:
```python
def verify_batch_update(api_token, org_id, device_ids, expected_tag_key, expected_tag_value):
    """Verify devices have expected tag"""
    base = f"https://api.hubble.com/api/org/{org_id}/devices"
    headers = {"Authorization": f"Bearer {api_token}"}

    verified = 0
    failed = 0

    for device_id in device_ids:
        response = requests.get(f"{base}/{device_id}", headers=headers)
        if response.status_code == 200:
            device = response.json()
            if device.get('tags', {}).get(expected_tag_key) == expected_tag_value:
                verified += 1
            else:
                failed += 1
                print(f"✗ Device {device_id} missing expected tag")

    print(f"\nVerification complete: {verified} verified, {failed} failed")
    return failed == 0

# Verify deployment tag was added
device_ids = [d['id'] for d in devices]
verify_batch_update("token", "org-id", device_ids, "deployment", "phase-2")
```

### Complete Batch Update Script

```python
#!/usr/bin/env python3
"""Complete batch device update workflow"""

def batch_update_workflow(api_token, org_id, filter_tag, new_tags):
    """Complete workflow for batch updating devices"""
    print(f"\n=== Batch Update Workflow ===\n")

    # Step 1: Find target devices (client-side custom tag filter)
    print(f"Step 1: Finding devices with tag '{filter_tag}'...")
    key, value = filter_tag.split('=')
    devices = find_devices_by_tag(api_token, org_id, key, value)
    print(f"  Found {len(devices)} devices")

    if not devices:
        print("  No devices to update")
        return

    # Step 2: Prepare updates (set_tags replaces, so we merge)
    print(f"\nStep 2: Preparing batch update...")
    updates = prepare_batch_update(devices, new_tags=new_tags)
    print(f"  Prepared {len(updates)} updates")

    # Step 3: Execute batch update
    print(f"\nStep 3: Executing batch update...")
    batch_update_devices_chunked(api_token, org_id, updates)

    # Step 4: Verify updates
    print(f"\nStep 4: Verifying updates...")
    device_ids = [d['id'] for d in devices]
    verify_key = list(new_tags.keys())[0]
    success = verify_batch_update(api_token, org_id, device_ids,
                                  verify_key, new_tags[verify_key])

    if success:
        print(f"\n✓ Batch update workflow complete!")
    else:
        print(f"\n⚠ Batch update completed with errors")

# Example usage
if __name__ == "__main__":
    batch_update_workflow(
        api_token="your-token",
        org_id="your-org-id",
        filter_tag="location=warehouse-a",
        new_tags={
            "deployment": "phase-2",
            "updated_at": "2024-01-21",
            "status": "production"
        }
    )
```

---

## Summary

These workflows cover the most common Hubble Cloud API integration scenarios:

1. **Device Onboarding**: registration with server-generated keys, encryption/EID config, firmware provisioning, connectivity testing
2. **Packet Streaming**: bounded queries and open streams with continuation tokens and Retry-After pacing
3. **Webhook Configuration**: real-time packet delivery with Hubble-generated secrets and idempotent processing
4. **API Key Management**: least-privilege creation, in-place scope updates, rotation, and auditing
5. **Device Batch Operations**: idempotent mass updates and deletes for fleet management

For additional examples and code snippets, see [examples.md](./examples.md).
For troubleshooting common issues, see [troubleshooting.md](./troubleshooting.md).
