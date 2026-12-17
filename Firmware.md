# Firmware and update format

## Mode `20` — firmware protocol

### `20 00` — `FW_DOWNLOAD_START`

<figure>
<pre>
  x0..x3                x4..x7
 ├───────────────────────┼───────────────────────┤
 │fwDataSize u32 BE      │fwWriteAddr u32 BE     │
 └───────────────────────┴───────────────────────┘
</pre>
</figure>

Response payload: file path string / result. The camera writes to
`H:\FW_DOWNLOAD.DAT` (app-side flow). Don't flash casually.

### `20 01` — `FW_DOWNLOAD_DATA`

<figure>
<pre>
  x0..x3                x4 .. end
 ├───────────────────────┼──────────────┤
 │sequenceNo u32 BE      │partialData   │
 └───────────────────────┴──────────────┘
</pre>
</figure>

### `20 02` — `FW_DOWNLOAD_END`

Request empty. Finalizes download.

### `20 03` — `FW_UPGRADE_EXIT`

Request empty; exits upgrade state.

### `20 10` — `FW_PROGRAM_INFO`

Request empty. Response payload `programNo i16 BE` (2 bytes). FI026 reports `0`.

### `20 80` — `FW_DATA_BACKUP`

Backup request; response includes `FW_Backup_Endtime`.

### `20 81` — `FW_UPDATE_REQUEST`

<figure>
<pre>
  x0
 ├────┤
 │ 00 │
 └────┘
</pre>
</figure>

Response includes `Fw_Program_Endtime`, `programReqNo` in upgrade status messages.

## Pal 1 `FW_F112.DAT`

* Distributed file is a **raw LZ4 block** (no LZ4 frame magic). Decompressing from
  byte 0 yields the full BRN image.
* Decompressed `SUNP BURN FILE` header:

| Offset | Field | Value |
|---:|---|---:|
| `0x10` | total_size | `0x012b26a0` |
| `0x14` | HDR1 offset | `0x000b1a00` |
| `0x18` | HDR2 offset | `0x000b2a00` |
| `0x1c` | main image offset | `0x00eb2b20` |
| `0x24` | HDR3/resource descriptor | `0x012b1b20` |

* Main image: little-endian **MIPS32** (`Sunplus CA5310A/CA5330A`,
  `MIPS32_4Kx/GNU`, ThreadX RTOS), mapped at `0x80000000` from file offset
  `0xeb2b20`.
* Extra `0x504`-byte trailer after `total_size` (256-byte high-entropy block +
  version/header text + final 4 bytes), consistent with signature metadata.
* Update paths: SD `D:\FPUPDATE.DAT` / `D:\FPUPDATE_KC36A00.DAT`, internal
  `H:\FW_DOWNLOAD.DAT` / `H:\FPUPDATE.DAT`, `C:\FP_APP_D.DAT`; temporary
  `D:\BACKTEMP\`; card update mode `EnterSDFwUpdateMode`.
* Header markers: `SUNP BURN FILE`, `SUNP BURN HDR 1/2/3`, `FFSD_BRN:`, project
  `KC36B00`, hardware `HW_KC36B00_A1`. `SECRET_PATTERN` is a version-parsing
  marker, not an unlock code.
* Signature verification uses mbedTLS (ECDSA/RSA) with `A:\RO_RES\BPUB.PEM`
  (`CheckSignedFW`, `iab_signature_verify`). `D:\bpub.pem` appears only in the
  `Signature_verify_test` helper, not the production path.
* `get_ota_header_from` / `ota_verify` / `OTA_PublicKey.pem` belong to Pal 2
  (embedded Linux SigmaStar) OTA; Pal 1 uses Sunplus BRN/SD update logic.
* App provides `FirmwareData`, `FirmwareIntelHex`, `FirmwareMotHex`,
  `FirmwareAbsHex` parsers for different firmware containers.

## Pal 2 firmware

`https://www.instax.com/pal2/assets/firmware/FPUPDATE.DAT` (108,089,360 bytes) is
gzip-compressed `SStarOta.bin`: SigmaStar Linux, UBI/UBIFS, kernel + ramdisk,
`/bin/sh`, BusyBox, `fw_printenv`, `switch_slot.sh`, `ota_verify`,
`OTA_PublicKey.pem`, A/B OTA slots. Custom firmware projects exist for Pal 2
(e.g. `TheWors3/pal2-custom-firmware`), not for Pal 1.

## Other firmware quirks

* `0x30 0x05` has a firmware handler despite no app SID; live probe returned
  `OK` with empty payload (no vibration/status change).
* `0x80 0x14` is an explicit Pal 1 firmware case, unlike app `0x30 0x01`.
* `0x80 0x01` invalid selector can emit malformed 7-byte empty frame.
* Broad unknown-mode/SID sweeps can wedge firmware until reboot; avoid.
* See [[Debug-and-Factory]] for UART/USB factory interfaces and test triggers.
