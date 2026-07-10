# Hubble Device SDK - Claude Skill

A Claude Code Agent Skill for integrating the Hubble Device SDK: firmware that connects any BLE 5.0+ chip to the Hubble Network.

## What It Covers

- Platform selection and toolchain setup: Zephyr (Nordic, Silicon Labs), FreeRTOS (TI), ESP-IDF (ESP32), bare metal
- Device registration and master key provisioning
- Encryption mode selection (DEVICE_UPTIME vs EPOCH_TIME)
- Building, flashing, and verifying packets reach the Hubble cloud

## Installation

```bash
claude plugin install github:HubbleNetwork/agent-plugins/hubble-device-sdk-skill
```

## Starter Prompts

```prompt
Connect my nRF52840 dev kit to the Hubble Network
```
```prompt
Add the Hubble Device SDK to my existing Zephyr firmware
```
```prompt
Should I use device uptime or epoch time encryption?
```
```prompt
My device is beaconing but I don't see packets in the cloud
```

## Structure

```
hubble-device-sdk-skill/
├── .claude-plugin/plugin.json
└── skills/hubble-device-sdk/
    ├── SKILL.md
    └── references/
        ├── platform-guides.md      # Zephyr / FreeRTOS / ESP-IDF setup, build, flash
        ├── device-onboarding.md    # Registration, master keys, encryption modes
        └── verification.md         # Debugging from radio to cloud
```

## Resources

- [Device SDK repository](https://github.com/HubbleNetwork/hubble-device-sdk)
- [Device SDK docs](https://hubble.com/docs/device-sdk/intro)
- [Hubble Dashboard](https://dash.hubble.com)
