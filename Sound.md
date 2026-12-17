# Sound control and registration

Mode `86`. Sound slots are **1-based** for voice shutter (`1..5`) and BGM
(`1..6`); slot `0` is rejected with `PARAMETER_ERROR`.

## `86 00` — `SOUND_PLAY_STATUS`

Request empty. Response payload (4 bytes):

<figure>
<pre>
  x0        x1             x2        x3
 ├───────────┼──────────────┼─────────┼───────────┤
 │status     │category      │number   │reserved   │
 └───────────┴──────────────┴─────────┴───────────┘
</pre>
</figure>

`status`: 0 `ACCEPTABLE`, 1 `NOT_ACCEPTABLE`, 2 `PROCESSING`.
`category`: 0 `STARTUP_SOUND`, 1 `VOICE_SHUTTER`, 2 `BACKGROUND_MUSIC`,
3 `RECORD_UPPER_LIMIT_WARNING`, 255 `OTHER`.

## `86 01` — `SOUND_DOWNLOAD_START`

<figure>
<pre>
  x0         x1       x2   x3   x4   x5..x8
 ├────────────┼────────┼────┬────┬────┼───────────────┤
 │category    │number  │ 00 │ 00 │ 00 │fileSize u32 BE│
 └────────────┴────────┴────┴────┴────┴───────────────┘
</pre>
</figure>

Response payload `frameSize u32 BE` (chunk size). Stop playback and wait for
status `ACCEPTABLE` before starting.

## `86 02` — `SOUND_DOWNLOAD`

<figure>
<pre>
  x0..x3              x4 .. end
 ├─────────────────────┼──────────────┤
 │sequenceNo u32 BE    │partialData   │
 └─────────────────────┴──────────────┘
</pre>
</figure>

Upload chunks are padded with zeroes to `frameSize`. Response payload:
`sequenceNo u32 BE` (4 bytes). For `fileSize == 0`, skip DATA and send END.

## `86 03` — `SOUND_DOWNLOAD_END`

Request empty; response empty.

## `86 04` — `SOUND_DOWNLOAD_CANCEL`

Request empty; response empty.

## `86 05` — `SOUND_PLAY_START`

<figure>
<pre>
  x0         x1       x2        x3
 ├────────────┼────────┼─────────┼────┤
 │category    │number  │repeat   │ 00 │
 └────────────┴────────┴─────────┴────┘
</pre>
</figure>

## `86 06` — `SOUND_PLAY_STOP`

Request empty; response empty.

Built-in/uploaded audio lives under `B:\USER_RES\WAV\` and
`B:\USER_RES\WAV_D\` (`STARTUP1..3`, `VS1..5`, `BGM1..6`, `WARNING`); see
[[Filesystem]].
