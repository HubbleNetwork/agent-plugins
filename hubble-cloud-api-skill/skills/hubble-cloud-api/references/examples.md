# Hubble Cloud API - Code Examples

Complete, runnable code examples for common Hubble Cloud API operations. All examples include error handling and best practices.

## Table of Contents

- [Setup and Authentication](#setup-and-authentication)
- [Device Management Examples](#device-management-examples)
- [Packet Retrieval Examples](#packet-retrieval-examples)
- [Webhook Examples](#webhook-examples)
- [Metrics Examples](#metrics-examples)
- [Complete Applications](#complete-applications)
- [curl Examples](#curl-examples)

---

## Setup and Authentication

### Environment Setup

**requirements.txt**:
```
requests==2.31.0
python-dotenv==1.0.0
```

**.env file** (never commit!):
```bash
HUBBLE_API_TOKEN=your-api-key-here
HUBBLE_ORG_ID=7db20441-a04c-49ba-8089-1197b3a66a4b
```

### Basic Authentication Example

```python
#!/usr/bin/env python3
"""Basic Hubble API authentication example"""

import os
import requests
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')
BASE_URL = "https://api.hubble.com"

def make_hubble_request(method, endpoint, **kwargs):
    """Make authenticated request to Hubble API"""
    url = f"{BASE_URL}{endpoint}"

    headers = kwargs.pop('headers', {})
    headers['Authorization'] = f"Bearer {API_TOKEN}"

    response = requests.request(method, url, headers=headers, **kwargs)

    # Handle common errors (all errors share {code, description, name})
    if response.status_code == 401:
        raise Exception("Authentication failed - check API token")
    elif response.status_code == 403:
        raise Exception("Forbidden - key lacks the required scope")
    elif response.status_code == 429:
        retry_after = response.headers.get('Retry-After', 60)
        raise Exception(f"Rate limited - retry after {retry_after}s")

    response.raise_for_status()
    return response

# Test authentication
try:
    response = make_hubble_request('GET', f'/api/org/{ORG_ID}/check')
    print("✓ Authentication successful")
    print(f"Validated for org: {response.json()['org_id']}")
except Exception as e:
    print(f"✗ Authentication failed: {e}")
```

---

## Device Management Examples

### Example 1: Register Devices

The API generates device IDs and encryption keys for you. You don't upload keys; you capture the generated `key` from the response (it can't be retrieved later).

```python
#!/usr/bin/env python3
"""Register new devices with Hubble Network"""

import os
import base64
import requests
from dotenv import load_dotenv

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

def register_devices(names, encryption="AES-256-CTR", tags=None, counter_source=None):
    """Register one or more devices. `encryption` is required:
    AES-256-CTR (32-byte key), AES-128-CTR (16-byte key),
    AES-128-EAX (16-byte key, IN100 protocol), or NONE."""
    url = f"https://api.hubble.com/api/v2/org/{ORG_ID}/devices"
    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json"
    }

    payload = {
        "n_devices": len(names),
        "encryption": encryption,
        "names": names
    }

    # Optional per-device tag maps; length must match n_devices
    if tags:
        payload["tags"] = tags

    # DEVICE_UPTIME enables timeless encryption for devices without a
    # reliable clock. Default is UNIX_TIME. Must match the firmware's mode.
    if counter_source:
        payload["eid_rotation"] = {"counter_source": counter_source}

    response = requests.post(url, json=payload, headers=headers)

    if response.status_code == 200:
        devices = response.json()['devices']
        for device in devices:
            print(f"✓ Device registered: {device['device_id']}")
            print(f"  Name: {device['name']}")
            print(f"  Tags: {device.get('tags', {})}")

            # The key is returned ONCE. Save it for firmware provisioning
            # (in production, use secure storage, never plain files).
            key_b64 = device.get('key')
            if key_b64:
                key_binary = base64.b64decode(key_b64)
                filename = f"device_{device['device_id']}_key.bin"
                with open(filename, 'wb') as f:
                    f.write(key_binary)
                print(f"  Key saved to: {filename}")

        return devices
    else:
        print(f"✗ Registration failed: {response.status_code}")
        print(f"  Error: {response.text}")
        return None

# Example usage
if __name__ == "__main__":
    devices = register_devices(
        names=["Temperature Sensor #001", "Temperature Sensor #002"],
        encryption="AES-256-CTR",
        tags=[
            {"location": "warehouse-a", "sensor_type": "temperature"},
            {"location": "warehouse-b", "sensor_type": "temperature"}
        ],
        counter_source="DEVICE_UPTIME"  # no RTC required
    )
```

Tip: pass `?key_format=hex` on the URL to receive keys as lowercase hex instead of Base64.

### Example 2: List and Filter Devices

```python
#!/usr/bin/env python3
"""List and filter devices with continuation-token pagination"""

import time
import requests
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

def list_devices(filter_tags=None, created_between=None,
                 most_recent_packet_between=None, sort_field=None,
                 sort_ascending=True, limit=250):
    """List devices with optional filters.

    created_between / most_recent_packet_between: (after_ts, before_ts)
    tuples in unix seconds; after is inclusive, before is exclusive.
    """
    url = f"https://api.hubble.com/api/org/{ORG_ID}/devices"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}

    params = {"limit": limit}
    if filter_tags:
        params['filter_tags'] = filter_tags  # e.g. "_env:production"
    if created_between:
        params['filter_created_ts'] = f"between:{created_between[0]}:{created_between[1]}"
    if most_recent_packet_between:
        params['filter_most_recent_packet_ts'] = (
            f"between:{most_recent_packet_between[0]}:{most_recent_packet_between[1]}"
        )
    if sort_field:
        params['sort_field'] = sort_field  # created_ts | most_recent_packet_ts
        params['sort_ascending'] = sort_ascending

    all_devices = []

    while True:
        response = requests.get(url, headers=headers, params=params)

        if response.status_code != 200:
            print(f"✗ Failed to list devices: {response.status_code}")
            break

        devices = response.json().get('devices', [])
        all_devices.extend(devices)

        for device in devices:
            recent = device.get('most_recent_packet') or {}
            terrestrial = recent.get('terrestrial') or {}
            print(f"\n  Device: {device['name']}")
            print(f"    ID: {device['id']}")
            print(f"    Created: {device['created_ts']}")
            print(f"    Tags: {device.get('tags', {})}")
            if terrestrial.get('timestamp'):
                print(f"    Last terrestrial packet: {terrestrial['timestamp']}")

        # Continuation-Token header pagination
        token = response.headers.get('Continuation-Token')
        if not token:
            break
        headers['Continuation-Token'] = token
        params = {}  # params are ignored once a token is supplied

    print(f"\nFound {len(all_devices)} devices")
    return all_devices

# Example usage
if __name__ == "__main__":
    now = int(time.time())

    # List all devices
    all_devices = list_devices()

    # Production devices only (platform tag)
    prod_devices = list_devices(filter_tags="_env:production")

    # Devices registered in the last 24 hours
    new_devices = list_devices(created_between=(now - 86400, now))

    # Devices that have never sent a packet
    unused_devices = list_devices(most_recent_packet_between=(0, 1))
```

### Example 3: Batch Update Devices

Updates use `set_` fields. Note `set_tags` replaces the device's tags with the map you send, so merge with existing tags client-side if you want to add.

```python
#!/usr/bin/env python3
"""Batch update multiple devices"""

import requests
import time
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

def batch_update_devices(device_updates):
    """Update multiple devices (max 1000 per request).

    Each update: {"device_id": ..., "set_name": ..., "set_tags": {...},
    "set_install_location": {"lat": ..., "long": ...}}
    Updates are idempotent: if a batch fails with a 5xx, retry the whole
    request to converge.
    """
    url = f"https://api.hubble.com/api/org/{ORG_ID}/devices"
    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json"
    }

    chunk_size = 1000
    updated_devices = []

    for i in range(0, len(device_updates), chunk_size):
        chunk = device_updates[i:i + chunk_size]
        print(f"Processing batch {i // chunk_size + 1} ({len(chunk)} devices)...")

        payload = {"updates": chunk}

        for attempt in range(3):
            response = requests.patch(url, json=payload, headers=headers)
            if response.status_code < 500:
                break
            # 5xx: some updates may have applied; safe to retry the batch
            time.sleep(2 ** attempt)

        if response.status_code == 200:
            devices = response.json()['devices']
            updated_devices.extend(devices)
            print(f"  ✓ Updated {len(devices)} devices")
        else:
            print(f"  ✗ Batch failed: {response.status_code} - {response.text}")

        # Friendly pacing between batches
        if i + chunk_size < len(device_updates):
            time.sleep(1)

    return updated_devices

# Example usage
if __name__ == "__main__":
    # Get production devices to update
    response = requests.get(
        f"https://api.hubble.com/api/org/{ORG_ID}/devices",
        headers={"Authorization": f"Bearer {API_TOKEN}"},
        params={"filter_tags": "_env:production"}
    )

    devices = response.json()['devices']

    # Prepare updates: set_tags REPLACES tags, so merge with existing
    updates = [
        {
            "device_id": device['id'],
            "set_tags": {
                **device.get('tags', {}),
                "deployment": "phase-2"
            }
        }
        for device in devices
    ]

    print(f"Updating {len(updates)} devices...")
    results = batch_update_devices(updates)
```

To batch delete instead, send `DELETE /api/org/{org_id}/devices` with `{"device_ids": [...]}` (up to 1,000; response is an empty object on success).

---

## Packet Retrieval Examples

### Example 4: Stream Packets with Continuation Tokens

The packets endpoint is a data stream. Time bounds are unix **seconds** (integers), packets return oldest-first, and the `Continuation-Token` header carries your position. Once you pass a token, query params are ignored.

```python
#!/usr/bin/env python3
"""Stream all packets using continuation tokens"""

import requests
import time
from dotenv import load_dotenv
import os
import base64

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

def stream_packets(start, end=None, device_id=None, callback=None):
    """Fetch all packets in a BOUNDED range of unix-second timestamps.

    start defaults server-side to 7 days ago if None.
    end defaults to now, which keeps this a bounded fetch: it terminates
    when the range is consumed. For an OPEN live stream (no end), don't
    use this function; an empty Continuation-Token there means "caught
    up, poll again", not "done". See Example 6 (PacketMonitor).
    Granular packet data is available up to 30 days back.
    """
    url = f"https://api.hubble.com/api/org/{ORG_ID}/packets"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}

    if end is None:
        end = int(time.time())

    params = {'end': int(end)}
    if start is not None:
        params['start'] = int(start)
    if device_id:
        # Troubleshooting only; not for high-volume retrieval
        params['device_id'] = device_id

    total_packets = 0
    page_count = 0

    while True:
        response = requests.get(url, headers=headers, params=params)

        if response.status_code == 429:
            wait = int(response.headers.get('Retry-After', 30))
            print(f"  Rate limited, waiting {wait}s...")
            time.sleep(wait)
            continue

        if response.status_code != 200:
            print(f"✗ Error: {response.status_code} - {response.text}")
            break

        data = response.json()
        packets = data.get('packets', [])

        # Process packets
        if callback and packets:
            callback(packets)

        total_packets += len(packets)
        page_count += 1

        print(f"  Page {page_count}: {len(packets)} packets (total: {total_packets})")

        # Bounded range: an absent or empty token means fully consumed.
        # (Only valid because this function always sets 'end'.)
        continuation_token = response.headers.get('Continuation-Token')
        if not continuation_token:
            print(f"\n✓ Streaming complete: {total_packets} packets")
            break

        # Set up next request; params are ignored once a token is set
        headers['Continuation-Token'] = continuation_token
        params = {}

    return total_packets

def process_packet_batch(packets):
    """Process a batch of packets"""
    for packet in packets:
        # Extract info from nested structure
        device_id = packet['device']['id']
        device_name = packet['device'].get('name', 'Unknown')
        payload_b64 = packet['device']['payload']

        # Decode Base64 payload
        try:
            payload = base64.b64decode(payload_b64)
            print(f"    Device {device_name} ({device_id[:8]}...): {len(payload)} bytes")

            # Your processing logic here
            # e.g., parse payload, save to database, trigger alerts

        except Exception as e:
            print(f"    ✗ Error processing packet: {e}")

# Example usage
if __name__ == "__main__":
    # Stream packets from last 24 hours
    now = int(time.time())
    start = now - 86400

    print(f"Streaming packets from the last 24 hours\n")

    total = stream_packets(
        start=start,
        end=now,
        callback=process_packet_batch
    )
```

### Example 5: Decode Temperature/Humidity Sensor Data

```python
#!/usr/bin/env python3
"""Decode sensor packet payloads"""

import base64
import struct
import requests
import time
from datetime import datetime, timezone
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

def decode_sensor_payload(payload_b64):
    """Decode temperature/humidity sensor payload"""
    # Decode from Base64
    payload = base64.b64decode(payload_b64)

    if len(payload) < 4:
        return None

    # Parse binary data (example format)
    # Bytes 0-1: Temperature (int16, big-endian, in centidegrees C)
    # Bytes 2-3: Humidity (uint16, big-endian, in centipercent)
    temperature_raw, humidity_raw = struct.unpack('>hH', payload[:4])

    # Convert to actual values
    temperature_c = temperature_raw / 100.0
    humidity_percent = humidity_raw / 100.0

    return {
        'temperature_c': temperature_c,
        'temperature_f': temperature_c * 9/5 + 32,
        'humidity_percent': humidity_percent
    }

def fetch_and_decode_packets(device_id, hours=1):
    """Fetch recent packets for one device and decode sensor data"""
    url = f"https://api.hubble.com/api/org/{ORG_ID}/packets"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}

    now = int(time.time())
    params = {
        "device_id": device_id,
        "start": now - hours * 3600,
        "end": now
    }

    response = requests.get(url, headers=headers, params=params)

    if response.status_code != 200:
        print(f"✗ Failed to fetch packets: {response.status_code}")
        return []

    packets = response.json().get('packets', [])
    decoded_data = []

    for packet in packets:
        # Payload and RSSI live under packet['device']
        sensor_data = decode_sensor_payload(packet['device']['payload'])

        if sensor_data:
            ts = packet['device']['timestamp']  # unix seconds (float)
            when = datetime.fromtimestamp(ts, tz=timezone.utc)
            rssi = packet['device'].get('rssi')

            decoded_data.append({
                'timestamp': ts,
                'device_id': packet['device']['id'],
                'rssi': rssi,
                'network_type': packet.get('network_type'),
                **sensor_data
            })

            print(f"{when.isoformat()}: "
                  f"{sensor_data['temperature_c']:.1f}°C / "
                  f"{sensor_data['temperature_f']:.1f}°F, "
                  f"{sensor_data['humidity_percent']:.1f}% RH "
                  f"(RSSI: {rssi})")

    return decoded_data

# Example usage
if __name__ == "__main__":
    DEVICE_ID = "your-device-id"

    print(f"Fetching packets for device {DEVICE_ID}...\n")
    data = fetch_and_decode_packets(DEVICE_ID, hours=24)

    if data:
        # Calculate statistics
        temps = [d['temperature_c'] for d in data]
        humidities = [d['humidity_percent'] for d in data]

        print(f"\nStatistics ({len(data)} readings):")
        print(f"  Temperature: {min(temps):.1f}°C to {max(temps):.1f}°C "
              f"(avg: {sum(temps)/len(temps):.1f}°C)")
        print(f"  Humidity: {min(humidities):.1f}% to {max(humidities):.1f}% "
              f"(avg: {sum(humidities)/len(humidities):.1f}%)")
```

### Example 6: Real-Time Packet Monitoring (Open Stream)

The idiomatic real-time pattern: open the stream once (no `end`), then keep polling with the continuation token. An empty-string token means you're caught up; keep the last non-empty token and honor `Retry-After` before the next poll.

```python
#!/usr/bin/env python3
"""
Real-time packet monitoring with an open continuation-token stream.
No client-side dedup needed: the token tracks your position.
"""

import requests
import time
from datetime import datetime, timezone
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')
BASE_URL = "https://api.hubble.com"

class PacketMonitor:
    def __init__(self, org_id, api_token):
        self.org_id = org_id
        self.api_token = api_token
        self.token = None
        # Fixed once so a caught-up first poll can't advance the window
        # and skip packets that arrive between polls.
        self.start_ts = int(time.time())
        self.total_seen = 0

    def extract_packet_info(self, packet):
        """Extract info from nested packet structure"""
        loc = packet.get('location') or {}
        return {
            'device_id': packet['device']['id'],
            'device_name': packet['device'].get('name', 'Unknown'),
            'rssi': packet['device'].get('rssi'),
            'sequence': packet['device'].get('sequence_number'),
            'payload': packet['device'].get('payload'),
            'network_type': packet.get('network_type'),
            'latitude': loc.get('latitude'),
            'longitude': loc.get('longitude'),
            'timestamp': datetime.fromtimestamp(
                packet['device']['timestamp'], tz=timezone.utc
            ) if packet['device'].get('timestamp') else None
        }

    def poll_once(self):
        """Fetch the next page of the stream. Returns suggested wait (s)."""
        url = f"{BASE_URL}/api/org/{self.org_id}/packets"
        headers = {"Authorization": f"Bearer {self.api_token}"}
        params = None

        if self.token:
            headers['Continuation-Token'] = self.token
        else:
            # Initial request: open stream (omit end) from a fixed start
            params = {"start": self.start_ts}

        response = requests.get(url, headers=headers, params=params)
        retry_after = int(response.headers.get('Retry-After', 3))

        if response.status_code == 429:
            return retry_after

        response.raise_for_status()

        # Keep the last non-empty token; empty string means caught up
        new_token = response.headers.get('Continuation-Token')
        if new_token:
            self.token = new_token

        packets = response.json().get('packets', [])
        for packet in packets:
            self.total_seen += 1
            info = self.extract_packet_info(packet)
            print(f"📦 New {info['network_type']} packet from "
                  f"{info['device_name']} ({info['device_id'][:8]}...)")
            print(f"   Sequence: {info['sequence']}, RSSI: {info['rssi']} dBm")
            if info['latitude'] and info['longitude']:
                print(f"   Location: ({info['latitude']:.5f}, {info['longitude']:.5f})")
            print(f"   Time: {info['timestamp']}\n")

        # If a full page came back, poll again immediately
        return 0 if len(packets) >= 1000 else retry_after

    def start_monitoring(self):
        """Start real-time monitoring loop"""
        print("Starting Hubble packet monitor...")
        print(f"Organization: {self.org_id}\n")

        try:
            while True:
                try:
                    wait = self.poll_once()
                except requests.exceptions.RequestException as e:
                    print(f"❌ API Error: {e}")
                    wait = 10

                if wait:
                    time.sleep(wait)

        except KeyboardInterrupt:
            print("\n\n⏹️  Monitoring stopped")
            print(f"Total packets seen: {self.total_seen}")

# Example usage
if __name__ == "__main__":
    monitor = PacketMonitor(ORG_ID, API_TOKEN)
    monitor.start_monitoring()
```

**Key Features**:
- ✅ Correct nested packet structure (`packet.device.id`, `packet.device.rssi`)
- ✅ Open stream: no `end` param, position tracked by the continuation token
- ✅ Honors `Retry-After` on both `200` (caught up) and `429` (rate limited)
- ✅ No client-side dedup required
- ✅ Proper error handling and graceful shutdown

### Example 7: Extract and Visualize Packet Data

```javascript
// JavaScript/Node.js example showing packet structure
const axios = require('axios');

const API_TOKEN = process.env.HUBBLE_API_TOKEN;
const ORG_ID = process.env.HUBBLE_ORG_ID;
const BASE_URL = 'https://api.hubble.com';

/**
 * Extract device information from packet
 * Note: Device info is nested inside packet.device object
 */
function extractDeviceInfo(packet) {
  return {
    // Device fields are in packet.device
    id: packet.device.id,
    name: packet.device.name,
    rssi: packet.device.rssi,
    sequence: packet.device.sequence_number,
    payload: packet.device.payload,

    // Location fields are in packet.location
    location: packet.location ? {
      lat: packet.location.latitude,
      lng: packet.location.longitude,
      altitude: packet.location.altitude,
      timestamp: new Date(packet.location.timestamp * 1000) // Convert Unix seconds to JS Date
    } : null,

    // Top-level field: "TERRESTRIAL" or "SATELLITE"
    networkType: packet.network_type
  };
}

/**
 * Fetch recent packets with proper structure handling
 */
async function fetchRecentPackets(minutes = 60) {
  const nowSec = Math.floor(Date.now() / 1000);

  const response = await axios.get(
    `${BASE_URL}/api/org/${ORG_ID}/packets`,
    {
      headers: { 'Authorization': `Bearer ${API_TOKEN}` },
      params: {
        start: nowSec - minutes * 60,  // unix SECONDS, not ISO strings
        end: nowSec
      }
    }
  );

  return response.data.packets.map(extractDeviceInfo);
}

/**
 * Group packets by device
 */
function groupByDevice(packets) {
  const grouped = {};

  for (const packet of packets) {
    if (!grouped[packet.id]) {
      grouped[packet.id] = {
        device_id: packet.id,
        device_name: packet.name,
        packets: []
      };
    }
    grouped[packet.id].packets.push(packet);
  }

  return Object.values(grouped);
}

// Example usage
async function main() {
  console.log('Fetching packets from last hour...\n');

  const packets = await fetchRecentPackets(60);
  console.log(`Found ${packets.length} packets\n`);

  const byDevice = groupByDevice(packets);

  for (const device of byDevice) {
    console.log(`Device: ${device.device_name} (${device.device_id.substring(0, 8)}...)`);
    console.log(`  Packets: ${device.packets.length}`);
    console.log(`  Avg RSSI: ${
      (device.packets.reduce((sum, p) => sum + p.rssi, 0) / device.packets.length).toFixed(1)
    } dBm`);
    console.log();
  }
}

main().catch(console.error);
```

---

## Webhook Examples

### Example 8: Flask Webhook Server

Webhook deliveries carry the same nested packet objects as the packets endpoint, wrapped in `{"packets": [...]}`. Validate the `HTTP-X-HUBBLE-TOKEN` header against the secret Hubble generated when you created the webhook.

```python
#!/usr/bin/env python3
"""Flask webhook server for receiving Hubble packets"""

from flask import Flask, request, abort
import base64
import struct
from datetime import datetime, timezone
from dotenv import load_dotenv
import os

load_dotenv()

app = Flask(__name__)
# The secret Hubble generated at webhook creation (see Example 9)
WEBHOOK_SECRET = os.getenv('WEBHOOK_SECRET')

# In production, use database
packet_log = []

@app.route('/webhook/hubble', methods=['POST'])
def hubble_webhook():
    """Receive packet batches from Hubble"""
    # Validate token
    token = request.headers.get('HTTP-X-HUBBLE-TOKEN')
    if not WEBHOOK_SECRET or token != WEBHOOK_SECRET:
        print("✗ Invalid webhook token received")
        abort(403, "Invalid token")

    # Parse packet data: {"packets": [<nested packet objects>]}
    data = request.json
    packets = data.get('packets', [])

    print(f"\n[{datetime.now(timezone.utc).isoformat()}] Received {len(packets)} packets")

    # Process each packet
    for packet in packets:
        try:
            process_packet(packet)
        except Exception as e:
            device_id = packet.get('device', {}).get('id', 'unknown')
            print(f"  ✗ Error processing packet from {device_id}: {e}")

    # Acknowledge receipt (non-2xx triggers automatic retry)
    return '', 200

def process_packet(packet):
    """Process a single packet (same nested shape as the packets endpoint)"""
    device_id = packet['device']['id']
    payload_b64 = packet['device']['payload']
    rssi = packet['device'].get('rssi')
    timestamp = packet['device']['timestamp']  # unix seconds

    # Decode payload
    payload = base64.b64decode(payload_b64)

    # Example: Decode temperature/humidity
    if len(payload) >= 4:
        temp_raw, humid_raw = struct.unpack('>hH', payload[:4])
        temp_c = temp_raw / 100.0
        humid_pct = humid_raw / 100.0

        print(f"  Device {device_id[:8]}...: "
              f"{temp_c:.1f}°C, {humid_pct:.1f}% RH "
              f"(RSSI: {rssi}, {packet.get('network_type')})")

        # Store (in production, save to database)
        packet_log.append({
            'timestamp': timestamp,
            'device_id': device_id,
            'sequence_number': packet['device'].get('sequence_number'),
            'temperature_c': temp_c,
            'humidity_percent': humid_pct,
            'rssi': rssi
        })

@app.route('/stats', methods=['GET'])
def stats():
    """View packet statistics"""
    if not packet_log:
        return {"message": "No packets received yet"}, 200

    return {
        "total_packets": len(packet_log),
        "first_packet": packet_log[0]['timestamp'],
        "last_packet": packet_log[-1]['timestamp'],
        "devices": len(set(p['device_id'] for p in packet_log))
    }, 200

if __name__ == '__main__':
    print("Starting webhook server...")
    print("Webhook URL: http://localhost:5000/webhook/hubble")
    print("Stats URL: http://localhost:5000/stats\n")

    app.run(host='0.0.0.0', port=5000, debug=True)
```

### Example 9: Register Webhook

You don't supply the secret. Hubble generates it and returns it once in the creation response; store it for validating deliveries.

```python
#!/usr/bin/env python3
"""Register webhook with Hubble"""

import requests
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')
WEBHOOK_URL = os.getenv('WEBHOOK_URL', 'https://your-domain.com/webhook/hubble')

def register_webhook(url, name="Production Webhook", batch_size=100):
    """Register webhook endpoint (max_batch_size: 10-1000, default 100)"""
    api_url = f"https://api.hubble.com/api/org/{ORG_ID}/webhooks"

    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json"
    }

    payload = {
        "url": url,
        "name": name,
        "max_batch_size": batch_size
    }

    response = requests.post(api_url, json=payload, headers=headers)

    if response.status_code == 200:
        webhook = response.json()
        print("✓ Webhook registered successfully")
        print(f"  Webhook ID: {webhook['webhook_id']}")
        print(f"  URL: {webhook['url']}")
        print(f"  Batch Size: {webhook['max_batch_size']}")

        # The generated secret is shown ONCE. Store it securely; your
        # receiver validates HTTP-X-HUBBLE-TOKEN against it.
        print(f"  Secret (save now, shown once): {webhook['secret']}")
        return webhook
    else:
        print(f"✗ Registration failed: {response.status_code}")
        print(f"  Error: {response.text}")
        return None

def list_webhooks():
    """List all webhooks (no secrets or delivery stats; use webhook_metrics
    for delivery health)"""
    url = f"https://api.hubble.com/api/org/{ORG_ID}/webhooks"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}

    response = requests.get(url, headers=headers)

    if response.status_code == 200:
        webhooks = response.json()['webhooks']
        print(f"\nRegistered webhooks: {len(webhooks)}")

        for webhook in webhooks:
            print(f"\n  {webhook.get('name')}")
            print(f"    ID: {webhook['webhook_id']}")
            print(f"    URL: {webhook['url']}")
            print(f"    Max batch size: {webhook.get('max_batch_size')}")

        return webhooks
    else:
        print(f"✗ Failed to list webhooks: {response.status_code}")
        return []

# Example usage
if __name__ == "__main__":
    # Register new webhook
    webhook = register_webhook(
        url=WEBHOOK_URL,
        batch_size=500
    )

    # List all webhooks
    list_webhooks()
```

To update later, PATCH `/api/org/{org_id}/webhooks/{webhook_id}` with `set_url`, `set_name`, or `set_max_batch_size`.

---

## Metrics Examples

### Example 10: Monitor API and Webhook Health

All metrics endpoints take `days` (1-365, default 1) and `time_interval` (`hour`/`day`/`month`, auto-selected from `days`). `success_rate` is a 0-1 fraction. The newest bucket is partial.

```python
#!/usr/bin/env python3
"""Monitor API and webhook metrics"""

import requests
from datetime import datetime, timezone
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

def get_api_metrics(days=7):
    """Get API request metrics"""
    url = f"https://api.hubble.com/api/org/{ORG_ID}/api_metrics"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}
    params = {"days": days, "time_interval": "day"}

    response = requests.get(url, headers=headers, params=params)

    if response.status_code == 200:
        data = response.json()

        print(f"\nAPI Metrics (last {days} days):")
        print(f"  Total Requests: {data.get('total_requests', 0):,}")
        print(f"  Success Rate: {data.get('success_rate', 1.0) * 100:.1f}%")
        print(f"  Buckets: {len(data.get('buckets', []))}")

        return data
    else:
        print(f"✗ Failed to fetch API metrics: {response.status_code}")
        return None

def get_webhook_metrics(days=7):
    """Get webhook delivery metrics"""
    url = f"https://api.hubble.com/api/org/{ORG_ID}/webhook_metrics"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}
    params = {"days": days, "time_interval": "day"}

    response = requests.get(url, headers=headers, params=params)

    if response.status_code == 200:
        data = response.json()
        success_rate = data.get('success_rate', 1.0)

        print(f"\nWebhook Metrics (last {days} days):")
        print(f"  Total Requests: {data.get('total_requests', 0):,}")
        print(f"  Success Rate: {success_rate * 100:.1f}%")

        if success_rate < 0.95:
            print("  ⚠ WARNING: Success rate below 95%")

        return data
    else:
        print(f"✗ Failed to fetch webhook metrics: {response.status_code}")
        return None

def get_packet_metrics(days=7):
    """Get packet volume metrics"""
    url = f"https://api.hubble.com/api/org/{ORG_ID}/packet_metrics"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}
    params = {"days": days, "time_interval": "day"}

    response = requests.get(url, headers=headers, params=params)

    if response.status_code == 200:
        data = response.json()

        print(f"\nPacket Metrics (last {days} days):")
        print(f"  Total Packets: {data.get('total_packets', 0):,}")
        for bucket in data.get('buckets', []):
            print(f"    {bucket['timestamp']}: {bucket['total_packets']:,} packets")

        return data
    else:
        print(f"✗ Failed to fetch packet metrics: {response.status_code}")
        return None

def get_device_metrics(days=7):
    """Get device fleet metrics"""
    url = f"https://api.hubble.com/api/org/{ORG_ID}/device_metrics"
    headers = {"Authorization": f"Bearer {API_TOKEN}"}
    params = {"days": days, "time_interval": "day"}

    response = requests.get(url, headers=headers, params=params)

    if response.status_code == 200:
        data = response.json()

        print(f"\nDevice Metrics (last {days} days):")
        print(f"  Registered: {data.get('total_registered_devices', 0):,.0f}")
        print(f"  Active: {data.get('total_active_devices', 0):,.0f}")
        print(f"  Never active: {data.get('total_never_active_devices', 0):,.0f}")

        return data
    else:
        print(f"✗ Failed to fetch device metrics: {response.status_code}")
        return None

# Example usage
if __name__ == "__main__":
    print("=== Hubble Platform Health Report ===")
    print(f"Generated: {datetime.now(timezone.utc).isoformat()}")

    # Fetch all metrics
    api_metrics = get_api_metrics(days=7)
    webhook_metrics = get_webhook_metrics(days=7)
    packet_metrics = get_packet_metrics(days=7)
    device_metrics = get_device_metrics(days=7)

    print("\n✓ Health check complete")
```

---

## Complete Applications

### Example 11: Complete Device Onboarding Script

```python
#!/usr/bin/env python3
"""Complete device onboarding automation.

Hubble generates device IDs and keys at registration; you save the key
for firmware provisioning and wait for the first packet.
"""

import os
import base64
import requests
import time
from dotenv import load_dotenv

load_dotenv()

API_TOKEN = os.getenv('HUBBLE_API_TOKEN')
ORG_ID = os.getenv('HUBBLE_ORG_ID')

class DeviceOnboarder:
    def __init__(self, api_token, org_id):
        self.api_token = api_token
        self.org_id = org_id
        self.base_url = "https://api.hubble.com"
        self.headers = {"Authorization": f"Bearer {api_token}"}

    def register_device(self, name, encryption="AES-256-CTR",
                        tags=None, counter_source="UNIX_TIME"):
        """Register one device; Hubble generates the ID and key"""
        url = f"{self.base_url}/api/v2/org/{self.org_id}/devices"

        payload = {
            "n_devices": 1,
            "encryption": encryption,
            "names": [name],
            "eid_rotation": {"counter_source": counter_source}
        }
        if tags:
            payload["tags"] = [tags]

        response = requests.post(url, json=payload, headers={
            **self.headers, "Content-Type": "application/json"
        })
        response.raise_for_status()

        return response.json()['devices'][0]

    def verify_registration(self, device_id):
        """Verify device exists via GET by ID"""
        url = f"{self.base_url}/api/org/{self.org_id}/devices/{device_id}"
        response = requests.get(url, headers=self.headers)
        return response.status_code == 200

    def wait_for_first_packet(self, device_id, timeout=300):
        """Wait for device's first packet"""
        url = f"{self.base_url}/api/org/{self.org_id}/packets"
        params = {"device_id": device_id, "start": int(time.time()) - 3600}

        start_time = time.time()

        while time.time() - start_time < timeout:
            response = requests.get(url, headers=self.headers, params=params)

            if response.status_code == 200:
                packets = response.json().get('packets', [])
                if packets:
                    return packets[0]

            time.sleep(10)

        return None

    def onboard_device(self, device_name, tags=None):
        """Complete onboarding workflow"""
        print(f"\n=== Onboarding: {device_name} ===\n")

        # Step 1: Register device (Hubble generates ID + key)
        print("Step 1: Registering device...")
        device = self.register_device(device_name, tags=tags)
        print(f"  Device ID: {device['device_id']}")

        # Step 2: Save the generated key (shown once, never again)
        print("\nStep 2: Saving credentials...")
        key_binary = base64.b64decode(device['key'])
        filename = f"device_{device['device_id']}_key.bin"
        with open(filename, 'wb') as f:
            f.write(key_binary)
        print(f"  Key saved to: {filename}")

        # Step 3: Verify
        print("\nStep 3: Verifying registration...")
        if self.verify_registration(device['device_id']):
            print("  ✓ Device verified")
        else:
            print("  ✗ Verification failed")
            return False

        # Step 4: Wait for packet (optional)
        print("\nStep 4: Waiting for first packet (5 min timeout)...")
        print("  (Flash firmware with the saved key and send a test packet now)")

        packet = self.wait_for_first_packet(device['device_id'], timeout=300)
        if packet:
            print("  ✓ First packet received!")
            print(f"    RSSI: {packet['device'].get('rssi')}")
            print(f"    Network: {packet.get('network_type')}")
            print(f"    Detected at: {packet['device']['timestamp']}")
        else:
            print("  ⚠ No packet received (skipping)")

        print(f"\n✓ Onboarding complete for {device_name}!")
        return True

# Example usage
if __name__ == "__main__":
    onboarder = DeviceOnboarder(API_TOKEN, ORG_ID)

    # Onboard multiple devices
    devices = [
        ("Temperature Sensor #001", {"location": "warehouse-a", "type": "temp"}),
        ("Temperature Sensor #002", {"location": "warehouse-b", "type": "temp"}),
        ("Humidity Sensor #001", {"location": "warehouse-a", "type": "humid"})
    ]

    for name, tags in devices:
        try:
            onboarder.onboard_device(name, tags)
            time.sleep(2)  # Friendly pacing
        except Exception as e:
            print(f"✗ Onboarding failed: {e}")
```

Tip: for scripted onboarding and local BLE verification in one tool, the [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) SDK wraps registration, packet retrieval, and local decryption (`pip install pyhubblenetwork`).

---

## curl Examples

### Quick Testing with curl

**Register Devices** (Hubble generates the ID and key; capture the response):
```bash
curl -X POST "https://api.hubble.com/api/v2/org/YOUR_ORG_ID/devices" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "n_devices": 1,
    "encryption": "AES-256-CTR",
    "names": ["Test Sensor"],
    "tags": [{"location": "lab"}]
  }'
```

**List Devices**:
```bash
curl -X GET "https://api.hubble.com/api/org/YOUR_ORG_ID/devices?filter_tags=_env:production&limit=250" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Get Packets** (start/end are unix seconds):
```bash
curl -X GET "https://api.hubble.com/api/org/YOUR_ORG_ID/packets?start=1704067200&end=1704153600" \
  -H "Authorization: Bearer YOUR_TOKEN" -i
# -i shows the Continuation-Token and Retry-After response headers
```

**Register Webhook** (no secret in the request; Hubble returns one):
```bash
curl -X POST "https://api.hubble.com/api/org/YOUR_ORG_ID/webhooks" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-domain.com/webhook",
    "name": "Test Webhook",
    "max_batch_size": 100
  }'
```

---

## Additional Resources

- [api-reference.md](./api-reference.md) - Complete endpoint documentation
- [workflows.md](./workflows.md) - Step-by-step guides
- [troubleshooting.md](./troubleshooting.md) - Error solutions
- [../SKILL.md](../SKILL.md) - Skill overview
