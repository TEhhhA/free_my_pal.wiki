# Camera settings, parameters and LED

## Mode `80`

### `80 00` — `CAMERA_SETTINGS`

<figure>
<pre>
  x0       x1       x2   x3
 ├─────────┼────────┼────┬────┤
 │flash    │timer   │ 00 │ 00 │
 └─────────┴────────┴────┴────┘
</pre>
</figure>

`flash`: 0 AUTO, 1 ON, 2 OFF. `timer`: 0 OFF, 1 2 s, 2 10 s.
On FI026 this handler is a wrapper/no-op for the camera parameter state (writing
flash here does not change `PARAMETER_RW` parameter 11). The flash lamp is
separate from the RGB status LED; the normal SID protocol has no continuous
torch/on-at-will command. `FLASH_SETTING` only selects flash behaviour for a
capture. Factory flash tests (`FlashFireTest`, `D:\LED_FLASH_TEST.txt`) live in
the test/calibration firmware path.

### `80 01` — `CAMERA_SETTINGS_GET`

Request selector: `0` favorite-experience, `1` favorite slots, `2` media info.

<figure>
<pre>
  x0
 ├────────┤
 │type    │  00, 01 or 02
 └────────┘
</pre>
</figure>

**Type `00` — favorite experience even once**:

<figure>
<pre>
  x0     x1
 ├────────┼────────┤
 │type=00 │bool    │
 └────────┴────────┘
</pre>
</figure>

**Type `01` — favorite slots**:

<figure>
<pre>
  x0     x1   x2   x3   x4   x5   x6
 ├────────┼────┼────┼────┼────┼────┼────┤
 │type=01 │f1.A│f1.B│f2.A│f2.B│f3.A│f3.B│
 └────────┴────┴────┴────┴────┴────┴────┘
</pre>
</figure>

**Type `02` — media info**:

<figure>
<pre>
  x0     x1          x2          x3
 ├────────┼───────────┼───────────┼───────────┤
 │type=02 │activeMedia│validMedia │usbValid   │
 └────────┴───────────┴───────────┴───────────┘
</pre>
</figure>

`activeMedia`: 0 SD, 1 built-in. `validMedia`: 2 internal storage, 3 SD card.
`usbValid`: 0 disabled, 1 enabled.

Invalid selectors on FI026 can return the malformed 7-byte empty frame
`61 42 00 00 80 01 db` rather than a normal error payload.

### `80 10` — `ADDITIONAL_CAMERA_INFO`

Request selector `00`; response:

<figure>
<pre>
  x0       x1           x2           x3
 ├──────────┼────────────┼────────────┼────────────┤
 │reserved  │batteryType │colorVar    │printerCpu  │
 └──────────┴────────────┴────────────┴────────────┘
</pre>
</figure>

`printerCpu`: 0 `ST_MICRO`, 1 `RENESAS`, 2 `iCATCH_K33`. FI026 example:
batteryType=2, colorVariation=4, CPU=`iCATCH_K33`.

### `80 11` — `PARAMETER_RW`

<figure>
<pre>
  x0       x1       x2    x3    x4    x5
 ├──────────┼────────┼─────┼─────┼─────┼─────┤
 │type id   │mode    │dt0  │dt1  │dt2  │dt3  │
 └──────────┴────────┴─────┴─────┴─────┴─────┘
</pre>
</figure>

`mode`: 0 read current, 1 read factory, 2 write current. Response payload is
`type id, dt0..dt3` (5 bytes).

#### Parameters

