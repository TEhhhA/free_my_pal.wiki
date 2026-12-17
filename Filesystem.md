# Filesystem and assets

## Drives

| Drive | Contents |
|---|---|
| `A:\RO_RES\` | read-only resources: calibration/IQ, UI, sounds |
| `B:\USER_RES\` | writable user resources, custom sounds, databases |
| `C:\` | internal writable area (logs, debug, DCIM on some paths) |
| `D:\` | SD card (DCIM, firmware, calibration/debug files) |
| `H:\` | internal firmware download area |
| `I:\` | alternate DCIM path used by copy/move routines |

## Read-only resources (`A:\RO_RES\`)

Calibration/IQ: `COLD.BIN`, `DEFTPXL0.BIN`, `DEFTPXL1.BIN`, `DEFPIX1.BIN`,
`BPCAP.BIN`, `BPSDP.BIN`, `BPVIEW.BIN`, `LT_DPC.BIN`, `BPVIDEO0.BIN`,
`VIDEOPX0.BIN`, `CLBTAF.BIN`, `CLBTAF50.BIN`, `IQ\BOOTIQ.BIN`,
`IQ\APPIQ.BIN`, `IQ\AECONFIG.BIN`, `IQ\LENIQ.BIN`, `IQ\BOOTLIQ.BIN`,
`IQ\LSCN*.BIN`, `AECFG.BIN`, `AWBCTT.BIN`, `LSC.BIN`, `FTRACK\FTRACK.BIN`,
`AHD.BIN`, `3dlut_information.txt`, `PRT3DLUT.BIN`, `BPUB.PEM` (firmware
signature public key).

UI/resource files: `UIDATA.BIN`, `UIBTRES.BIN`, `UIBOOT00.BIN`, `UIOPEN.BIN`,
`UISETUPO.BIN`, `FONTLANG.SFN`, `JPG\*`, `PNG\*`, `WAV\*`, `COLDDATA.BIN`.

Built-in sounds (`A:\RO_RES\WAV\`): `SHUTTER1.WAV`, `SHUTTER2.WAV` (if present),
`BT_CONN.WAV`, `BT_LOST.WAV`, `PRINT_01.WAV`, `TRANS_01.WAV`, `PWROFF.WAV`,
`CLBT_TEST.WAV`, `SFX.BIN`.

## Writable resources (`B:\USER_RES\`)

* Sounds: `WAV\STARTUP1..3.WAV`, `WAV\VS1..5.WAV`, `WAV\BGM1..6.WAV`,
  `WAV\WARNING.WAV`; backup/alternate `WAV_D\...`.
* Databases: `BTDBPRNT.DB` (print), `BTDBPIMG.DB` (print image),
  `BTDBAUTO.DB` (auto-transfer), `UIBTRES.BIN` (paired BT devices/config).
* Logs/data: `LOG_DSC0.BIN`, `LOGDATA.BIN`, `DATE_CAP.BIN`, `DATE_PRT.BIN`.
* Download temps: `SND_DOWNLOAD.WAV`, `PRINT_IMAGE_DOWNLOAD.JPG`,
  `FRAME_IMAGE_MASK_L.JPG`, `FRAME_IMAGE_MASK_S.JPG`,
  `FRAME_IMAGE_PICTURE_S.JPG`, `FRAME_IMAGE_PICTURE_L.JPG`.

## Photos / media

* SD: `D:\DCIM\...`, `D:\DCIM\100_FUJI\DSCF*.JPG`, `D:\DCIM\100DICAM\DSCI*.JPG`,
  `D:\DCIM\100MEDIA\...`.
* Internal: `C:\DCIM\...`.
* DCIM timestamps/names are derived from camera clock and file index.

## Firmware paths

`D:\FPUPDATE.DAT`, `D:\FPUPDATE_KC36A00.DAT`, `D:\BACKTEMP\`,
`H:\FW_DOWNLOAD.DAT`, `H:\FPUPDATE.DAT`, `C:\FP_APP_D.DAT`.

## Debug / factory paths

`D:\EnableTest.txt`, `D:\LED_FLASH_TEST.txt`, `D:\F_TBL.txt`,
`C:\F_TBL.txt`, `D:\SCLBTCFG.CSV`, `C:\DBG_MASS.TXT`, `C:\BARCODE.TXT`,
`C:\LT_MTBF.TXT`, `D:\PowerIC.txt`, `D:\CheckBP.txt`, `D:\BattWarn.txt`,
`D:\BattEmp.txt`, `D:\Batt2nd.txt`, `D:\CipaADC.txt`, `D:\CAF_LOG.TXT`,
`D:\CAFLOG.TXT`, `D:\SGCHART.RAW`, `D:\ISO%04d.RAW`, `D:\DRAM_*.BIN`,
`D:\SRAM_*.BIN`, `D:\ADJ_*.BIN`, `D:\YUV\*.YUV`, `B:\USER_RES\BTDB*.DB`.

See [[Debug-and-Factory]] for triggers and functions.
