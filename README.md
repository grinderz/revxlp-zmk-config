# RevXLP42 Choc — ZMK config

ZMK firmware configuration for the 42-key RevXLP (Seeeduino XIAO /
XIAO BLE / XIAO RP2040).

- ZMK is pinned to a stable release in `config/west.yml` (`# zmk-revision` marker).
- `zephyr/module.yml` — registers the keyboard as a ZMK module.
- `boards/shields/revxlp` — shield definition (works on both ZMK v0.x and main).
- `config/revxlp.keymap` — the keymap, synced from
  [mriya46-mx](https://github.com/grinderz/mriya-zmk-config/tree/mriya46-mx) and
  adapted to 42 keys; `config/revxlp.json` — layout for
  [keymap-editor](https://nickcoutsos.github.io/keymap-editor/).
- [ZMK Studio](https://zmk.dev/docs/features/studio) is supported via the
  `*_studio` firmware (USB connection); unlock with the `&studio_unlock` key on
  the Control layer.
- Layer diagrams and the flashing guide live in the umbrella repo:
  [zmk-buildroot](https://github.com/grinderz/zmk-buildroot).

## Building

GitHub Actions builds every target from `build.yaml` on push.

Local Docker builds are driven from the umbrella repository
([zmk-buildroot](https://github.com/grinderz/zmk-buildroot)), which includes
this repo as a submodule:

```sh
make revxlp42-choc                 # every firmware target of this keyboard
make revxlp42-choc-xiao-ble        # a single target
make ZMK_REV=main PRISTINE=1 revxlp42-choc   # against ZMK main
```

## XIAO BLE external flash

This branch targets the **Puya P25Q16H** (16 Mbit, 2 MiB) on the tested
Seeed XIAO nRF52840 Sense. On 2026-12-24, a standalone SPI probe woke
the flash with `0xAB` and read its JEDEC ID six times with `0x9F`.
Alternating the MISO pull-up and pull-down checked for a floating input.
The probe sent no program or erase commands. It reported all six
readings over USB CDC.

```text
REVXLP JEDEC P25Q16H UP=856015 DOWN=856015 UP=856015 DOWN=856015 UP=856015 DOWN=856015
```

All six reads returned `85 60 15`. Check the chip on other boards before
using this configuration. The bootloader Board-ID alone cannot identify
the flash chip.

With ZMK `v0.3.0`, Zephyr 3.5 declares a GD25Q16 (`C8 40 15`) on QSPI
chip select 0. ZMK adds the P25Q16H at the same address. The driver
used instance 0, the GD25Q16, and would reject the measured ID.
[The board overlay](config/seeeduino_xiao_ble.overlay) removes the
GD25Q16 node for regular, Studio and `settings_reset` builds. The reset
image skips the RevXLP shield, so the fix belongs in the board config.
ZMK `main` (`603bc3c7`) already selects only the P25Q16H.

After adding the overlay, run `make PRISTINE=1 revxlp42-choc-xiao-ble-studio`
in zmk-buildroot. In the generated `zephyr.dts`, check that QSPI has one
flash child, `p25q16h@0`, with `jedec-id = [ 85 60 15 ]` and a size of
16,777,216 bits. No settings reset is required.

On 2026-12-24, the tested XIAO Sense booted the corrected Studio
`v0.3.0` image. The UF2 drive disconnected during `fsync` and Linux
reported an I/O error. To verify the write, we reopened the bootloader
and read `CURRENT.UF2` without flashing again. All 216,832 bytes at the
application addresses matched the Studio UF2, including 176 bytes of
padding after the 216,656-byte binary.

After reset, Linux detected USB HID, one CDC ACM port and Bluetooth HID.
Key presses, a connection to the Studio app and access to the external
flash through the ZMK QSPI driver remain untested.
