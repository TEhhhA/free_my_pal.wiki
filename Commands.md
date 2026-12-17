# Command index

`mode` / `type` are hex bytes in the frame header. Names follow the Android
`SID.java` enum and firmware `FFProtocol` switches. The same SID is echoed in the
response.

The **Pal 1 firmware** implements only the types listed with a page link below;
other app-defined types return `SID_NOT_SUPPORTED` (or `PARAMETER_ERROR`), except
where noted.

## Mode `00` — information

| Type | Name | Request payload | Response payload |
|---:|---|---|---|
| `00` | `SUPPORT_FUNCTION_AND_VERSION_INFO` | none | 8 version bytes |
| `01` | `DEVICE_INFO_SERVICE` | type u8 `00..05` | type u8, len u8, ASCII string |
| `02` | `SUPPORT_FUNCTION_INFO` | info type u8 `00,01,04,05` | type u8 + struct |
| `10` | `IDENTIFY_INFORMATION` | type u8 `00..03` | type u8, len u8, value |

Details: [[Information]].

## Mode `01` — system control

| Type | Name | Request payload | FI026 |
|---:|---|---|---|
| `00` | `SHUT_DOWN` | none | supported |
| `01` | `RESET` | pattern u8 | supported (careful) |
| `02` | `AUTO_SLEEP_SETTINGS` | mode u8 + four u16 BE | supported |
| `03` | `BLE_CONNECT` | version/config bytes | supported |
| `05` | `USB_ENABLE` | status u8 | **not supported** |

Details: [[Information]].

## Mode `10` — print image (printer library)

| Type | Name | Purpose |
|---:|---|---|
| `00` | `PRINT_IMAGE_DOWNLOAD_START` | start image upload to printer |
| `01` | `PRINT_IMAGE_DOWNLOAD_DATA` | seq u32 BE + chunk |
| `02` | `PRINT_IMAGE_DOWNLOAD_END` | end transfer |
| `03` | `PRINT_IMAGE_DOWNLOAD_CANCEL` | cancel |
| `80` | `PRINT_IMAGE` | execute print |
| `81` | `REJECT_FILM_COVER` | reject film cover |

Details: [[Printer]].

## Mode `20` — firmware

| Type | Name | Request payload |
|---:|---|---|
| `00` | `FW_DOWNLOAD_START` | fileSize u32 BE + writeAddr u32 BE |
| `01` | `FW_DOWNLOAD_DATA` | seq u32 BE + chunk |
| `02` | `FW_DOWNLOAD_END` | none |
| `03` | `FW_UPGRADE_EXIT` | none |
| `10` | `FW_PROGRAM_INFO` | none → i16 BE program number |
| `80` | `FW_DATA_BACKUP` | backup request |
| `81` | `FW_UPDATE_REQUEST` | payload `00` |

Details: [[Firmware]]. Flashing is unsafe and intentionally not wrapped by the CLI.

## Mode `30` — printer originals / LEDs / buttons

| Type | Name | FI026 |
|---:|---|---|
| `00` | `XYZ_AXIS_INFO` | unsupported |
| `01` | `LED_PATTERN_SETTINGS` | accepted; no physical LED effect on FI026 |
| `02` | `AXIS_ACTION_SETTINGS` | unsupported |
| `03` | `LED_PATTERN_SETTINGS_DOUBLE` | unsupported |
| `04` | `POWER_ONOFF_LED_SETTING` | supported (payload mode+value) |
| `05` | `PRINTER_ORIGINALS_LEGACY_SETTING` | firmware handler, app enum absent; live probe OK/empty |
| `06` | `AR_LED_VIBRATION_SETTING` | unsupported on FI026 (previous probe wedged camera) |
| `08` | `FUNCTION_BUTTON_SETTING` | supported |
| `10` | `ADDITIONAL_PRINTER_INFO` | selectors 0/1/2 OK, zero-filled on FI026 |
| `80` | `PRINTER_HEAD_LIGHT_CORRECT_INFO` | unsupported |
| `81` | `PRINTER_HEAD_LIGHT_CORRECT_SETTINGS` | unsupported |

Details: [[Printer]].

## Mode `80` — camera settings / parameters

| Type | Name | Request payload | FI026 |
|---:|---|---|---|
| `00` | `CAMERA_SETTINGS` | flash u8, timer u8, 0, 0 | wrapper/no-op on FI026 for params |
| `01` | `CAMERA_SETTINGS_GET` | type u8 `00/01/02` | supported; invalid selector gives malformed empty frame |
| `10` | `ADDITIONAL_CAMERA_INFO` | selector u8 `00` | supported |
| `11` | `PARAMETER_RW` | type, mode, dt0..dt3 | supported |
| `12` | `TIME_SETTING` | `02` + `YYYYMMDDhhmmss` | supported |
| `13` | `SW_INFORMATION` | none | supported |
| `14` | `CAMERA_LED_PATTERN_SETTING` | ColorSettingsRequest | undocumented FI026 RGB LED command |

Details: [[Camera-Settings]].

## Mode `81` — URL upload

| Type | Name | Request payload |
|---:|---|---|
| `00` | `URL_UPLOAD_INFO` | none |
| `01` | `URL_PICTURE_UPLOAD_START` | dbIndex u32 BE |
| `02` | `URL_PICTURE_UPLOAD` | sequenceNo u32 BE |
| `03` | `URL_PICTURE_UPLOAD_END` | none |
| `04` | `URL_AUDIO_UPLOAD_START` | dbIndex u32 BE |
| `05` | `URL_AUDIO_UPLOAD` | sequenceNo u32 BE |
| `06` | `URL_AUDIO_UPLOAD_END` | none |
| `07` | `URL_UPLOAD_ADDRESS` | dbIndex u32 BE |
| `08` | `URL_UPLOAD_DATA_COMPLETE` | dbIndex u32 BE + flags u8 |

