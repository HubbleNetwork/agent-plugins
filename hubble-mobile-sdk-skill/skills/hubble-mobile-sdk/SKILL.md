---
name: hubble-mobile-sdk
description: This skill should be used when the user wants to turn a mobile app into a Hubble Network gateway, e.g. "integrate the Hubble Gateway SDK in my iOS/Android app", "make my app scan for Hubble beacons", "add background BLE scanning for Hubble", "HubbleGatewaySDK", or mentions gateway-sdk-ios, gateway-sdk-android, an hsk_ SDK key, or contributing sightings to the Hubble network from a phone.
---

# Hubble Mobile SDK Skill

This skill provides context and instructions for integrating the Hubble Gateway SDK for iOS and Android, which turns the user's mobile app into a passive background BLE gateway on the Hubble Network.

## When To Use This Skill

Use this skill when a user wants their iOS or Android app to:

- Scan for Hubble (`0xFCA6`) and Tile (`0xFEED`) BLE advertisements in the background
- Pair beacon sightings with the phone's location and upload them to the Hubble cloud
- Show a live "devices nearby" feed from raw scan results

**NOTE: This SDK makes the phone a *gateway* (a receiver). If the user wants their own hardware device to *broadcast* on the network, use the `hubble-device-sdk` skill. For a fixed Linux/Raspberry Pi gateway, use the `hubble-gateway-sdk` skill.**

### Prerequisites

- [ ] A Hubble SDK key (`hsk_...`) from the Hubble Dashboard ([dash.hubble.com](https://dash.hubble.com))
- [ ] Access to the SDK repos ([gateway-sdk-ios](https://github.com/HubbleNetwork/gateway-sdk-ios), [gateway-sdk-android](https://github.com/HubbleNetwork/gateway-sdk-android)). They're currently private; if the user lacks access, have them contact Hubble ([hubble.com/contact-us](https://hubble.com/contact-us))
- [ ] A physical test device. BLE scanning does not work on the iOS Simulator or Android emulators

## Context on How the Gateway SDK Works

Once integrated, the SDK runs passively: it scans for Hubble and Tile advertisements, pairs each sighting with the phone's location, and uploads batches on an adaptive cadence (60 s when active/moving, up to 15 min when stationary in the background). Cadence, batch size, and dedup windows are server-tunable at runtime, no app update required.

The SDK key is used once, at gateway registration; after that all traffic runs on short-lived tokens stored securely on device. For production, fetch the key from your own backend behind your own auth rather than compiling it into the binary.

Both platforms expose the same core surface:

1. `start(config:)` with an `HubbleGatewayConfig(sdkKey:)`
2. A permissions helper that drives the Bluetooth + Location grant flow in the right order
3. `startScanning()` / `stopScanning()`
4. A scan listener for raw sightings (peripheral, service UUID, service data, RSSI, timestamp, location)
5. Privacy controls: a persistent data-collection opt-out and a GDPR/CCPA erasure call

## How to Implement

### Two Ways to Start

1. **User wants a working example first**: point them at the quickstart apps, which ship a copy-pasteable controller and the full permission flow:
   - iOS: [quickstart-ios](https://github.com/HubbleNetwork/quickstart-ios) (`GatewayController` can be lifted verbatim)
   - Android: [quickstart-android](https://github.com/HubbleNetwork/quickstart-android)
2. **User has an existing app**: follow the platform integration guide:
   - iOS: [references/ios-integration.md](references/ios-integration.md) covers SPM install, Info.plist keys, background task registration, permission flow, and the scan listener
   - Android: [references/android-integration.md](references/android-integration.md) covers the Gradle dependency, manifest + runtime permissions by API level, Application.onCreate init, and the boot receiver

### Verifying Sightings with pyhubblenetwork

When the app reports no sightings, first prove a Hubble device is actually beaconing nearby: run `hubblenetwork ble scan` from [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) (`pip install pyhubblenetwork`) on a laptop next to the test phone. If the laptop sees `0xFCA6` traffic and the app doesn't, the problem is app-side (permissions, background modes, scanning state), not the device.

### Platform Gotchas to Check Every Time

- **iOS**: `registerBackgroundTasks` must run before app launch completes, and the Info.plist purpose strings must be specific and user-benefit framed (vague strings are an App Review 5.1.1 rejection). Run `HubbleGatewaySDK.validateIntegration()` in debug builds to catch config mistakes early.
- **Android**: on API 30+, `ACCESS_BACKGROUND_LOCATION` must be requested in a separate dialog from foreground location. Use `SdkCapabilities.getMissingPermissionGroups()` to get the grant order right.

## Definition of Done - Completed Implementation of the Mobile SDK

When the user can:

- [ ] Grant permissions through the SDK's flow and reach a fully operational state (BT + location, background where required)
- [ ] See live beacon sightings via the scan listener on a physical device
- [ ] Confirm batches are uploading (upload diagnostics callback / logs), with the gateway visible on the Hubble Dashboard
- [ ] Survive a background relaunch (iOS `configProvider`) or device reboot (Android `BootScanReceiver`) with scanning auto-resumed
