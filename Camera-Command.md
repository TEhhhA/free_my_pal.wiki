# Camera commands

Mode `85`.

## `85 00` — `CHECK_CAMERA_STATUS`

Request empty. Response payload (4 bytes):

<figure>
<pre>
  x0       x1   x2   x3
 ├───────────┼────┼────┼────┤
 │status     │ 00 │ 00 │ 00 │
 └───────────┴────┴────┴────┘
</pre>
</figure>

`status`: 0 `ACCEPTABLE`, 1 `NOT_ACCEPTABLE`, 2 `PROCESSING`. The app checks this
before executing a command and polls while `PROCESSING`.

## `85 01` — `EXECUTE_CAMERA_COMMAND`

<figure>
<pre>
  x0           x1       x2       x3       x4       x5       x6       x7       x8
 ├──────────────┼────────┼────────┼────────┼────────┼────────┼────────┼────────┼────────┤
 │commandType   │param0  │param1  │param2  │param3  │param4  │param5  │param6  │param7  │
 └──────────────┴────────┴────────┴────────┴────────┴────────┴────────┴────────┴────────┘
</pre>
</figure>

| Command | Value | Parameters |
|---|---:|---|
| `MENU_REST` | 0 | all zero |
| `PICTURE_ERASE` | 1 | erase all: all zero. erase one: `p0=mediaType`, `p1=1`, `p2..p5=fileIndex u32 BE` |
| `MEDIA_FORMAT` | 2 | `p0=mediaType` (0 SD, 1 internal, 2 current) |
| `IMAGE_COPY` | 3 | copy all: `p0=sourceDrive`, `p1=0`. copy one: `p0=sourceDrive`, `p1=1`, `p2..p5=fileIndex u32 BE` |
| `SOUND_REGISTER_RESET` | 4 | reset all: `p0=0`. reset one: `p0=1`, `p1=soundCategory`, `p2..p5=soundIndex u32 BE` |
| `CONTROL_ANIMATION` | 8 | `p0=state` (0 START, 1 STOP), `p1=type` (0 IMAGE_TRANSFER) |

`mediaType` / `soundCategory` use the same values as [[Image-Transfer]] and
[[Sound]].