| ID | Name | Values / notes |
|---:|---|---|
| 0 | `AUTO_POWER_OFF` | 0 OFF, 1 TWO_MINUTES, 2 FIVE_MINUTES |
| 1 | `LED_AT_START_UP` | 0 GRADIENT, 1 WARM, 2 COLD, 3 WHITE |
| 2 | `AUTOMATIC_PICTURE_DELETION` | 0 INVALID, 1 EFFECTIVENESS |
| 3 | `VOLUME_SETTING` | dt0 operation, dt1 shutter, dt2 startup, dt3 reproduction; levels 1..3 |
| 4 | `POWER_ON_SOUND_TYPE` | 1..3 (`SOUND_1..3`) |
| 5 | `VOICE_SHUTTER_SOUND_TYPE` | 0 OFF, 255 RANDOM, else slot |
| 6 | `BGM_SOUND_TYPE` | 0 OFF, 1..6 BGM slot |
| 7 | `DATE_PRINT_SETTING` | 0 OFF, 1 ON |
| 8 | `DATE_PRINT_ORDER_SETTING` | 0 YYYYMMDD, 1 DDMMYYYY, 2 MMDDYYYY |
| 9 | `THREED_LUT_PRINT_SETTING` | 0 OFF, 1 ON |
| 10 | `TRANSFER_FORMAT` | 0 MINI_VERTICAL, 1 MINI_HORIZONTAL, 2 SQUARE, 3 WIDE |
| 11 | `FLASH_SETTING` | 0 AUTO, 1 ON, 2 OFF (capture flash mode; not a torch switch) |
| 12 | `EXPOSURE_SETTING` | 0..6 = 0..+2 EV in 1/3 steps; 129..134 = -1/3..-2 EV |
| 14 | `LONG_INTERVAL_SHOOT_TIME` | 0..3 = 15/30/45/60 min; 255 OTHER |
| 16 | `SHORT_INTERVAL_SHOOT_TIME` | 0..3 = 6/15/30/60 s; 255 OTHER |
| 17 | `VOICE_LANGUAGE_SETTINGS` | dt0 language 0..8, dt1 profile |
| 18 | `DELETE_ORIGINAL_IMAGE_AFTER_TRANSFER` | 0 OFF, 1 ON |
| 28 | `FILM_FORMAT` | 0 MINI, 1 SQ, 2 WIDE, 255 NONE (Pal 2 only) |
| 29 | `GIF_SHOT_NUMBER` | Pal 2 only |
| 30 | `STILL_GIF_SWITCH` | 0 STILL_MODE, 1 GIF_MODE (Pal 2 only) |

FI026 supports IDs `0..12`, `14`, `16`, `17`, `18`; IDs `28/29/30` are
unsupported. A full scan `0..255` found no hidden parameters.

App read-all order (Bo26): `0,1,2,3,4,5,6,7,8,9,10,11,12,14,16,17,18`.
Bo54 order: `0,7,8,11,12,18,28,29,30`.

### `80 12` — `TIME_SETTING`

<figure>
<pre>
  x0       x1 .. x14
 ├──────────┼────────────────────────────┤
 │02        │ "YYYYMMDDhhmmss" (ASCII)   │
 └──────────┴────────────────────────────┘
</pre>
</figure>

14 ASCII characters, no separators. Response echoes the set time or empty.

### `80 13` — `SW_INFORMATION`

Request empty; response at least 4 bytes:

<figure>
<pre>
  x0        x1   x2   x3
 ├───────────┼────┼────┼────┤
 │flags      │ 00 │ 00 │ 00 │
 └───────────┴────┴────┴────┘
</pre>
</figure>

Bit 3 (`0x08`) of `flags` = lever detected. FI026 example payload `10 00 00 00`
→ flags `0x10`, leverDetected=false.

### `80 14` — `CAMERA_LED_PATTERN_SETTING` (undocumented FI026)

The Android app sends `ColorSettingsRequest` to `30 01`; FI026 accepts it there
but has no physical effect. The actual camera **status RGB LED** (round lamp near
the power button) is driven by the undocumented `80 14` handler (confirmed in
firmware dispatcher). This does not drive the separate white flash lamp.

<figure>
<pre>
  x0         x1          x2          x3        x4 .. x4+3*n
 ├────────────┼───────────┼───────────┼───────────┼────────────────────┤
 │patternMode │colorCount │time/10 ms │repeat     │ BGR24 colour(s)    │
 └────────────┴───────────┴───────────┴───────────┴────────────────────┘
</pre>
</figure>

* `patternMode`: 0 NORMAL, 1 ON_PRINT, 2 ON_PRINT_COMPLETION, 3 PATTERN_SWITCH.
* `colorCount`: 1..100. Each colour is 3 bytes in **BGR** order.
* `time/10 ms`: 1..100 (frame time 10..1000 ms).
* `repeat`: 0 = once, 255 = long-running.
* FI026 examples: red `00 01 64 ff 00 00 ff`; green
  `00 01 64 ff 00 ff 00`; cyan `00 01 64 ff ff ff 00`.
