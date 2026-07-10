# Platform Guides

Pick the platform that matches the user's hardware. If they're unsure or starting fresh, recommend a Nordic nRF52840DK on Zephyr.

| Hardware | Platform | Build system |
|---|---|---|
| Nordic nRF52/53/54, Silicon Labs EFR32BG22 | **Zephyr** (recommended) | `west` |
| TI CC2340, CC2652P, CC1352 | FreeRTOS + TI toolchain | `make` |
| ESP32 (any variant) | ESP-IDF | `idf.py` |
| Other BLE 5.0+ chip | Zephyr if supported, otherwise the SDK's port layer | varies |

Full compatibility list and complete reference applications per chip: https://hubble.com/docs/compatibility

## Key Concepts for Non-Embedded Developers

- **Firmware** runs directly on the microcontroller, no traditional OS. Just a minimal RTOS or a bare-metal loop.
- **Flashing** writes the compiled binary to the chip's flash memory over USB/JTAG. The device runs it automatically on power-up.
- **Build systems** are the embedded equivalent of `npm` or `gradle`: `west` (Zephyr, wraps CMake), `make` (TI FreeRTOS), `idf.py` (ESP-IDF).
- **Kconfig** (Zephyr only) sets compile-time flags via `CONFIG_*` entries in a `prj.conf` file.
- **Master key**: a 256-bit AES key generated at device registration, baked into firmware at build time, used to encrypt every advertisement.

## Zephyr (Nordic, Silicon Labs)

Quickstart docs: https://hubble.com/docs/device-sdk/terrestrial/samples

```bash
# From the hubble-device-sdk checkout, build the BLE network sample
west build -p -b nrf52840dk/nrf52840 samples/zephyr/ble-network

# Flash the connected board
west flash
```

Provision the master key and encryption mode through the sample's Kconfig options in `prj.conf`. The SDK repo's `docs/quickstart/zephyr` walks through toolchain install (west, Zephyr SDK) if the user has never built Zephyr before.

For Nordic nRF Connect SDK (NCS) users, the SDK ships an NCS integration guide under `docs/integration_guides/ncs`.

## FreeRTOS (TI CC2340 family)

Quickstart docs: https://hubble.com/docs/device-sdk/terrestrial/samples (TI section)

- Toolchain: TI SysConfig + ticlang, built with `make`
- Flashing: TI UniFlash
- Reference app: [hubble_sdk_cc2340r5_freertos_ticlang](https://github.com/HubbleNetwork/hubble_sdk_cc2340r5_freertos_ticlang)

## ESP-IDF (ESP32)

Quickstart docs: https://hubble.com/docs/device-sdk/terrestrial/samples (Espressif section)

```bash
idf.py set-target esp32
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

The SDK's ESP-IDF port lives under `port/esp-idf/` in the repo, exposed as a component with its own Kconfig.

## Bare Metal / Other Chips

The SDK core is platform-agnostic C. Chips without an RTOS port implement the SDK's port layer (time source, crypto, radio hook). Start from the architecture docs in the repo (`docs/architecture/`) and the existing ports as templates.
