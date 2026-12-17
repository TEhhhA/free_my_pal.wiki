# Image transfer and frame pictures

Enums shared by transfer commands:

* `mediaType`: `0` SD card, `1` built-in/internal, `2` current media.
* `imageType`: `0` thumbnail, `1` main, `2` medium.
* Sequence numbers: u32 BE, starting at `0`, increment by 1 per requested chunk.
* Stop when `chunks * frameSize >= pictureSize`.

## Manual transfer — mode `87`

### `87 00` — `IMAGE_MANUAL_UPLOAD_INFO`

<figure>
<pre>
  x0
 ├──────────┤
 │mediaType │
 └──────────┘
</pre>
</figure>

Response payload `filesCount u32 BE` (4 bytes).

### `87 01` — `IMAGE_MANUAL_UPLOAD_START`

<figure>
<pre>
  x0         x1          x2..x5
 ├────────────┼───────────┼──────────────────┤
 │mediaType   │imageType  │fileIndex u32 BE  │
 └────────────┴───────────┴──────────────────┘
</pre>
</figure>

Response payload (22 bytes):

<figure>
<pre>
  x0..x3              x4..x7            x8..x21
 ├─────────────────────┼─────────────────┼──────────────────────┤
 │pictureSize u32 BE   │frameSize u32 BE │dateStamp 14 ASCII    │
 └─────────────────────┴─────────────────┴──────────────────────┘
</pre>
</figure>

`dateStamp` format `YYYYMMDDhhmmss`.

### `87 02` — `IMAGE_MANUAL_UPLOAD_DATA`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │sequenceNo u32 BE │
 └──────────────────┘
</pre>
</figure>

Response payload:

<figure>
<pre>
  x0..x3              x4 .. end
 ├─────────────────────┼──────────────┤
 │sequenceNo u32 BE    │partialData   │
 └─────────────────────┴──────────────┘
</pre>
</figure>

`partialData` length = frame total length − 12.

### `87 03` — `IMAGE_MANUAL_UPLOAD_END`

Request empty; response empty.

### `87 04` — `IMAGE_MANUAL_UPLOAD_CANCEL`

Request empty; response empty.

## Auto transfer — mode `88`

Used after `LIVE_VIEW_TAKE_PICTURE` on BO26 and for pending captures.

### `88 00` — `IMAGE_AUTO_UPLOAD_INFO`

Request empty. Response payload `dbIndex u32 BE` (4 bytes). May return
`CAMERA_BUSY` while the camera is processing a shot.

### `88 01` — `IMAGE_AUTO_UPLOAD_START`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │dbIndex u32 BE    │
 └──────────────────┘
</pre>
</figure>

Response starts with the same `pictureSize u32`, `frameSize u32`,
`dateStamp[14]` as manual START, followed by model-specific metadata:

**BO26 / instax Pal** (payload 27 bytes):

<figure>
<pre>
  x22        x23               x24        x25..x26
 ├────────────┼─────────────────┼──────────┼──────────────────┤
 │shootingMode│shootingEventType│groupShots│imageGroupId i16 BE│
 └────────────┴─────────────────┴──────────┴──────────────────┘
</pre>
</figure>

* `shootingMode`: 0 `NO_INTERVEL`, 1 `INTERVEL`.
* `shootingEventType`: 0 `BUTTON`, 1 `APP_REMOTE_SHUTTER`, 2 `AUTO_TIME_INTERVEL`,
  3 `AUTO_FACE_DETECT`.

**BO54 / instax Pal 2** (payload 30 bytes):

<figure>
<pre>
  x22       x23          x24          x25..x26        x27        x28        x29
 ├──────────┼────────────┼────────────┼───────────────┼──────────┼──────────┼──────────┤
 │reserved  │recordEvent │totalShots  │imageGroupId   │effectsNo │filmFormat│shotNumber│
 │          │0 STILL/1 GIF│           │i16 BE         │          │0 MINI/1 SQ/2 WIDE│
 └──────────┴────────────┴────────────┴───────────────┴──────────┴──────────┴──────────┘
</pre>
</figure>

### `88 02` — `IMAGE_AUTO_UPLOAD_DATA`

Request `sequenceNo u32 BE`; response `sequenceNo u32 BE + partialData`.

### `88 03` — `IMAGE_AUTO_UPLOAD_END`

Request empty; response empty.

### `88 04` — `IMAGE_AUTO_UPLOAD_CANCEL`

Request empty; response empty.

### `88 05` — `IMAGE_AUTO_UPLOAD_COMPLETE`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │dbIndex u32 BE    │
 └──────────────────┘
</pre>
</figure>

Acknowledge/delete pending item after successful transfer.

### `88 06` — `IMAGE_AUTO_UPLOAD_GET_IMAGE_INFO`

<figure>
<pre>
  x0
 ├──────┤
 │kind  │
 └──────┘
</pre>
</figure>

Response:

<figure>
<pre>
  x0     x1..x7
 ├────────┼──────────────┤
 │kind    │imageNumber   │  7 bytes ASCII
 └────────┴──────────────┘
</pre>
</figure>

App-defined but **FI026 firmware does not implement `88 06`** (`SID_NOT_SUPPORTED`).

## Frame picture — mode `83`

Used to upload frame overlay images from app to camera. FI026 supports only
`00..02`; app `03/04` (`FRAME_PICTURE_NAME_SETTING/GET`) are unsupported.

### `83 00` — `FRAME_PICTURE_DOWNLOAD_START`

<figure>
<pre>
  x0          x1       x2         x3   x4..x7
 ├─────────────┼────────┼──────────┼────┬───────────────┤
 │pictureType  │frameNo │frameType │ 00 │imageSize u32  │
 └─────────────┴────────┴──────────┴────┴───────────────┘
</pre>
</figure>

### `83 01` — `FRAME_PICTURE_DOWNLOAD`

<figure>
<pre>
  x0..x3              x4 .. end
 ├─────────────────────┼──────────────┤
 │sequenceNo u32 BE    │partialData   │
 └─────────────────────┴──────────────┘
</pre>
</figure>

### `83 02` — `FRAME_PICTURE_DOWNLOAD_END`

Request empty; response empty.

Firmware target files: `B:\FRAME_IMAGE_MASK_L.JPG`,
`B:\FRAME_IMAGE_MASK_S.JPG`, `B:\FRAME_IMAGE_PICTURE_S.JPG`,
`B:\FRAME_IMAGE_PICTURE_L.JPG`.

### `83 03` / `83 04` — name set/get

App payload for set: `frameNo u8`, `nameLen u8`, ASCII name. Not handled by
FI026 firmware.
