# Bluetooth transports

## instax Pal FI026 / BO26 — Bluetooth Classic SPP

* Advertised name: `INSTAX-<serial> (ANDROID)` (e.g. `INSTAX-60105153 (ANDROID)`).
* Address example: `88:B4:36:C1:78:A0`.
* Profile: RFCOMM/SPP UUID `00001101-0000-1000-8000-00805F9B34FB`.
* Insecure RFCOMM socket on Android (`createInsecureRfcommSocketToServiceRecord`).
* Channel discovered by SDP; the tested FI026 uses **RFCOMM channel 6**. If SDP
  fails, channel 6 is the reliable fallback.
* Raw byte stream; frames are delimited by their own 16-bit length field.

## instax Pal 2 FI054 / BO54 — BLE GATT

* Advertised name: `INSTAX-<serial> (IOS/BLE)` (Pal 1 BLE interface uses
  `INSTAX-<serial> (IOS)` and a different address, e.g. `FA:AB:BC:C1:78:A0`).
* Service UUID: `70954782-2d83-473d-9e5f-81e1d02d5273`
* Write characteristic (`OPTX`): `70954783-2d83-473d-9e5f-81e1d02d5273`
* Notify/read characteristic (`OPRX`): `70954784-2d83-473d-9e5f-81e1d02d5273`
* CCCD: `00002902-0000-1000-8000-00805f9b34fb`
* Writes use `WRITE_TYPE_NO_RESPONSE` and are split into negotiated-MTU chunks.
* Notifications are reassembled using the frame length field before parsing.

## Linux connection behaviour

```
CLI commands ──Unix socket──▶ persistent daemon ──RFCOMM/BLE──▶ camera
                 $XDG_RUNTIME_DIR/instax-pal-<uid>.sock
```

* On FI026 the RFCOMM socket is opened directly with
  `socket(AF_BLUETOOTH=31, SOCK_STREAM, BTPROTO_RFCOMM=3)` + `connect` on
  channel 6. No BlueZ D-Bus profile registration is needed for the data link.
* Pairing uses BlueZ (`bluer`) with an auto-confirming agent. The camera displays
  a passkey confirmation.
* `EACCES`/`Permission denied` on RFCOMM usually means a stale bond or interrupted
  pairing, not missing capabilities. Remove the bond and pair again.
* One request is in flight per connection. A persistent `connect` daemon keeps the
  link alive between CLI commands (important for sound playback and live view),
  and sends a `00 02 01` keepalive every 10 s.
* Response timeout is 20 s by default; `INSTAX_PAL_CAMERA_TIMEOUT_MS` overrides it.
  On timeout the daemon drops the client but keeps the camera connection.
* Transient RFCOMM connect errors retried: timeout, `ECONNRESET`,
  `ECONNREFUSED`, host down, device/resource busy.
