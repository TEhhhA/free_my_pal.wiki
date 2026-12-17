# Factory, debug and test interfaces

These are present in the Pal 1 firmware but are not part of the normal Bluetooth
SID API. Most require physical access (UART or USB) or a boot-time file trigger.
No firmware was modified or erased during analysis.

## UART debug console (`cmd>`)

Compiled into loader and main firmware (`private/cmd_parse.c`). Prompt `cmd>`
on UART (`Uart0Rx`/`Uart1Rx`, `UART1 FW`, `UartBaudR`).

Memory/CPU:

```
dump  fill  search  regdump  DRAM Param  Restore DRAM Param
```

Filesystem:

```
dir  del  mkdir  rmdir  read  write  wrloop  copy  ren
info  chkdsk  fmt
```

RTOS (`os`):

```
os task | mem | que | sem | evt | mut | tmr | prof | all
```

SPI flash / reserved blocks:

```
spipr spipw spier rsvwr rsvrd rsver spifww spifwr
spiset spihdr spirwt spidet spibus spidrv spifreq
spiclk spiscan
```

NAND / loader:

```
nandpr nandpw nander nandcp nandpf nandlr nandrr
rsvwr rsvrd rsver rsvfww rsvfwr rsvset rsvhdr
nandscan nandEraseAll cmdNandEraseAll
```

Boot/ISP and utility:

```
help ver custom hwver isp boot
```

`isp` accepts a `.bin`/`.BRN`; `boot` accepts a card file, e.g.
`boot D:\5000TEST.BIN`. Main app also has `sio` serial log filter
(`sio 0|1|2`, `sio +`/`-` include/exclude patterns, `sio dump`).
There is no evidence this console is reachable over Bluetooth.

## USB iCat / FRM / Card-ISP / APITEST

Vendor USB stack (`vndr/usb_vndr_0x76..0x79`, `vndr/usb_vndr_0xb0.c`,
`vndr/usb_vndr_frm.c`, `vndr/usb_vndr_apitest.c`):

* `iCatDebugCmd>`, `iCatCaptureCmd>`, `iCatRawCmd>`, `iCatResCmd>`,
  `iCatCDSPCmd>`, `iCatYUVCmd>`, `iCatBulkCmd>`, `iCatJpegCmd>`.
* Exposure/gain control, raw/JPG/YUV/resource upload/download, debug-info
  upload, `iCatProofAnswerMatch`, `iCatDebugFlag`; tuning command tokens
  `rawinfo iso tv zoom dzoom size sharp sat conTst lv DBG RAW JPG YUV`.
* Card ISP / FRM burn support: `SUNP BURN FILE`, `SUNP BURN HDR 1/2/3`,
  `ICAT BURN FILE`, NAND/SPI format/erase/write, `NAND_RSV_A_FORMAT`,
  `NAND_TOTAL_ERASE`, `FW_PROGRAM`, `FRM_START/COMPLETE`.
* USB APITEST mode (`SP5K_USB_MODE_APITEST`, `USB-APITEST`, vendor API-test
  interface, `Force APITest Mode Enable...`).

## Boot test mode and calibration

At boot, the firmware checks a boot status/key bit (`0x8000`), then
`D:\EnableTest.txt` on the SD card. If satisfied it enters
`SP5K_USB_MODE_APITEST` / factory test mode (`EnterCalibrationMode`).

Calibration/test suite includes `ClbtProc_*` routines: OB/AWB/AGC, DPC
(dead-pixel) calibration, lens shading, focus reset, LED/sound/MTBF/power tests,
raw capture dumps, `ClbtProc_PowerIC`, `ClbtProc_PowerConsumption`.

Debug/factory files and triggers:

| File | Purpose |
|---|---|
| `D:\EnableTest.txt` | boot factory/API-test mode trigger |
| `D:\LED_FLASH_TEST.txt` | enable flash LED test in 3A/flash debug |
| `D:\F_TBL.txt`, `C:\F_TBL.txt` | AF debug table override/log |
| `D:\SCLBTCFG.CSV` | calibration setup (`AfDebug`, `RawType`, `DQAFlag`, `Iso`, `ShutterTime`) |
| `C:\DBG_MASS.TXT`, `C:\BARCODE.TXT` | debug mass/barcode test |
| `C:\LT_MTBF.TXT`, `D:\LT_MTBF.TXT` | MTBF test log |
| `D:\PowerIC.txt`, `D:\CheckBP.txt` | power/backup calibration logs |
| `D:\BattWarn.txt`, `D:\BattEmp.txt`, `D:\Batt2nd.txt`, `D:\CipaADC.txt` | battery/CIPA test logs |
| `D:\CAF_LOG.TXT`, `D:\CAFLOG.TXT` | CAF debug logs |

Compile-time debug defines `ENABLE_FAKE_BATTERY_INFO` /
`ENABLE_FAKE_CHARE_ERR` exist, but the shipping build says
"Please rebuild with enable the define" — fake battery/charger hooks are inactive.

## BLE/SPP throughput test

Firmware includes SPP and BLE throughput test services (`BLEThroughput`,
`Hce_Bluetooth_SPPServer_Throughput`, `useThroughputTestVersion`, protocol
version negotiation, `debugID` packet header, RX/TX loops, `K33TestHaHa` test
name in Realtek flow). Activation is test/debug-triggered, not a normal SID.

## Robustness / security notes

* Frame layer has no encryption or authentication beyond Bluetooth pairing and
  additive checksum.
* Pal 1 has no shell/POSIX filesystem; UART console and USB ISP are physical
  surfaces. UART `isp`/`boot` and USB Card-ISP/FRM can write flash — do not use
  without a recovery plan.
* Unknown modes/types mostly return errors, but error handling is inconsistent:
  `0x80 0x01` invalid selectors return a malformed 7-byte length-0 response;
  some unknown commands can wedge the firmware until reboot.
* `libsd/sd_core.c` contains SD CMD42 password lock/unlock support; no wired
  camera protocol command was found for it.
* No memory-corruption/RCE was demonstrated; the proven issue is a denial of
  service / unauthenticated physical factory interface.
