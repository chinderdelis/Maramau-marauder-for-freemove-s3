# Maramau - Marauder for Freemove S3

`Maramau` is a port of the [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) firmware to the **Freenove / Freemove ESP32-S3 Display (FNK01044B / FNK0104B, 2.8" variant, CYD-style form factor)**.

This repository is based on upstream ESP32Marauder by **Just Call Me Koko**. Upstream attribution and the MIT license are preserved (see [License and attribution](#license-and-attribution)).

> **Status: beta.** The features tested on this board work as expected. If you encounter malfunctions, missing features, or bugs, please open an issue to report them (see [Known limitations](#known-limitations-fnk01044b-28-beta) and [Roadmap / TODO](#roadmap--todo)).

**Repository role.** This repository is the Maramau release channel for the FNK0104B 2.8" board: prebuilt firmware, release notes, and documentation. Firmware source is maintained in the [ESP32Marauder fork](https://github.com/chinderdelis/ESP32Marauder) (branch `port/freenove-fnk01044b`, rebased on upstream `develop`; upstream PR [#1712](https://github.com/justcallmekoko/ESP32Marauder/pull/1712), related issue [#1711](https://github.com/justcallmekoko/ESP32Marauder/issues/1711)). Each release updates both repositories from the same fork commit. The former standalone PlatformIO source tree remains available at tag `v0.1.0-beta` in this repository's history. See `NOTE.md` for the sync workflow.

## Target hardware

- Board: Freenove / Freemove ESP32-S3 Display **FNK01044B / FNK0104B** (2.8")
- MCU: ESP32-S3 (N16R8), 16 MB flash, 8 MB PSRAM (AP_3v3)
- Display: 2.8" IPS TFT, ILI9341, 240x320, SPI
- Touch: FT6336U capacitive touch, I2C
- Other peripherals on the board family: microSD slot, ES8311 audio, WS2812 NeoPixel, LiPo/USB power (TP4054), UART/GPS-capable pins

![Freenove FNK0104B bottom](docs/images/FNK0104B_Bottom.png)

## Screenshot

![Maramau on FNK01044B 2.8"](docs/images/maramau_fnk01044b_screen.jpg)

## What is implemented in this port

- `MARAUDER_FREENOVE_FNK0104B` board target (in the fork: `esp32_marauder/configs.h`, branch `port/freenove-fnk01044b`)
- ILI9341 SPI display configuration and backlight control (GPIO45)
- FT6336U capacitive touch (I2C: SDA=16, SCL=15, INT=17, RST=18)
- Wi-Fi, Bluetooth (NimBLE), menu/UI, Evil Portal, and other upstream Marauder features enabled by the target configuration
- microSD over SDMMC 1-bit, persistent settings (own 16 MB partition table with SPIFFS)
- Battery level in the status bar (GPIO9) and WS2812 RGB LED (GPIO42)

Current release: **v1.22.0** base, with battery level and RGB LED. Source: branch [`port/fnk0104b-battery-led`](https://github.com/chinderdelis/ESP32Marauder/tree/port/fnk0104b-battery-led), commit `8bd8469`.

## Flashable binaries

Prebuilt binaries for **FNK01044B 2.8" (ESP32-S3)** are in [`firmware/fnk01044b_s3_2.8/`](firmware/fnk01044b_s3_2.8/):

| File | Flash offset | Notes |
|---|---:|---|
| `maramau_fnk01044b_s3_2.8_FULL.bin` | `0x0` | **Recommended:** merged image (bootloader + partitions + app) |
| `bootloader.bin` | `0x0` | Use with partitions + app |
| `partitions.bin` | `0x8000` | Use with bootloader + app |
| `ota-data.bin` | `0xe000` | Use with bootloader + app |
| `maramau_fnk01044b_s3_2.8.bin` | `0x10000` | Application only (do not flash alone to `0x0`) |

See [`FLASH.md`](firmware/fnk01044b_s3_2.8/FLASH.md). In short (replace `/dev/ttyACM0` with your serial port):

```bash
python -m esptool --chip esp32s3 -p /dev/ttyACM0 erase_flash
python -m esptool --chip esp32s3 -p /dev/ttyACM0 -b 460800 write_flash --flash_mode dio --flash_freq 80m --flash_size 16MB 0x0 firmware/fnk01044b_s3_2.8/maramau_fnk01044b_s3_2.8_FULL.bin
```

> Erasing deletes all settings stored on the board.

## Known limitations (FNK01044B 2.8" beta)

- **Battery:** the percentage is a linear estimate from the voltage (3.30–4.15 V) and reads higher while charging. No charging indicator.
- **GPS:** enabled, not validated (no module).
- **CSI motion:** omitted (see upstream issue [#1711](https://github.com/justcallmekoko/ESP32Marauder/issues/1711)).
- **BLE Spam (Samsung):** reported to reboot the board (upstream issue [#1740](https://github.com/justcallmekoko/ESP32Marauder/issues/1740)).

## Build and flash (from source)

Firmware source is maintained in the ESP32Marauder fork — <https://github.com/chinderdelis/ESP32Marauder>, branch `port/freenove-fnk01044b`, rebased on upstream `develop` (upstream PR [#1712](https://github.com/justcallmekoko/ESP32Marauder/pull/1712)). Build there with the upstream tooling described in the upstream README/CI matrix (`installer/targets.json` includes the Freenove FNK0104B 2.8-inch target). The former standalone PlatformIO tree was removed from this repository and is preserved at tag `v0.1.0-beta`.

To flash a released build without compiling, use the tracked binaries in `firmware/fnk01044b_s3_2.8/` with the `esptool` command in [Flashable binaries](#flashable-binaries) above (merged image at `0x0`).

If the device boot-loops after flashing only the app, flash bootloader + partitions + app together, or flash the merged image at `0x0`.

## Roadmap / TODO

- Create and validate ports for the **Freenove ESP32-S3 Display 3.5"** and **4.0"** variants.
- Validate **GPS** behavior with an attached module and confirm UART pin mapping for this board.
- Improve the **battery** estimate (calibration/averaging).
- General refinement and testing of the current 2.8" firmware.

## Repository layout

- `firmware/fnk01044b_s3_2.8/` — prebuilt flashable binaries (merged + split) and `FLASH.md`
- `docs/images/` — board and screenshot images used by this README
- `DEVELOPMENT.md` — historical bring-up/porting notes for the FNK01044B 2.8"
- `NOTE.md` — internal project state and the dual-repository release sync workflow
- Firmware source: <https://github.com/chinderdelis/ESP32Marauder> (branch `port/freenove-fnk01044b`)

## License and attribution

- **Upstream:** [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) by Just Call Me Koko. This is a derivative/port; upstream attribution is retained.
- **Maramau documentation and release binaries in this repository:** [MIT License](LICENSE) (upstream copyright notice preserved).
- **Third-party libraries:** see upstream/library licenses. Note: ESPAsyncWebServer is LGPL-3.0, which has implications for distributing compiled binaries.
- **Freenove board image:** `docs/images/FNK0104B_Bottom.png` is from the [Freenove ESP32-S3 Display repository](https://github.com/Freenove/Freenove_ESP32_S3_Display) (CC BY-NC-SA 3.0). It is used here for hardware identification only.

This project is not affiliated with or endorsed by Just Call Me Koko, ESP32Marauder, Freenove, or Freemove.

FNK0104B port and releases by [Antonino Albanese (chinderdelis)](https://github.com/chinderdelis).

## Issues and feedback

The functionality tested on the FNK01044B 2.8" hardware works as expected. If you find malfunctions, missing features, or bugs, please report them by opening a GitHub issue with your board variant, firmware version/build, steps to reproduce, and observed behavior.

## Disclaimer

Use this firmware only on networks and devices you own or have explicit permission to test. You are responsible for complying with applicable laws and regulations.
