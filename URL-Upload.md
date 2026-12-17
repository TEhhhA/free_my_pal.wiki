# URL upload

Mode `81`. Used by the **SoundCheki / printed-image upload** flow: device sends
image and audio data to the app, then supplies a URL and completion flags.
The Pal 1 firmware supports the full `00..08` family, even though the normal
camera UI uses it only with compatible services.

## `81 00` — `URL_UPLOAD_INFO`

Request empty. Response payload (25 bytes):

<figure>
<pre>
  x0       x1 .. x20              x21..x24
 ├──────────┼──────────────────────┼────────────────┤
 │flags     │fileName (UTF-8, 20)  │dbIndex u32 BE  │
 └──────────┴──────────────────────┴────────────────┘
</pre>
</figure>

`flags`: bit0 image available, bit1 audio available, bit2 address available,
bit3 print image available.

## `81 01` — `URL_PICTURE_UPLOAD_START`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │dbIndex u32 BE    │
 └──────────────────┘
</pre>
</figure>

Response:

<figure>
<pre>
  x0          x1..x4           x5..x8
 ├─────────────┼────────────────┼────────────────┤
 │pictureType  │pictureSize u32 │frameSize u32   │
 └─────────────┴────────────────┴────────────────┘
</pre>
</figure>

`pictureType`: 0 none, 1 BMP, 2 JPEG, 4 PNG, 16 line-order.

## `81 02` — `URL_PICTURE_UPLOAD`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │sequenceNo u32 BE │
 └──────────────────┘
</pre>
</figure>

Response: `sequenceNo u32 BE` + data bytes (`frame total length - 12`). Repeat
while `sequenceNo * frameSize < pictureSize`.

## `81 03` — `URL_PICTURE_UPLOAD_END`

Request empty; response empty.

## `81 04` — `URL_AUDIO_UPLOAD_START`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │dbIndex u32 BE    │
 └──────────────────┘
</pre>
</figure>

Response:

<figure>
<pre>
  x0          x1..x4          x5..x8
 ├─────────────┼───────────────┼────────────────┤
 │audioType    │audioSize u32  │frameSize u32   │
 └─────────────┴───────────────┴────────────────┘
</pre>
</figure>

`audioType`: 0 none, 1 WAV.

## `81 05` — `URL_AUDIO_UPLOAD`

Same as picture data: request `sequenceNo u32 BE`; response `sequenceNo u32 BE`
+ audio bytes.

## `81 06` — `URL_AUDIO_UPLOAD_END`

Request empty; response empty.

## `81 07` — `URL_UPLOAD_ADDRESS`

<figure>
<pre>
  x0..x3
 ├──────────────────┤
 │dbIndex u32 BE    │
 └──────────────────┘
</pre>
</figure>

Response:

<figure>
<pre>
  x0      x1 .. x1+len
 ├─────────┼──────────────┤
 │len u8   │URL string    │
 └─────────┴──────────────┘
</pre>
</figure>

## `81 08` — `URL_UPLOAD_DATA_COMPLETE`

<figure>
<pre>
  x0..x3             x4
 ├────────────────────┼─────────┤
 │dbIndex u32 BE      │flags    │
 └────────────────────┴─────────┘
</pre>
</figure>

`flags`: bit0 image, bit1 audio, bit2 address, bit3 print image.
Normal (non-SoundCheki) upload sets print-image bit; SoundCheki sets image,
audio and address bits.
