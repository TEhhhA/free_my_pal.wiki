# Device and hardware

## Models

| Model | Codename | Transport | Notes |
|---|---|---|---|
| instax Pal | `FI026` / BO26 | Classic SPP | Sunplus CA5310A/CA5330A, ThreadX RTOS; no Linux/POSIX shell |
| instax Pal 2 | `FI054` / BO54 | BLE GATT | embedded Linux (SigmaStar), UBI/UBIFS, A/B OTA |

Pal 1 firmware `FW_F112.DAT` project strings: `KC36B00`, `HW_KC36B00_A1`,
`Sunplus CA5310A` / `CA5330A`, `MIPS32_4Kx/GNU`, Express Logic ThreadX.
Pal 2 firmware `FPUPDATE.DAT` is an `SStarOta.bin` gzip (kernel + ramdisk,
BusyBox, `/bin/sh`).

Tested FI026: serial `60105153`, firmware `0102`, software `0002`, TV `0002`.
Bluetooth Classic address example `88:B4:36:C1:78:A0`; BLE/IOS address
`FA:AB:BC:C1:78:A0`.

## Filesystem drive letters

| Drive | Role |
|---|---|
| `A:\RO_RES\` | read-only resources: IQ/calibration, sounds, fonts, UI images |
| `B:\USER_RES\` | writable user data: custom sounds, BT databases, UI state |
| `C:\` | internal writable area (logs, temp/debug files, DCIM on some code paths) |
| `D:\` | SD card (photos/DCIM, firmware `FPUPDATE.DAT`, calibration/debug files) |
| `H:\` | internal firmware-download area (`FW_DOWNLOAD.DAT`) |
| `I:\` | alternate DCIM path used by copy/move routines |

See [[Filesystem]] for full path/asset list.

## Battery and power

* Battery info comes from `SUPPORT_FUNCTION_INFO` type `01` and camera status
  type `04`: level (`low`/`medium`/`full`), capacity %, charger type/state.
* `auto_power_off` parameter `0`: `0=OFF`, `1=TWO_MINUTES`, `2=FIVE_MINUTES`.
* Firmware enforces low-battery and temperature cutoffs (`No Battery PowerOff`,
  `Batt thm Over 48 degree`, low/high battery-temp power-off).
* Camera status `autoImageTransferCount` indicates pending auto-transfer images.

## Firmware and security

* `FW_F112.DAT` is a raw LZ4 block wrapping a `SUNP BURN FILE` image with a
  0x504-byte signature/footer trailer.
* Updates are verified with mbedTLS using `A:\RO_RES\BPUB.PEM`; update header
  uses `SUNP BURN FILE`, `FFSD_BRN:`, project `KC36B00`, hardware string
  `HW_KC36B00_A1`. `SECRET_PATTERN` is a version-parsing marker, not an unlock.
* A test helper references `D:\bpub.pem`, but the production update path uses
  `A:\RO_RES\BPUB.PEM`.
* No Linux shell, ELF, kernel or BusyBox on Pal 1. Firmware contains a UART
  `cmd>` shell and USB iCat/FRM/ISP debug interfaces; see
  [[Debug-and-Factory]]. Shell access would require physical UART/debug
  hardware or modified firmware.

## Other quirks

* Realtek BT controller stack + Sunplus camera/iCatch media stack are both in
  the Pal 1 image (`RealtekMainControl`, `sp5k`, `cdsp`, `Hce`, `iCat`).
* `libsd` includes SD CMD42 password lock/unlock support; no wired camera
  protocol command was found for it.
* Built-in sounds live under `A:\RO_RES\WAV` and `B:\USER_RES\WAV`; some WAV
  metadata mentions `SOUND FORGE Pro` (audio tooling artifact).
* SD card must be present for SD photo transfer and firmware SD upgrade.
