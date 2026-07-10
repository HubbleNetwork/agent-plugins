# Hubble Gateway SDK - Claude Skill

A Claude Code Agent Skill for deploying Hubble Network BLE gateways on Linux: the ready-to-run gateway service for Raspberry Pi and the Python SDK for building custom gateways.

## What It Covers

- One-line gateway service install (pre-built binaries, systemd, pip fallback)
- Configuration: SDK key, BLE adapter selection, scan/upload/dedup tuning
- Location: fixed coordinates, NMEA GPS hats, u-blox ZED-F9P, gpsd
- Custom gateways with the `hubble_gateway` Python library (Scanner, GatewaySender, GatewayAuth, LocationProviders)

## Installation

```bash
claude plugin install github:HubbleNetwork/agent-plugins/hubble-gateway-sdk-skill
```

## Starter Prompts

```prompt
Set up a Hubble gateway on my Raspberry Pi
```
```prompt
Add GPS to my Hubble gateway
```
```prompt
Build a custom BLE gateway in Python with the hubble_gateway library
```
```prompt
My gateway is running but no packets show up in the dashboard
```

## Structure

```
hubble-gateway-sdk-skill/
├── .claude-plugin/plugin.json
└── skills/hubble-gateway-sdk/
    ├── SKILL.md
    └── references/
        └── configuration.md    # Env vars, GPS modules, adapters, systemd, health checks
```

## Resources

- [gateway-service](https://github.com/HubbleNetwork/gateway-service) (ready-to-run daemon)
- [gateway-sdk-python](https://github.com/HubbleNetwork/gateway-sdk-python) (library)
- [Hubble Dashboard](https://dash.hubble.com)
