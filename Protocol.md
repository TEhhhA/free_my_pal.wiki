# Frame format and message model

All multi-byte integers are **big-endian**. The protocol is request/response RPC:
one outstanding request per connection, one response per request. Live view is
polled, not pushed.

## Request frame

```
  x0  x1  x2  x3  x4  x5  x6  ┄  x6+N
 ├───┼───┼───┴───┼───┼───┼───┴────┴────┤
 │ 41│ 62│ len   │mode│typ│ payload N │cs│
 │"Ab"│  u16 BE │    │   │           │  │
 └───┴───┴───────┴───┴───┴───────────┴──┘
```

* Signature: `"Ab"` = `41 62`.
* `len` = total frame length including signature, header and checksum = `7 + N`.
* `mode`, `typ` = SID (`mode` = domain, `type` = operation).
* `cs` = `(255 - (sum(all preceding bytes) & 0xFF)) & 0xFF`.
  Equivalently the sum of every byte in the frame modulo 256 is `0xFF`.

## Response frame

```
  x0  x1  x2  x3  x4  x5  x6  x7  ┄  x7+N
 ├───┼───┼───┴───┼───┼───┼───┼───┴────┴────┤
 │ 61│ 42│ len   │mode│typ│res│ payload N │cs│
 │"aB"│  u16 BE │    │   │ult│           │  │
 └───┴───┴───────┴───┴───┴───┴───────────┴──┘
```

* Camera signature observed on the wire: `"aB"` = `61 42`. The Android parser
  does not validate it; the Linux implementation accepts `"Ab"` or `"aB"`.
* `len` = `8 + N`.
* `result` is the frame-level status (see below). Payload selectors often echo
  the request selector as their first payload byte.
* A malformed 7-byte response `61 42 00 00 mode type cs` is emitted by some error
  paths (notably `CAMERA_SETTINGS_GET` invalid selector). It has `result=0xFF`
  and empty payload in practice.

Example request: `82 00` with payload `00`:
```
  41 62 00 08 82 00 00 d2
```

## Result codes

| Code | Name |
|---:|---|
| `00` | `OK` |
| `01` | `PRINTER_BUSY` |
| `02` | `CAMERA_BUSY` (retry) |
| `7F` | `PENDING_RESPONSE` |
| `80` | `SID_NOT_SUPPORTED` |
| `81` | `PARAMETER_ERROR` |
| `82` | `SEQUENCE_ERROR` |
| `83` | `OTHER_USED_ERROR` |
| `84` | `SECURITY_CODE_ERROR` |
| `85` | `TIME_OUT_ERROR` |
| `90` | `LOW_POWER_ERROR` |
| `91` | `BATTERY_NO_MOUNT_ERROR` |
| `92` | `BATTERY_OVERHEAT_ERROR` |
| `93` | `BATTERY_CHARGE_FAULT_ERROR` |
| `A0` | `FIRMWARE_NO_UPDATE_DATA_ERROR` |
| `A1` | `FIRMWARE_UPDATE_DATA_ERROR` |
| `A2` | `FIRMWARE_UPDATE_DATA_FAILURE_ERROR` |
| `A3` | `FIRMWARE_UPDATE_SD_CARD_ERROR` |
| `B0` | `CAMERA_COVER_OPEN_ERROR` |
| `B1` | `CAMERA_NO_FILM_ERROR` |
| `B2` | `CAMERA_NO_PAPER_ERROR` |
| `B3` | `CAMERA_IMAGE_ERROR` |
| `B4` | `CAMERA_JAMMED_ERROR` |
| `B5` | `CAMERA_PRINT_FAULT_ERROR` |
| `C0` | `MEMORY_FULL_ERROR` |
| `C1` | `POST_VIEW_PRINT_ERROR` |
| `C2` | `NOW_PRINTING_ERROR` |
| `F0` | `SW_ABNORMALITY_ERROR` |
| `F1` | `HW_ABNORMALITY_ERROR` |
| `F2` | `MECHA_ABNORMALITY_ERROR` |
| `FF` | malformed/empty response (Linux decoder) |

## SID mode map

| Mode | Domain | Page |
|---:|---|---|
| `00` | Information / handshake / identify | [[Information]] |
| `01` | System control (shutdown, reset, sleep, BLE, USB) | [[Information]] |
| `10` | Print image | [[Printer]] |
| `20` | Firmware download/program | [[Firmware]] |
| `30` | Printer originals / LEDs / buttons | [[Printer]] |
| `80` | Camera settings, parameters, time, SW, LED | [[Camera-Settings]] |
| `81` | URL upload (picture/audio) | [[URL-Upload]] |
| `82` | Live view, capture, post view | [[Liveview]] |
| `83` | Frame picture | [[Image-Transfer]] |
| `84` | Camera logs | [[Camera-Log]] |
| `85` | Camera command / status | [[Camera-Command]] |
| `86` | Sound | [[Sound]] |
| `87` | Manual image transfer | [[Image-Transfer]] |
| `88` | Auto image transfer | [[Image-Transfer]] |
| `89` | Interval recording | [[Interval-Record]] |
| `8D` | Effects (Pal 2 only) | [[Effects]] |

The Pal 1 firmware dispatcher has no other mode families. Printer and firmware
domains exist because the Bluetooth library is shared with Instax Link printers.

## Generic transfer patterns

**Single request / response**: request payload carries selector/value; response
payload carries result struct. `CAMERA_BUSY` (`02`) means retry the same step.

**Multi-step transfer**:

```
Client ── START(selector/metadata) ──▶ Device
Client ◀── sizes/date/metadata ─────── Device
repeat:
  Client ── DATA(seq u32 BE = 0,1,...) ──▶ Device
  Client ◀── seq u32 BE + partial bytes ─ Device
until chunks * frameSize >= totalSize
Client ── END ─────────────────────────▶ Device
Client ── COMPLETE(dbIndex) / CANCEL ──▶ Device   (domain dependent)
```

* `partialData` length is inferred from frame length (no separate length field).
* Chunk size is independent of BLE MTU; MTU only splits transport packets.
* Payload sizes, dates and sequence numbers are uint32 BE unless noted.
* Fixed date stamps are 14 ASCII bytes `YYYYMMDDhhmmss`.
* `0xFF` commonly means off/none/other in enum bytes.
* No payload encryption or authentication at the frame layer; security is
  Bluetooth pairing/bonding plus the additive checksum.

## Session limits

* One active task/request per connection; do not interleave requests.
* App default request timeout: 15 s (Linux daemon default 20 s).
* Response SID must mirror request SID; validate length, checksum and result code.
* `resultCode == 02` (`CAMERA_BUSY`) is retried with delay.
* `resultCode == 7F` (`PENDING_RESPONSE`) is defined for deferred replies.
