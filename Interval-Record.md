# Interval recording

Mode `89`. App enum spells it `INTERVEL_RECORD_*`; firmware calls it
`Interval_Record_Control`.

Before starting, the app applies `PARAMETER_RW` settings: voice shutter (5), BGM
(6), transfer format (10), flash (11), exposure (12), and long/short interval
time (14/16). See [[Camera-Settings]].

## `89 00` — `INTERVAL_RECORD_STATUS`

Request empty. Response payload (8 bytes):

<figure>
<pre>
  x0        x1           x2        x3              x4..x5        x6..x7
 ├──────────┼────────────┼─────────┼───────────────┼─────────────┼─────────────┤
 │status    │intervalType│reserved │intervalLength │shot i16 BE  │elapsed i16  │
 └──────────┴────────────┴─────────┴───────────────┴─────────────┴─────────────┘
</pre>
</figure>

`status`: 0 `ACCEPTABLE`, 1 `NOT_ACCEPTABLE`, 2 `PROCESSING`.
`intervalType`: 0 LONG, 1 SHORT, 255 OFF.

## `89 01` — `INTERVAL_RECORD_START`

<figure>
<pre>
  x0             x1   x2   x3
 ├────────────────┼────┬────┬────┤
 │intervalType    │ 00 │ 00 │ 00 │
 └────────────────┴────┴────┴────┘
</pre>
</figure>

`intervalType`: `0` LONG (minutes), `1` SHORT (seconds), `255` OFF.

Examples:

<figure>
<pre>
LONG   41 62 00 0b 89 01 00 00 00 00 c7
SHORT  41 62 00 0b 89 01 01 00 00 00 c6
STOP   41 62 00 07 89 02 ca
STATUS 41 62 00 07 89 00 cc
</pre>
</figure>

## `89 02` — `INTERVAL_RECORD_STOP`

Request empty; response empty.

Poll `89 00` while recording; afterwards fetch pending images with the auto
transfer flow (`88 00..05`) from [[Image-Transfer]].