Firmware FI026 supports types `00..08`; details: [[URL-Upload]].

## Mode `82` — live view / post view

| Type | Name | Request payload |
|---:|---|---|
| `00` | `LIVE_VIEW_START` | `00` |
| `01` | `LIVE_VIEW_RECEIVE` | none |
| `02` | `LIVE_VIEW_STOP` | `00` |
| `10` | `LIVE_VIEW_TAKE_PICTURE` | `00` |
| `20` | `POST_VIEW_UPLOAD_START` | none |
| `21` | `POST_VIEW_UPLOAD` | sequenceNo u32 BE |
| `22` | `POST_VIEW_UPLOAD_END` | none |
| `30` | `POST_VIEW_PRINT` | none |

Details: [[Liveview]].

## Mode `83` — frame picture

| Type | Name | FI026 |
|---:|---|---|
| `00` | `FRAME_PICTURE_DOWNLOAD_START` | supported |
| `01` | `FRAME_PICTURE_DOWNLOAD` | supported |
| `02` | `FRAME_PICTURE_DOWNLOAD_END` | supported |
| `03` | `FRAME_PICTURE_NAME_SETTING` | unsupported |
| `04` | `FRAME_PICTURE_NAME_GET` | unsupported |

Details: [[Image-Transfer]].

## Mode `84` — camera logs

`00/01/02` subtotal start/data/clear · `03/04/05` date log start/data/clear ·
`06/07/08` filter log start/data/clear · `09/0A/0B` record-date log start/data/clear.

Details: [[Camera-Log]].

## Mode `85` — camera commands

| Type | Name | Request payload |
|---:|---|---|
| `00` | `CHECK_CAMERA_STATUS` | none → status u8 |
| `01` | `EXECUTE_CAMERA_COMMAND` | command u8 + 8 params |

Details: [[Camera-Command]].

## Mode `86` — sound control

| Type | Name | Request payload |
|---:|---|---|
| `00` | `SOUND_PLAY_STATUS` | none |
| `01` | `SOUND_DOWNLOAD_START` | category, number, `00 00 00`, fileSize u32 BE |
| `02` | `SOUND_DOWNLOAD` | sequenceNo u32 BE + padded chunk |
| `03` | `SOUND_DOWNLOAD_END` | none |
| `04` | `SOUND_DOWNLOAD_CANCEL` | none |
| `05` | `SOUND_PLAY_START` | category, number, repeat, `00` |
| `06` | `SOUND_PLAY_STOP` | none |

Details: [[Sound]].

## Mode `87` — manual image upload (camera → app)

| Type | Name | Request payload |
|---:|---|---|
| `00` | `IMAGE_MANUAL_UPLOAD_INFO` | media u8 → count u32 BE |
| `01` | `IMAGE_MANUAL_UPLOAD_START` | media, imageType, fileIndex u32 BE |
| `02` | `IMAGE_MANUAL_UPLOAD_DATA` | sequenceNo u32 BE |
| `03` | `IMAGE_MANUAL_UPLOAD_END` | none |
| `04` | `IMAGE_MANUAL_UPLOAD_CANCEL` | none |

Details: [[Image-Transfer]].

## Mode `88` — auto image upload (camera → app)

| Type | Name | Request payload | FI026 |
|---:|---|---|---|
| `00` | `IMAGE_AUTO_UPLOAD_INFO` | none → dbIndex u32 BE | supported |
| `01` | `IMAGE_AUTO_UPLOAD_START` | dbIndex u32 BE | supported |
| `02` | `IMAGE_AUTO_UPLOAD_DATA` | sequenceNo u32 BE | supported |
| `03` | `IMAGE_AUTO_UPLOAD_END` | none | supported |
| `04` | `IMAGE_AUTO_UPLOAD_CANCEL` | none | supported |
| `05` | `IMAGE_AUTO_UPLOAD_COMPLETE` | dbIndex u32 BE | supported |
| `06` | `IMAGE_AUTO_UPLOAD_GET_IMAGE_INFO` | kind u8 → kind + 7-byte number | **unsupported** |

Details: [[Image-Transfer]].

## Mode `89` — interval record control

| Type | Name | Request payload |
|---:|---|---|
| `00` | `INTERVAL_RECORD_STATUS` | none |
| `01` | `INTERVAL_RECORD_START` | type u8 (`0` long, `1` short, `FF` off) + `00 00 00` |
| `02` | `INTERVAL_RECORD_STOP` | none |

App enum spells this `INTERVEL_RECORD_*`; firmware calls it
`Interval_Record_Control`. Details: [[Interval-Record]].

## Mode `8D` — effects (Pal 2 only)

| Type | Name | Request payload |
|---:|---|---|
| `00` | `CURRENT_EFFECTS_GET_ALL` | mode u8 (`0` current, `1` default) |
| `01` | `CURRENT_EFFECTS_SET` | dst u8, src u8 |
| `02` | `CURRENT_EFFECTS_SET_ALL` | effect bytes |
| `07` | `EFFECTS_SET_REMOTE_CAPTURE` | effect u8 |
| `80` | `INFORMATION_GET` | none |

FI026 firmware has no `0x8D` dispatcher: all return `SID_NOT_SUPPORTED`.
Details: [[Effects]].
