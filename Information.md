# Information and system control

## Mode `00` — information

### `00 00` — `SUPPORT_FUNCTION_AND_VERSION_INFO`

Request payload empty. Response payload (all `u8`):

<figure>
<pre>
  x0        x1        x2        x3        x4        x5        x6        x7
 ├──────────┼──────────┼──────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
 │support   │deviceVer │imgVer    │battVer   │prnFuncVer│prnHistVer│camFuncVer│camHistVer│
 │function  │          │          │          │          │          │          │          │
 └──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
</pre>
</figure>

FI026 example: `supportFunctionInfo=0x12`, `cameraFuncInfoVersion=2`.

### `00 01` — `DEVICE_INFO_SERVICE`

Request:

<figure>
<pre>
  x0
 ├────┤
 │type│  0 manufacturer, 1 model, 2 serial, 3 HW, 4 FW, 5 SW
 └────┘
</pre>
</figure>

Response:

<figure>
<pre>
  x0     x1      x2 .. x2+n
 ├───────┼───────┼────────────┤
 │type   │len n  │ ASCII value│
 └───────┴───────┴────────────┘
</pre>
</figure>

Query all types `00..05` during initialization.

### `00 02` — `SUPPORT_FUNCTION_INFO`

Request:

<figure>
<pre>
  x0
 ├────┤
 │type│  00 image, 01 battery, 04 camera status, 05 camera history
 └────┘
</pre>
</figure>

**Type `00` — image support** (payload `11` or `12` bytes):

<figure>
<pre>
  x0     x1..x2      x3..x4      x5       x6       x7..x10      x11
 ├────────┼───────────┼───────────┼────────┼────────┼────────────┼──────┤
 │type=00 │width u16  │height u16 │picType │picOpt  │size u32    │opt2? │
 └────────┴───────────┴───────────┴────────┴────────┴────────────┴──────┘
</pre>
</figure>

**Type `01` — battery info**:

<figure>
<pre>
  x0     x1          x2         x3          x4
 ├────────┼───────────┼──────────┼───────────┼───────────┤
 │type=01 │levelInfo  │capacity %│chargerType│chargerState│
 └────────┴───────────┴──────────┴───────────┴───────────┘
</pre>
</figure>

`levelInfo & 7`: 0 empty/unknown, 1 low, 2 medium, 3 full.

**Type `04` — camera function/status**:

<figure>
<pre>
  x0     x1          x2         x3             x4          x5..x8       x9
 ├────────┼───────────┼──────────┼──────────────┼───────────┼────────────┼─────────┤
 │type=04 │battLevel  │capacity %│autoTransferN │chargerSt  │cameraError │camStatus│
 │        │& 7        │          │              │           │u32 BE      │         │
 └────────┴───────────┴──────────┴──────────────┴───────────┴────────────┴─────────┘
</pre>
</figure>

`camStatus`: 0 `IDLE`, 1 `PROCESSING`, 2 `ERROR`. `autoTransferN != 0` means a
captured image is waiting for the auto-transfer flow.

**Type `05` — camera history**:

<figure>
<pre>
  x0     x1..x4
 ├────────┼────────────┤
 │type=05 │totalShots  │  u32 BE
 └────────┴────────────┘
</pre>
</figure>

**Type `02/03` printer-only** (`PRINTER_FUNCTION_INFO`, `PRINT_HISTORY_INFO`) are
parsed by the shared library but not used by Pal 1.

### `00 10` — `IDENTIFY_INFORMATION`

Request type: `0` serial/SSID, `1` light-pen S/N, `2` brightness, `3` BT/MAC.
Response:

<figure>
<pre>
  x0     x1      x2 .. x2+n
 ├────────┼───────┼────────────┤
 │type    │len n  │value bytes │
 └────────┴───────┴────────────┘
</pre>
</figure>

On FI026 types `0` and `3` return data; types `1/2` return `PARAMETER_ERROR`.

## Initialization sequence (app `InstaxInfoTask`)

1. `00 00` handshake/version info.
2. `00 01` device info for types `00..05` (manufacturer, model, serial, HW, FW, SW).
3. `20 10` `FW_PROGRAM_INFO`.
4. `00 02 04` camera status and `00 02 05` camera history.
5. `80 12` set clock (`02` + `YYYYMMDDhhmmss`).
6. Optional `80 01` media info, `00 02 00` image support, `00 10 01` identify.

## Mode `01` — system control

### `01 00` — `SHUT_DOWN`

No payload. Response empty. Camera powers off.

### `01 01` — `RESET`

Payload: reset pattern byte (`00` normal; use with care). Response empty.

### `01 02` — `AUTO_SLEEP_SETTINGS`

<figure>
<pre>
  x0       x1        x2        x3        x4..x5        x6..x7        x8..x9        x10..x11
 ├──────────┼─────────┼─────────┼─────────┼─────────────┼─────────────┼─────────────┼─────────────┤
 │mode u8   │00       │00       │00       │time1 u16 BE │time2 u16 BE │time3 u16 BE │time4 u16 BE │
 └──────────┴─────────┴─────────┴─────────┴─────────────┴─────────────┴─────────────┴─────────────┘
</pre>
</figure>

### `01 03` — `BLE_CONNECT`

Connection/config request used by the BLE transport; response empty.

### `01 05` — `USB_ENABLE`

<figure>
<pre>
  x0
 ├────────┤
 │status  │  0 disabled, 1 enabled
 └────────┘
</pre>
</figure>

Pal 2 only; FI026 replies `SID_NOT_SUPPORTED`.
