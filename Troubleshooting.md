# Troubleshooting

## Bluetooth pairing / connection

* **RFCOMM `EACCES` / permission denied**: usually a stale bond or interrupted
  pairing (HCI authentication failure), not missing capabilities. Remove the
  bond, rediscover, pair again (`pair --force` with a passkey-confirming agent).
  No root/capabilities are needed for the RFCOMM client once paired.
* **Classic SPP channel**: use channel 6 for FI026 if SDP lookup is unreliable.
* **BLE (Pal 2)**: ensure service
  `70954782-2d83-473d-9e5f-81e1d02d5273` is visible; writes use `70954783...`,
  notifications `70954784...`.
* **One request at a time**: the protocol allows only one in-flight request.
  Keep the persistent `connect` daemon running and let other CLI commands proxy
  through it. Closing the link cuts sound playback and resets operations.
* The daemon sends a `00 02 01` keepalive every 10 s. Response timeout is 20 s
  (`INSTAX_PAL_CAMERA_TIMEOUT_MS` overrides). On timeout, the client is dropped
  but the camera link is kept.
* **`CAMERA_BUSY` (`02`)**: retry after a delay. `SEQUENCE_ERROR` (`82`) usually
  means out-of-order transfer or a missing start/end.
* **Camera wedged / commands stop responding**: some unsupported or malformed
  probes wedge firmware while RFCOMM stays connected. Power-cycle/wake the
  camera manually. Avoid broad unknown-mode/SID sweeps; in particular `0x30 0x06`
  wedged the FI026 and `0x80 0x01` invalid selectors produce malformed responses.

## Power / battery

* `auto_power_off` parameter 0: 0 OFF, 1 TWO_MINUTES, 2 FIVE_MINUTES.
* Low battery power-off and temperature cutoffs are enforced by firmware.
* `SUPPORT_FUNCTION_INFO` `00 02 01` reports level/capacity/charger state.

## Virtual webcam

* Default `live-view` writes to a v4l2loopback device (first
  `/sys/class/video4linux/videoN` backed by `virtual/video4linux`), otherwise
  falls back to a PipeWire virtual camera (`--pipewire`).
* Firefox/LibreWolf enumerate V4L2 by default (`media.webrtc.camera.allow-pipewire`
  is false by default); select the V4L2 loopback card (e.g. `Instax Pal` after
  running `setup-webcam-name.sh`).
* v4l2loopback `max_openers` can be exhausted by browser processes holding
  leaked FDs; restart the browser or raise `max_openers`.
* If a browser opens the loopback first and locks it to MJPG, the producer adapts
  by scaling/encoding MJPG instead of failing. Starting live-view before
  opening the browser camera list avoids this.
* `exclusive_caps=1` prevents consumers opening the loopback before the producer;
  the setup script uses `exclusive_caps=0`/`max_openers=50` with label
  `Instax Pal`.
* Live-view frames are decoded JPEG (120×160 for Pal 1) converted to YUYV/MJPG;
  CPU cost rises with resolution/consumer format.

## Sound

* Slots are 1-based: voice shutter 1..5, BGM 1..6; slot 0 returns
  `PARAMETER_ERROR`. Built-in files: `STARTUP1..3`, `VS1..5`, `BGM1..6`.
* Uploads are chunked with zero padding to `frameSize`; wait for playback status
  `ACCEPTABLE` before starting download. Default repeat is 0.

## Known firmware quirks

* `0x30 0x01` LED pattern is accepted but does nothing on FI026; use undocumented
  `0x80 0x14` (`CAMERA_LED_PATTERN_SETTING`).
* `0x30 0x05` is accepted with empty `OK` response but has no observable effect
  (no vibration/LED/status change on FI026).
* `0x30 0x06`, `0x01 0x05`, `0x83 03/04`, `0x88 06`, and all `0x8D` effects are
  unsupported on FI026 (firmware lacks handlers or returns SID_NOT_SUPPORTED).
