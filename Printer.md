# Printer, LED and button domains

Shared Instax Link printer library domains. Pal 1 implements only a subset.

## Mode `10` — print image

### `10 00` — `PRINT_IMAGE_DOWNLOAD_START`

<figure>
<pre>
  x0          x1           x2           x3   x4..x7
 ├─────────────┼────────────┼────────────┼────┼───────────────┤
 │pictureType  │printOpt    │printOpt2   │ 00 │imageSize u32  │
 └─────────────┴────────────┴────────────┴────┴───────────────┘
</pre>
</figure>

### `10 01` — `PRINT_IMAGE_DOWNLOAD_DATA`

<figure>
<pre>
  x0..x3              x4 .. end
 ├─────────────────────┼──────────────┤
 │sequenceNo u32 BE    │partialData   │
 └─────────────────────┴──────────────┘
</pre>
</figure>

### `10 02` / `10 03` — `PRINT_IMAGE_DOWNLOAD_END` / `CANCEL`

Request empty; response empty.

### `10 80` — `PRINT_IMAGE`

Request empty; response payload `endTime u8` (1 byte print completion delay).

### `10 81` — `REJECT_FILM_COVER`

Request empty; response empty.

## Mode `30` — printer originals / LEDs / buttons

### `30 01` — `LED_PATTERN_SETTINGS`

Same payload as `ColorSettingsRequest` (see
[[Camera-Settings]] `80 14`): patternMode, colorCount, time/10ms, repeat,
BGR24 colours. On FI026 accepted but **no physical LED effect**; use `80 14`.

### `30 03` — `LED_PATTERN_SETTINGS_DOUBLE`

<figure>
<pre>
  x0           x1          x2          x3       x4..x4+6*n
 ├──────────────┼───────────┼───────────┼───────────┼────────────────────────────┤
 │patternMode   │colorCount │time/10 ms │repeat     │ (left BGR + right BGR) x n │
 └──────────────┴───────────┴───────────┴───────────┴────────────────────────────┘
</pre>
</figure>

FI026: unsupported.

### `30 04` — `POWER_ONOFF_LED_SETTING`

Request payload (12 bytes):

<figure>
<pre>
  x0        x1   x2..x3   x4       x5   x6..x7   x8..x11   x12..x15
 ├───────────┼────┼─────────┼────────┼────┼─────────┼─────────┼─────────┤
 │mode 1/5   │ 00 │  0000   │value   │ 00 │  0000   │   0     │   0     │
 └───────────┴────┴─────────┴────────┴────┴─────────┴─────────┴─────────┘
</pre>
</figure>

`mode`: 1 read, 5 write. Response payload >=12 bytes; `x0` = current LED
pattern, rest zero/reserved.

### `30 05` — `PRINTER_ORIGINALS_LEGACY_SETTING`

Firmware has an extra handler not in the app SID enum. Request is a 1-byte value
(only the first payload byte is used); response is empty `OK` on FI026.

Live probe on FI026: payload `00` and `01 00 00 00` → `OK`, empty payload; no
vibration/status change. Likely leftover printer-originals setting.

### `30 06` — `AR_LED_VIBRATION_SETTING`

<figure>
<pre>
  x0          x1              x2   x3
 ├─────────────┼───────────────┼────┬────┤
 │turnOnLed    │vibFrequency   │ 00 │ 00 │
 └─────────────┴───────────────┴────┴────┘
</pre>
</figure>

Response: 1-byte `SwIntelligence` (bit0 printer SW on, bits1..2 AR pressed
state). **Unsupported on FI026 firmware** (earlier probe wedged camera).

### `30 08` — `FUNCTION_BUTTON_SETTING`

<figure>
<pre>
  x0       x1
 ├──────────┼───────────┤
 │mode      │setValue   │
 └──────────┴───────────┘
</pre>
</figure>

`mode`: 0 GET_CURRENT, 1 GET_FACTORY, 2 SET_CURRENT.
`setValue`: 0 NO_ACTION, 1 RE_PRINT, 2 RESERVED.
Response: 1 byte `getValue`.

### `30 10` — `ADDITIONAL_PRINTER_INFO`

Request selector `00` voltage, `01` colour, `02` SW info.

<figure>
<pre>
  x0
 ├────────┤
 │type    │
 └────────┘
</pre>
</figure>

Responses:

<figure>
<pre>
type 0:  x0     x1..x2            x3..x4
        ├────────┼─────────────────┼──────────────────┤
        │type=0  │batteryVoltage i16│printerTemp i16  │
        └────────┴─────────────────┴──────────────────┘

type 1:  x0     x1..x4            x5         x6           x7            x8
        ├────────┼─────────────────┼──────────┼────────────┼─────────────┼────────────┤
        │type=1  │printAttempts u32│batteryTyp│colorVariation│withFilmPI│printerCpu  │
        └────────┴─────────────────┴──────────┴────────────┴─────────────┴────────────┘
</pre>
</figure>

`printerCpu`: 0 ST_MICRO, 1 RENESAS, 2 iCATCH_K33.
FI026 returns `OK` with zero-filled payloads for selectors 0/1/2; selectors >=3
return `PARAMETER_ERROR`.

### Unsupported FI026 mode-30 types

`00 XYZ_AXIS_INFO`, `02 AXIS_ACTION_SETTINGS`, `03 LED_PATTERN_SETTINGS_DOUBLE`,
`06 AR_LED_VIBRATION_SETTING`, `07`, `80 PRINTER_HEAD_LIGHT_CORRECT_INFO`,
`81 PRINTER_HEAD_LIGHT_CORRECT_SETTINGS`.
