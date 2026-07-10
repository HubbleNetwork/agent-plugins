# Verification and Debugging

Work through these layers in order: local radio first, then the cloud.

## 1. Confirm the Device Is Advertising

Use [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork) (`pip install pyhubblenetwork`) from a laptop near the device. It scans for the `0xFCA6` service UUID, and if given the device's master key, decrypts packets locally. That proves the encryption config is right before involving the cloud.

```bash
# See raw Hubble advertisements nearby
hubblenetwork ble scan

# Decrypt locally to verify key + encryption mode
hubblenetwork ble scan --key "base64key=" --counter-mode DEVICE_UPTIME   # timeless devices
hubblenetwork ble scan --key "base64key="                                 # EPOCH_TIME devices
```

If local decryption fails, the key or counter mode baked into firmware doesn't match registration. Fix that before looking at the cloud.

Any BLE scanner (nRF Connect app, `bluetoothctl`) also works for a raw "is it advertising at all" check.

## 2. Confirm Packets Reach the Cloud

- **Dashboard**: the device page on [dash.hubble.com](https://dash.hubble.com) shows recent packets.
- **pyhubblenetwork CLI** (uses your org ID + API token):

```bash
hubblenetwork org get-packets --payload-format string
```

- **Cloud API** directly:

```bash
curl -H "Authorization: Bearer $HUBBLE_API_TOKEN" \
  "https://api.hubble.com/api/org/$HUBBLE_ORG_ID/packets?device_id=$DEVICE_ID"
```

For packet structure, pagination, and webhooks, use the `hubble-cloud-api` skill.

## 3. Common Failure Modes

| Symptom | Likely cause | Fix |
|---|---|---|
| No advertisements visible locally | Firmware not running / radio not started | Check serial console output; confirm the sample built for the right board |
| Advertisements visible, nothing in cloud | No gateway coverage nearby | Check coverage at [network.hubble.com](https://network.hubble.com/), or stand up a local gateway with the `hubble-gateway-sdk` skill |
| Packets in cloud but payload won't decrypt | Key mismatch or wrong encryption mode | Confirm the flashed key matches the registered device, and the firmware's mode (DEVICE_UPTIME vs EPOCH_TIME) matches what was chosen at registration |
| EPOCH_TIME device decrypts intermittently | Clock drift | Re-sync UTC via `hubble_utc_set()` more often, or re-register in DEVICE_UPTIME mode |
| Payload truncated | Over the 13-byte limit | `HUBBLE_BLE_MAX_DATA_LEN` is 13 bytes per advertisement; split or compress the payload |

## 4. A Fast Way to Test Without Hardware Coverage

A phone running an app with the Hubble Mobile SDK, or a Raspberry Pi running the gateway service, acts as a gateway and forwards your device's packets. Useful in areas with thin coverage or on a lab bench. See the `hubble-mobile-sdk` and `hubble-gateway-sdk` skills.
