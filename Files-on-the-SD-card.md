# Files on the SD card

SensorLab keeps everything it writes in `/SensorLab/`, numbered in sequence.

| File | Written by |
|---|---|
| `rec_NNNN.wav` | Mic Spectrum recordings |
| `wifi_NNNN.csv` | WiFi Scan |
| `wifimon_NNNN.csv` | WiFi Monitor |
| `ble_NNNN.csv` | BLE Scan |
| `imu_NNNN.csv` | IMU Motion log |
| `batt_NNNN.csv` | Battery log |
| `note_NNNN.txt` | Text Editor new notes |
| `ble_names.csv` | Your BLE device tags |
| `chip_`, `pins_`, `i2c_`, `sdcard_`, `wifi_ap_`, `wifi_dev_`, `ble_dev_`, `ble_gatt_`, `netinfo_`, `netdevices_NNNN.txt` | Saved reports and detail pages |

**Vendor names:** a small table of network-card vendors is built in. For full coverage, add
`/SensorLab/oui.csv` with one `AABBCC,Vendor name` line per vendor prefix.
