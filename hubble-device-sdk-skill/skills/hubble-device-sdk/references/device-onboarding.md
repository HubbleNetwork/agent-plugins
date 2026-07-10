# Device Onboarding

Registration must happen **before** the firmware build. The master key generated at registration gets baked into the firmware.

## 1. Pick the Encryption Mode First

The mode is set at registration and is **permanent** for that device. Decide before registering.

| Mode | When to use |
|---|---|
| **DEVICE_UPTIME** (timeless, recommended) | No real-time clock required. Works on any BLE chip. Avoids the whole class of time-sync bugs. |
| **EPOCH_TIME** | Only when the device has a reliable RTC and can maintain UTC sync (e.g. it periodically gets wall-clock time from a host). |

Default to DEVICE_UPTIME unless the user has a specific reason to need wall-clock time.

## 2. Register the Device

Three ways to register and get the master key, pick whichever fits the user's workflow:

1. **Dashboard** (easiest for first device): [dash.hubble.com](https://dash.hubble.com) → "Add a device" → "I just need a device key". Download the key immediately, it can't be retrieved later.
2. **Cloud API** (for fleets / automation): `POST /api/v2/org/{org_id}/devices` batch-registers up to 1,000 devices and returns generated keys. Use the `hubble-cloud-api` skill for full details, auth, and examples. Docs: https://hubble.com/docs/api-specification/register-new-devices
3. **Hubble CLI**: https://hubble.com/docs/guides/cli

## 3. Handle the Key Safely

- The master key is a 256-bit AES key, delivered Base64-encoded.
- Hubble does not store a recoverable copy. Losing it means re-registering the device.
- Never commit keys to version control. Inject them at build time (Kconfig option, build variable, or provisioning step).

## 4. Get API Credentials for Verification

To verify packets later via the Cloud API, the user also needs:

- **API token**: Dashboard → Developer → API Tokens (needs at least `packets:read` scope)
- **Organization ID**: shown in the API Tokens section

Full Cloud API integration (packets, webhooks, metrics) is covered by the `hubble-cloud-api` skill.
