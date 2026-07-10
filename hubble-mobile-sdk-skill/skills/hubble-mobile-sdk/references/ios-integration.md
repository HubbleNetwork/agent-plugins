# iOS Integration Guide

Requirements: iOS 16.0+, Swift 5.9+, Xcode 15+.

## 1. Install

`Package.swift`:

```swift
.package(url: "https://github.com/HubbleNetwork/gateway-sdk-ios.git", from: "0.3.0")
```

Or Xcode: File ▸ Add Package Dependencies…

## 2. Info.plist Keys

Purpose strings must be specific and user-benefit framed. Vague copy ("This app needs your location") is an App Review rejection under Guideline 5.1.1.

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Scans for nearby Hubble Network beacon advertisements so this device contributes to the crowd-sourced lost-item recovery network.</string>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Your approximate location is paired with nearby Hubble Network beacon sightings so the network can help locate lost items.</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>Your approximate location is paired with nearby Hubble Network beacon sightings so the network can help locate lost items.</string>
<key>NSMotionUsageDescription</key>
<string>Detects whether the device is moving so battery usage can be reduced when stationary.</string>

<key>UIBackgroundModes</key>
<array>
    <string>bluetooth-central</string>
    <string>location</string>
    <string>fetch</string>
    <string>processing</string>
</array>

<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
    <string>com.hubble.gateway.refresh</string>
    <string>com.hubble.gateway.processing</string>
    <string>com.hubble.gateway.continued</string>
</array>
```

The third BGTask identifier is only consumed on iOS 26+ (user-initiated backlog drain via `requestBacklogDrain`). Safe to list on lower deployment targets.

## 3. Register Background Tasks Before Launch Finishes

Must run in `App.init()` (SwiftUI) or `application(_:didFinishLaunchingWithOptions:)` (UIKit):

```swift
import HubbleGatewaySDK

@main
struct MyApp: App {
    init() {
        #if DEBUG
        // Catches mis-typed BGTask IDs and missing Info.plist keys early
        let check = HubbleGatewaySDK.validateIntegration()
        if !check.isValid { assertionFailure(check.description) }
        #endif

        // configProvider makes the gateway survive process death: when iOS
        // relaunches the app in the background and scanning was active, the
        // SDK auto-runs start(config:) + startScanning() from this closure.
        // Return nil to skip auto-start (e.g. not authenticated yet).
        HubbleGatewaySDK.registerBackgroundTasks {
            HubbleGatewayConfig(sdkKey: "YOUR_SDK_KEY")
        }
    }
    var body: some Scene { WindowGroup { ContentView() } }
}
```

**SDK key handling:** anything compiled into the app is extractable from the binary. For production, fetch the key from your own backend behind your own user auth; if cached for background relaunches, keep it in the Keychain. The SDK uses it once (gateway registration) and never persists it.

## 4. Request Permissions and Start

```swift
Task { @MainActor in
    let status = await GatewayPermissions.request {
        // Present your own UI explaining why Location needs "Always".
        // Return true to open Settings, false to stay at WhenInUse.
        await presentAlwaysExplainer()
    }
    guard status.isReadyForBackground else { return }

    try HubbleGatewaySDK.shared.start(config: HubbleGatewayConfig(sdkKey: "hsk_…"))
    HubbleGatewaySDK.shared.startScanning()
}
```

To drive permissions yourself: `requestBluetooth()`, `requestLocationWhenInUse()`, `openSettingsForLocationAlways()`. For a snapshot without prompting: `currentStatus()` and `requirementsGuide()` (structured list for rendering a custom permissions screen).

## 5. Observe Sightings

```swift
final class DevicesFeed: ScanListener {
    func onScanResult(_ result: GatewayScanResult) {
        // result.peripheralIdentifier, result.serviceUUID (FCA6 Hubble / FEED Tile),
        // result.serviceData, result.rssi, result.timestamp, result.location
    }
    func onUploadDiagnostics(_ diagnostics: UploadDiagnostics) { }
}

let feed = DevicesFeed()
HubbleGatewaySDK.shared.addScanListener(feed)   // held weakly; keep a strong ref
```

For a live "devices nearby" list, copy `GatewayController` from the [quickstart-ios](https://github.com/HubbleNetwork/quickstart-ios) sample: it dedupes sightings into an `@Observable` array and exposes an `AsyncStream` for reactive consumers.

## 6. Configuration

```swift
let config = HubbleGatewayConfig(
    sdkKey: "hsk_…",
    respectLowPowerMode: true,
    uploadOnCellular: false,          // defer uploads until Wi-Fi
    privacyPolicyUrl: "https://your-app.com/privacy"
)
```

That's the whole public surface. Scan/upload cadence, batch size, and dedup windows are internal and server-overridable at registration and on heartbeats (no app update needed). Defaults: 60 s / 15 min upload cadence (active / stationary), 500-packet batches, 30 s / 5 min dedup windows, 7-day on-device retention. The API endpoint is baked in at compile time; there's no runtime override.

## 7. Privacy Controls

```swift
// Persistent opt-out: halts scan + location + uploads, survives restarts
HubbleGatewaySDK.shared.setDataCollectionEnabled(false)

// GDPR/CCPA erasure: wipes DB rows, tokens, server-config overlay.
// Does NOT flip the collection toggle; pair with the call above for full opt-out.
HubbleGatewaySDK.shared.deleteAllData()

// Full unwind back to .notStarted (doesn't touch persisted state)
HubbleGatewaySDK.shared.stop()
```

The SDK ships its own `PrivacyInfo.xcprivacy` (UserDefaults required-reason, Precise/Coarse Location, Device ID). Reflect the SDK's collection in your App Store privacy labels.

## Testing Notes

- BLE scanning does not work on the Simulator. Deploy to a real device.
- The quickstart injects the SDK key via a gitignored `Secrets.xcconfig`; copy that pattern rather than committing keys.
