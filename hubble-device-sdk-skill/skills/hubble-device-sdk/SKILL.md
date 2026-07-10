---
name: hubble-device-sdk
description: This skill should be used when the user wants to connect an embedded device to the Hubble Network, e.g. "flash Hubble firmware", "add Hubble to my BLE device", "integrate the Hubble Device SDK", "broadcast on the Hubble network", "set up Zephyr/FreeRTOS/ESP-IDF with Hubble", "device uptime vs epoch time encryption", or mentions hubble-device-sdk, hubble_init, hubble_ble_advertise_get, or the 0xFCA6 service UUID.
---

# Hubble Device SDK Skill

This skill provides context and instructions for integrating the Hubble Device SDK into embedded firmware so any BLE 5.0+ device can send data over the Hubble Network.

## When To Use This Skill

Use this skill when a user wants to:

- Connect an embedded device (sensor, tracker, wearable) to the Hubble Network
- Build or flash firmware with the Hubble Device SDK on Zephyr, FreeRTOS (TI), ESP-IDF, or bare metal
- Choose an encryption mode (DEVICE_UPTIME vs EPOCH_TIME)
- Verify that a device's packets are reaching the Hubble cloud

**NOTE: If the user wants to retrieve device data, register devices via API, or configure webhooks, use the `hubble-cloud-api` skill. If they want to build a gateway that picks up device broadcasts, use the `hubble-gateway-sdk` or `hubble-mobile-sdk` skills.**

### Prerequisites

- [ ] A Hubble Dashboard account ([dash.hubble.com](https://dash.hubble.com), free to sign up)
- [ ] A registered device with its master encryption key (from Dash, the Cloud API, or the Hubble CLI)
- [ ] A BLE 5.0+ capable chip or dev kit (Nordic, TI, Espressif, Silicon Labs, InPlay, or any BLE-compliant silicon)
- [ ] [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) installed on the dev machine (`pip install pyhubblenetwork`): the Python SDK + CLI used to scan advertisements, decrypt packets locally, and query the cloud during verification

If the user hasn't registered a device yet, walk them through it first: see [references/device-onboarding.md](references/device-onboarding.md). Registration must happen before building, because the master key gets baked into the firmware.

## Context on the Hubble Network and the Device SDK

Hubble Network gives devices global connectivity through their existing Bluetooth chip. No cellular modem, no SIM card, no gateway hardware to deploy.

The **Device SDK** is a C library that encodes your payload into encrypted BLE advertisements on the Hubble Service UUID (`0xFCA6`). Hubble's Terrestrial Network of 90M+ gateways picks up these packets and delivers your payload plus device location to your backend via the Cloud API or webhooks.

The core flow every project follows, in order:

```
1. Choose platform & set up toolchain
2. Register device on the dashboard → get master key
3. Provision firmware with key + pick encryption mode
4. Build & flash
5. Verify packets are reaching the cloud
```

### Core API

From `hubble/hubble.h` and `hubble/ble.h`:

```c
int hubble_init(uint64_t utc_time, const void *key);   // init with UTC ms + 256-bit key
int hubble_utc_set(uint64_t utc_time);                  // update time sync
int hubble_key_set(const void *key);                    // set/update key

#define HUBBLE_BLE_UUID 0xFCA6
#define HUBBLE_BLE_MAX_DATA_LEN 13                      // max payload bytes per advertisement

int hubble_ble_advertise_get(const uint8_t *input, size_t input_len,
                             uint8_t *out, size_t *out_len);
```

## How to Implement the Device SDK

1. **Pick the platform** based on the user's hardware. If they're starting fresh, recommend a Nordic nRF52840DK on Zephyr (best documented path). See [references/platform-guides.md](references/platform-guides.md) for toolchain setup, build, and flash commands per platform.
2. **Pick the encryption mode** before registering. Default to **DEVICE_UPTIME** (timeless): it needs no real-time clock and works on every chipset. Only use EPOCH_TIME when the device can maintain reliable UTC sync. The mode is permanent once the device is registered. Details in [references/device-onboarding.md](references/device-onboarding.md).
3. **Register the device** and download the master key: [references/device-onboarding.md](references/device-onboarding.md).
4. **Build and flash** using the platform guide, starting from the SDK's sample applications.
5. **Verify** packets in Dash or via the Cloud API: [references/verification.md](references/verification.md).

### Documentation and Source

- [Device SDK repository](https://github.com/HubbleNetwork/hubble-device-sdk) with samples per RTOS
- [Device SDK docs](https://hubble.com/docs/device-sdk/intro)
- [MCU / SoC compatibility list and reference apps](https://hubble.com/docs/compatibility)
- [Sample applications guide](https://hubble.com/docs/device-sdk/terrestrial/samples)
- [Dash Quick Start](https://hubble.com/docs/guides/dashboard/dash-quick-start) (fastest path on a supported dev kit)
- [Network security model](https://hubble.com/docs/security/network)

## Definition of Done - Completed Implementation of the Device SDK

When the user can:

- [ ] Build and flash firmware that initializes the SDK with their device's master key
- [ ] Broadcast encrypted advertisements on the Hubble Service UUID (`0xFCA6`)
- [ ] See their device's packets (payload + location) in the Hubble Dashboard or via the Cloud API
