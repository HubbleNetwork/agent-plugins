# Hubble Agents - Claude Code Agents

Two specialized Claude Code agents for building on the Hubble Network. They invoke the Hubble skills in this marketplace, so install the skill plugins alongside this one for best results.

## The Agents

### hubble-firmware-engineer

The hardware path. Takes a user from "I have a BLE chip" to a device beaconing on the network, or from "I have a Raspberry Pi" to a gateway uploading sightings.

- Device SDK integration: Zephyr, FreeRTOS (TI), ESP-IDF, bare metal
- Registration, master keys, encryption mode selection (DEVICE_UPTIME vs UNIX_TIME)
- Gateway deployment: Linux service, custom Python gateways, mobile Gateway SDK
- Layer-by-layer debugging with pyhubblenetwork (radio → local decrypt → cloud)

Uses skills: `hubble-device-sdk`, `hubble-gateway-sdk`, `hubble-mobile-sdk`, `hubble-cloud-api`

### hubble-api-engineer

The software path. Gets a user set up on the Hubble Network and moves data in and out via the Cloud API. No hardware work.

- Credentials, scoped API keys, org setup
- Device fleet registration via `POST /api/v2/.../devices`
- Data out: webhooks (push) and packet streaming with continuation tokens (pull)
- Metrics, billing, and the API gotchas that break integrations (nested packet fields, platform-tag-only filtering, `set_` update fields)

Uses skills: `hubble-cloud-api`

## Installation

```bash
claude plugin install github:HubbleNetwork/agent-plugins/hubble-agents
```

Then invoke via the Agent tool or let Claude route to them automatically based on the task.

## Starter Prompts

```prompt
Flash my nRF52840 dev kit and get it beaconing on Hubble
```
```prompt
Set up a Raspberry Pi gateway that scans for Hubble beacons
```
```prompt
Get me set up on the Hubble Network and pull my device data into Postgres
```
```prompt
Build a webhook receiver for Hubble packet data
```
