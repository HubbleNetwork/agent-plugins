# Gateway Service Configuration

All settings work three ways: CLI flags, environment variables (prefixed `HUBBLE_`), or a `.env` file.

| Environment Variable | CLI Flag | Default | Description |
|---|---|---|---|
| `HUBBLE_SDK_KEY` | `--sdk-key` | *(required)* | SDK key from the Hubble Dashboard |
| `HUBBLE_API_BASE_URL` | `--api-url` | `https://gw-api.hubble.com` | Gateway API URL |
| `HUBBLE_BLE_ADAPTER` | `--adapter` | *(auto)* | BLE adapter (`hci0`, `hci1`) |
| `HUBBLE_SCAN_DURATION_SECONDS` | — | `5.0` | Seconds per scan cycle |
| `HUBBLE_BATCH_SIZE` | — | `500` | Max packets per upload batch |
| `HUBBLE_UPLOAD_INTERVAL_SECONDS` | — | `5.0` | Seconds between uploads |
| `HUBBLE_DEDUP_WINDOW_SECONDS` | — | `300.0` | Dedup window |
| `HUBBLE_LATITUDE` | `--lat` | — | Fixed latitude |
| `HUBBLE_LONGITUDE` | `--lon` | — | Fixed longitude |
| `HUBBLE_GPS_ENABLED` | `--gps` | `false` | Enable GPS |
| `HUBBLE_GPS_PORT` | `--gps-port` | `/dev/ttyAMA0` | GPS serial port |
| `HUBBLE_GPS_BAUD_RATE` | `--gps-baud` | `9600` | GPS baud rate |
| `HUBBLE_GPS_MODULE` | `--gps-module` | `nmea` | `nmea` or `zed_f9p` |
| `HUBBLE_LOG_LEVEL` | `--log-level` | `INFO` | Log level |
| `HUBBLE_LOG_JSON` | `--log-text` | `true` | JSON logs |

## Location Options

Every uploaded sighting needs a location. Four ways to provide one:

| Setup | Flags |
|---|---|
| Stationary gateway, no GPS hardware | `--lat 37.77 --lon -122.42` |
| NMEA GPS hat (Adafruit, SparkFun, etc.) | `--gps --gps-port /dev/ttyAMA0` |
| u-blox ZED-F9P (high-precision UBX) | `--gps --gps-module zed_f9p --gps-port /dev/ttyAMA3 --gps-baud 38400` |
| gpsd | `--gps` (falls back to gpsd when serial is unavailable) |

## BLE Adapter Selection

```bash
hciconfig                                   # list adapters
hubble-gateway --sdk-key $KEY --adapter hci1   # e.g. a USB dongle
```

## systemd

The one-line installer registers the service automatically. Manual unit for reference:

```ini
# /etc/systemd/system/hubble-gateway.service
[Unit]
Description=Hubble Network BLE Gateway
After=network-online.target bluetooth.target
Wants=network-online.target

[Service]
Type=simple
EnvironmentFile=/opt/hubble-gateway/.env
ExecStart=/opt/hubble-gateway/venv/bin/hubble-gateway
Restart=always
RestartSec=10
WatchdogSec=300

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now hubble-gateway
journalctl -u hubble-gateway -f        # watch logs
```

## Quick Health Checks

- Logs show authentication succeeding on startup (SDK key exchanged for tokens)
- Scan cycles report sightings when a Hubble device is nearby and beaconing
- Upload batches return success; then confirm packets land in the Hubble Dashboard or via the Cloud API
- No sightings at all usually means the wrong adapter (`hciconfig`), Bluetooth blocked (`rfkill list`), or no device in range
- To rule out "no device in range": run `hubblenetwork ble scan` (from [pyhubblenetwork](https://github.com/HubbleNetwork/pyhubblenetwork), `pip install pyhubblenetwork`) on the same host or a laptop next to it. If pyhubblenetwork sees `0xFCA6` traffic and the gateway doesn't, the problem is gateway config; if neither sees traffic, the device isn't beaconing
