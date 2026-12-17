# instax Pal knowledge base

Reverse-engineered protocol, device and firmware notes for the FUJIFILM **instax Pal**
(`FI026` / BO26) and **instax Pal 2** (`FI054` / BO54).

Sources: Android app `instax_pal_2.0.3.apk` (`com.fujifilm.instaxpal`, VC 262,
`InstaxBluetoothLibrary-v6.0(12)`) and static analysis of Pal 1 firmware
`FW_F112.DAT`.

| Model | App service | Transport |
|---|---|---|
| instax Pal `FI026` / BO26 | `InstaxBo26Service` | Bluetooth Classic RFCOMM/SPP |
| instax Pal 2 `FI054` / BO54 | `InstaxBo54Service` | BLE GATT |

The frame/message layer is identical for both models; only the byte pipe and some
payload fields differ.

## Pages

* [[Bluetooth transports|Bluetooth]]
* [[Frame format and message model|Protocol]]
* [[Command index|Commands]]
* [[Device and hardware|Device]]
* [[Information and system control|Information]]
* [[Camera settings, parameters and LED|Camera-Settings]]
* [[Live view and capture|Liveview]]
* [[Image transfer and frame pictures|Image-Transfer]]
* [[Interval recording|Interval-Record]]
* [[Sound control and registration|Sound]]
* [[Camera logs|Camera-Log]]
* [[Camera commands|Camera-Command]]
* [[Effects|Effects]]
* [[URL upload|URL-Upload]]
* [[Printer, LED and button domains|Printer]]
* [[Firmware and update format|Firmware]]
* [[Factory, debug and test interfaces|Debug-and-Factory]]
* [[Filesystem and assets|Filesystem]]
* [[Troubleshooting|Troubleshooting]]
