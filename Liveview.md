# Live view and capture

Mode `82`. The stream is **polled**: the client sends `LIVE_VIEW_RECEIVE` for
every fragment.

## `82 00` — `LIVE_VIEW_START`

Request payload `00`; response empty. Retry on `CAMERA_BUSY` (`02`).

<figure>
<pre>
  x0
 ├────┤
 │ 00 │
 └────┘
</pre>
</figure>

The app checks battery (`00 02 01`) before starting (advisory only).

## `82 01` — `LIVE_VIEW_RECEIVE`

Request payload empty. Response payload:

<figure>
<pre>
  x0           x1        x2..x3          x4 .. x4+len-1
 ├──────────────┼─────────┼───────────────┼────────────────────┤
 │transferType  │frameType│dataLength u16 │imageData (JPEG)    │
 └──────────────┴─────────┴───────────────┴────────────────────┘
</pre>
</figure>

* `transferType`: `00` Frame (more data in current image), `01` FrameEnd (last
  chunk of current JPEG). Append `imageData`; emit accumulated JPEG on FrameEnd.
* `frameType` is ignored by the app parser.
* Total response frame length = `12 + dataLength`.
* `CAMERA_BUSY` (`02`) means poll again later.
* Live-view resolution on Pal 1 is 120×160 JPEG/MJPEG frames.

## `82 02` — `LIVE_VIEW_STOP`

Request payload `00`; response empty.

<figure>
<pre>
  x0
 ├────┤
 │ 00 │
 └────┘
</pre>
</figure>

Always finish an in-flight `LIVE_VIEW_RECEIVE` before sending STOP so the
persistent daemon stays in sync.

## `82 10` — `LIVE_VIEW_TAKE_PICTURE`

Request payload `00`; response empty or `CAMERA_BUSY` (`02`, retry).

<figure>
<pre>
  x0
 ├────┤
 │ 00 │
 └────┘
</pre>
</figure>

### Capture flow after shutter

**instax Pal (BO26 / FI026)**:

1. Send `LIVE_VIEW_TAKE_PICTURE`.
2. Optionally poll battery `00 02 01`, then camera status `00 02 04`.
3. Wait until status payload `autoImageTransferCount != 0`.
4. Run [[Image-Transfer|Image-Transfer]] auto flow:
   `88 00` → `88 01` → `88 02` chunks → `88 03` → `88 05`.
5. Continue live view polling if still active.

**instax Pal 2 (BO54 / FI054)**:

1. Send `LIVE_VIEW_TAKE_PICTURE`.
2. On success run post-view upload: `82 20` → `82 21` chunks → `82 22`.
3. `82 30` can print the captured post-view image.

## Pal 2 post-view upload

### `82 20` — `POST_VIEW_UPLOAD_START`

Request empty. Response:

<figure>
<pre>
  x0           x1..x4          x5..x8
 ├──────────────┼───────────────┼───────────────┤
 │pictureType   │pictureSize u32│frameSize u32  │
 └──────────────┴───────────────┴───────────────┘
</pre>
</figure>

`pictureType`: 1 BMP, 2 JPEG, 4 PNG, 16 line order.

### `82 21` — `POST_VIEW_UPLOAD`

<figure>
<pre>
  x0..x3            x4 .. end
 ├───────────────────┼──────────────┤
 │sequenceNo u32 BE  │partialData   │
 └───────────────────┴──────────────┘
</pre>
</figure>

Increment sequence starting at 0 until `chunks * frameSize >= pictureSize`.

### `82 22` — `POST_VIEW_UPLOAD_END`

Request empty; response empty.

### `82 30` — `POST_VIEW_PRINT`

Request empty; response empty. Printer-side operation.

## Optional live-view settings

Use `PARAMETER_RW` (`80 11`) before `LIVE_VIEW_START` to set:

* `10 TRANSFER_FORMAT` — transfer image format
* `11 FLASH_SETTING` — 0 AUTO / 1 ON / 2 OFF
* `14`/`16` interval times (Pal 2)
* `28 FILM_FORMAT` (Pal 2)
* `8D 07 EFFECTS_SET_REMOTE_CAPTURE` — payload effect no.

See [[Camera-Settings]] and [[Effects]].
