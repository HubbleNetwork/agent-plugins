---
name: hubble-gateway-sdk
description: This skill should be used when the user wants to run a Hubble Network BLE gateway on Linux, e.g. "set up a Hubble gateway on a Raspberry Pi", "run the hubble-gateway service", "build a custom BLE gateway in Python", "hubble_gateway library", or mentions gateway-service, gateway-sdk-python, hubble-gateway-service, gw-api.hubble.com, or a GPS-equipped fixed gateway.
---

# Hubble Gateway SDK Skill

This skill provides context and instructions for standing up a Hubble Network BLE gateway on a Raspberry Pi or any Linux host, either with the ready-to-run gateway service or the Python SDK for custom gateways.

## When To Use This Skill

Use this skill when a user wants to:

- Run a fixed BLE gateway that picks up Hubble device broadcasts and uploads them to the Hubble cloud
- Extend network coverage in a warehouse, lab, office, or field site
- Build a custom gateway application in Python (own scan loop, own location source, own scheduling)

**NOTE: For a phone-based gateway inside an iOS/Android app, use the `hubble-mobile-sdk` skill. For firmware that *broadcasts* on the network, use the `hubble-device-sdk` skill.**

### Prerequisites

- [ ] A Hubble SDK key (`hsk_...`) from the Hubble Dashboard ([dash.hubble.com](https://dash.hubble.com))
- [ ] A Linux host with a BLE adapter (Raspberry Pi is the happy path; any Linux box with `hci0` or a USB BLE dongle works)
- [ ] [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) installed (`pip install pyhubblenetwork`): used to confirm a Hubble device is actually beaconing nearby before debugging the gateway itself
- [ ] Optional: a GPS module for mobile/field gateways, or fixed coordinates for stationary ones

## Context on How the Gateway Works

The gateway scans for BLE advertisements (Hubble `0xFCA6` and Tile `0xFEED` service UUIDs), tags each sighting with a location, dedupes, and uploads batches to the Hubble Gateway API (`https://gw-api.hubble.com`). Auth bootstraps from the SDK key.

Two ways to deploy, pick based on the user's needs:

| Path | Use when | Repo |
|---|---|---|
| **Gateway Service** (recommended) | User just wants a running gateway: daemon + one-line installer + systemd | [gateway-service](https://github.com/HubbleNetwork/gateway-service) |
| **Python SDK** (`hubble_gateway`) | User is building their own application around scanning/uploading | [gateway-sdk-python](https://github.com/HubbleNetwork/gateway-sdk-python) |

## How to Deploy the Gateway Service

One-line install on Raspberry Pi / Linux (downloads a pre-built binary, writes config, registers a systemd service; falls back to pip if no binary matches the architecture):

```bash
curl -fsSL https://raw.githubusercontent.com/HubbleNetwork/gateway-service/main/scripts/install.sh \
  | sudo bash -s -- --sdk-key <YOUR_SDK_KEY>
```

With GPS: add `--gps --gps-port /dev/ttyAMA0`. Uninstall: same script with `--uninstall`.

Alternatives: download the release binary directly (aarch64 / x86_64), or `pip install hubble-gateway-service` and run `hubble-gateway --sdk-key hsk_...`.

For all configuration (env vars, GPS modules, BLE adapter selection, systemd hardening), see [references/configuration.md](references/configuration.md).

## How to Build a Custom Gateway with the Python SDK

```bash
pip install hubble-gateway
```

The library exposes composable pieces, no CLI:

```python
from hubble_gateway import Scanner, GatewaySender, GatewayAuth, Settings, create_location_provider
```

- `Scanner`: BLE scan loop filtered to Hubble/Tile service UUIDs, yields `BLEPacket`s
- `GatewayAuth`: exchanges the SDK key for short-lived tokens
- `GatewaySender`: batches and uploads packets to `gw-api.hubble.com`
- `LocationProvider` family: `FixedLocationProvider`, `SerialGPSLocationProvider` (NMEA), `UBXLocationProvider` (u-blox ZED-F9P), `GPSDLocationProvider`; `create_location_provider()` picks from settings

The [gateway-service](https://github.com/HubbleNetwork/gateway-service) daemon is itself built on this SDK, so its source is the best end-to-end reference for wiring these together.

## Definition of Done - Completed Gateway Deployment

When the user can:

- [ ] Run the gateway (service or custom app) with their SDK key and see it authenticate
- [ ] See BLE sightings being scanned and batched in the logs
- [ ] Confirm uploads succeed and packets from nearby Hubble devices appear in the Hubble Dashboard or via the Cloud API (`hubble-cloud-api` skill)
- [ ] (Service path) Have the gateway survive a reboot via systemd
