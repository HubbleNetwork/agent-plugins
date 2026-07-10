# Android Integration Guide

Requirements: minSdk API 21 (Android 5.0), Java 8+, AndroidX.

## 1. Install

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.hubble.sdk:gateway-sdk:0.2.6")
}
```

## 2. Manifest Permissions

The SDK's own manifest declares `INTERNET` and `RECEIVE_BOOT_COMPLETED` (auto-merged, no user grant). Everything else goes in the app's `AndroidManifest.xml`:

```xml
<!-- Recommended: BLE scanning on API 31+. Without it, the SDK runs location-only. -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />

<!-- Required: location for geo-tagging, and BLE scanning on API 23-30 -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<!-- Required: BLE on API < 31 -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />

<!-- Required: foreground service for the periodic scan worker -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />

<!-- Required (API 29+): background location; separate dialog on API 30+ -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

<!-- Optional (API 29+): activity-based movement detection for adaptive scheduling -->
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />

<!-- Recommended: auto-restart scanning after reboot -->
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
```

## 3. Runtime Permissions

| API Level | Required at runtime |
|---|---|
| All | `ACCESS_FINE_LOCATION` |
| 29+ | `ACCESS_BACKGROUND_LOCATION` (must be a **separate** request from foreground location on 30+) |
| 31+ | `BLUETOOTH_SCAN` (recommended; without it, location-only mode) |
| 33+ | `POST_NOTIFICATIONS` (foreground service notification) |

Don't hand-roll the ordering. `SdkCapabilities.getMissingPermissionGroups()` returns permissions pre-grouped in the correct request order, and `SdkCapabilities.getPermissionGuide()` returns structured metadata (rationales, ordering, grant status) for building a permissions screen.

## 4. Initialize and Start

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        HubbleGatewaySDK.start(this, hubbleGatewayConfig {
            sdkKey = "your-key"
        })
    }
}
```

Request permission groups in order, then start scanning:

```kotlin
private val permissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestMultiplePermissions()
) { _ -> requestNextPermissionGroup() }

private fun requestNextPermissionGroup() {
    val groups = SdkCapabilities.getMissingPermissionGroups(this)
    if (groups.isNotEmpty()) {
        permissionLauncher.launch(groups.first().toTypedArray())
    } else if (SdkCapabilities.isFullyOperational(this)) {
        HubbleGatewaySDK.startScanning()
    }
}
```

Behavior notes:

- `start()` begins location collection immediately (if granted). BLE scanning starts automatically when `BLUETOOTH_SCAN` is also granted; if BLE permission arrives later, call `startScanning()` to layer it on.
- Bluetooth must be enabled on the device for BLE scanning; location collection works without it.

## 5. Observe Sightings and Control Scanning

```kotlin
HubbleGatewaySDK.addScanListener { result ->
    Log.d("Hubble", "${result.deviceAddress} rssi=${result.rssi} data=${result.serviceData?.contentToString()}")
}

HubbleGatewaySDK.startScanning()
HubbleGatewaySDK.stopScanning()          // SDK stays initialized, queue retained
HubbleGatewaySDK.isScanning              // BLE scanning active
HubbleGatewaySDK.isLocationCollecting    // location stream active
HubbleGatewaySDK.initializationState     // Initialized / Uninitialized
```

## 6. Reboot Handling

The SDK's built-in `BootScanReceiver` (auto-merged from its manifest) restarts scanning after device reboot, reconstructing config from the last `start()` call. A second `start()` in `Application.onCreate()` is a safe no-op. If the app doesn't declare `RECEIVE_BOOT_COMPLETED`, scanning only resumes when the user opens the app.

## Testing Notes

- BLE scanning needs a physical device; emulators have no BLE radio.
- The [quickstart-android](https://github.com/HubbleNetwork/quickstart-android) app demonstrates the full permission flow and a live scan feed.
