# Camera logs

Mode `84`. Four log groups:

| Start / data / clear | Log |
|---|---|
| `00 / 01 / 02` | subtotal counters |
| `03 / 04 / 05` | date log |
| `06 / 07 / 08` | filter log |
| `09 / 0A / 0B` | record-date log |

All are chunked with `sequenceNo u32 BE` starting at 0.

## Subtotal logs

`84 00` — `CAMERA_LOG_SUBTOTAL_START`, request empty. Response payload:

<figure>
<pre>
  x0..x3            x4..x7            x8..x11
 ├───────────────────┼─────────────────┼─────────────────┤
 │dataSize u32 BE    │frameSize u32 BE │profileInfo u32  │
 └───────────────────┴─────────────────┴─────────────────┘
</pre>
</figure>

`84 01` — `CAMERA_LOG_SUBTOTAL_DATA`, request `sequenceNo u32 BE`. Response:

<figure>
<pre>
  x0..x3            x4 .. end
 ├───────────────────┼──────────────┤
 │sequenceNo u32 BE  │content       │
 └───────────────────┴──────────────┘
</pre>
</figure>

`84 02` — `CAMERA_LOG_SUBTOTAL_CLEAR`, request empty; response empty.

**BO26 / Pal** subtotal content = 8 bytes:

<figure>
<pre>
  x0..x3                 x4..x7
 ├────────────────────────┼────────────────────────┤
 │cardVersionUPTimes u32  │appVersionUPTimes u32   │
 └────────────────────────┴────────────────────────┘
</pre>
</figure>

**BO54 / Pal 2** content = 20 bytes (10 × u16 BE): cardVersionUPTimes,
appVersionUPTimes, sdCardRecordTimes, internalMediaRecordTimes,
highImageRecordTimes, lowImageRecordTimes, throughModeRecordTimes,
jacketModeRecordTimes, transferLeverOperateTimes, printLeverOperateTimes.

## Filter / record-date logs

Applies to `84 03/04/05` (date), `84 06/07/08` (filter), `84 09/0A/0B`
(record-date).

Start (`03/06/09`) request:

<figure>
<pre>
  x0
 ├────────┤
 │logType │  date: 0 shooting, 1 FC release, 2 print; filter: 0 shooting, 2 print
 └────────┘
</pre>
</figure>

Start response payload (13 bytes):

<figure>
<pre>
  x0       x1..x4           x5..x8           x9..x12
 ├──────────┼────────────────┼────────────────┼────────────────┤
 │logType   │dataSize u32 BE │frameSize u32 BE│num u32 BE      │
 └──────────┴────────────────┴────────────────┴────────────────┘
</pre>
</figure>

Data (`04/07/0A`) request:

<figure>
<pre>
  x0       x1..x4
 ├──────────┼───────────────────┤
 │logType   │sequenceNo u32 BE  │
 └──────────┴───────────────────┘
</pre>
</figure>

Data response:

<figure>
<pre>
  x0       x1..x4            x5 .. end
 ├──────────┼───────────────────┼──────────────┤
 │logType   │sequenceNo u32 BE  │content       │
 └──────────┴───────────────────┴──────────────┘
</pre>
</figure>

Clear (`05/08/0B`) request: `logType u8`; response payload `logType u8`.

## Record-date log record layouts

`record-date` (`09/0A/0B`) type values: 0 shooting date, 1 FC release date,
2 print date.

### Shooting-date records (`type=0`)

**BO26** — 52-byte records:

<figure>
<pre>
  x0..x7        x8..x11          x12..x15         x16..x19       x20..x23      x24..x27
 ├───────────────┼────────────────┼────────────────┼───────────────┼───────────────┼──────────────┤
 │date YYYYMMDD  │manualSingle    │manualContRec   │miniPrnButton  │sqPrnButton    │widePrnButton │
 └───────────────┴────────────────┴────────────────┴───────────────┴───────────────┴──────────────┘
  x28..x31      x32..x35        x36..x39       x40..x43           x44..x47          x48..x51
 ├───────────────┼───────────────┼───────────────┼───────────────────┼─────────────────┼─────────────────┤
 │remoteRecord   │autoShortRec   │autoLongRec    │manualContExecute  │autoShortExecute │autoLongExecute  │
 └───────────────┴───────────────┴───────────────┴───────────────────┴─────────────────┴─────────────────┘
</pre>
</figure>

All fields after date are `u32 BE`.

**BO54** — 20-byte records: `date[8]`, then six u16 BE:
manualSingleRecord, manualContinuousRecord, manualContinuousExecute,
remoteRecord, remoteContinuousRecord, remoteContinuousExecute.

### Print-date records (`type=2`)

**BO26** — 28-byte records:

<figure>
<pre>
  x0..x7        x8..x11        x12..x15     x16..x19     x20..x23     x24..x27
 ├───────────────┼───────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
 │date YYYYMMDD  │printAttempt   │miniPrintOK   │sqPrintOK     │widePrintOK   │3DLutPrintOK  │
 └───────────────┴───────────────┴──────────────┴──────────────┴──────────────┴──────────────┘
</pre>
</figure>

All fields after date are `u32 BE`.

**BO54** — 20-byte records: `date[8]`, then six u16 BE:
connectedPrinterOK, printAttempt, miniPrintOK, sqPrintOK, widePrintOK,
3DLutPrintOK.
