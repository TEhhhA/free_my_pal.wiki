# Effects

Mode `8D`, **instax Pal 2 (FI054) only**. Pal 1 FI026 firmware has no `0x8D`
dispatcher; all effect requests return `SID_NOT_SUPPORTED`.

## `8D 00` — `CURRENT_EFFECTS_GET_ALL`

<figure>
<pre>
  x0        x1
 ├───────────┤
 │setMode    │ 0 current, 1 factory default
 └───────────┘
</pre>
</figure>

Response payload: 6 effect slot bytes (`[u8; 6]`).

## `8D 01` — `CURRENT_EFFECTS_SET`

<figure>
<pre>
  x0       x1
 ├──────────┼──────────┤
 │dst slot  │src slot  │
 └──────────┴──────────┘
</pre>
</figure>

Copies effect `src` into `dst`. Response empty.

## `8D 02` — `CURRENT_EFFECTS_SET_ALL`

<figure>
<pre>
  x0       x1       ...       x5
 ├──────────┼──────────┼─────┼──────────┤
 │effect 0  │effect 1  │ ... │effect 5  │
 └──────────┴──────────┴─────┴──────────┘
</pre>
</figure>

Response empty.

## `8D 07` — `EFFECTS_SET_REMOTE_CAPTURE`

<figure>
<pre>
  x0
 ├────────────┤
 │effectNo    │  live-view / remote-capture filter
 └────────────┘
</pre>
</figure>

Response empty. Also used with `LIVE_VIEW_START` settings.

## `8D 80` — `INFORMATION_GET`

Request empty. Response payload is effect information (raw bytes; not decoded by
the app beyond storage).
