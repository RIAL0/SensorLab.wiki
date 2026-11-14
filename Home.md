# SensorLab

**A hardware exploration toolkit for the M5Stack Cardputer ADV.**

SensorLab turns the Cardputer ADV into a pocket instrument: it shows what the radios can hear, what
the sensors measure, and what the board itself is made of. It is a single firmware image that
installs from the SD card with [M5Launcher](https://github.com/bmorcelli/Launcher).

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/menu-17-tools-v2.png" width="720" alt="SensorLab main menu">

## Start here

- [[Installation]]: what you need and how to install with M5Launcher
- [[Controls]]: the keys that work everywhere
- [[FAQ]]: common questions and fixes
- [Latest release](https://github.com/RIAL0/SensorLab/releases/latest) and [changelog](https://github.com/RIAL0/SensorLab/blob/main/CHANGELOG.md)

## Tools

| # | Tool | What it does |
|---|---|---|
| 1 | [WiFi Scan](https://github.com/RIAL0/SensorLab/wiki/WiFi-Scan) | Lists every 2.4 GHz access point in range, including hidden ones. |
| 2 | [WiFi Monitor](https://github.com/RIAL0/SensorLab/wiki/WiFi-Monitor) | A receive-only view of traffic on the air. |
| 3 | [BLE Scan](https://github.com/RIAL0/SensorLab/wiki/BLE-Scan) | Lists Bluetooth LE devices that are advertising and decodes what they broadcast. |
| 4 | [Signal Hunt](https://github.com/RIAL0/SensorLab/wiki/Signal-Hunt) | A fox hunt for one transmitter. |
| 5 | [Mic Spectrum](https://github.com/RIAL0/SensorLab/wiki/Mic-Spectrum) | A 1024-point spectrum analyser at 16 kHz with three views. |
| 6 | [Sound Player](https://github.com/RIAL0/SensorLab/wiki/Sound-Player) | Plays WAV files from the SD card. |
| 7 | [IMU Motion](https://github.com/RIAL0/SensorLab/wiki/IMU-Motion) | Live accelerometer and gyroscope data from the BMI270 in three views. |
| 8 | [File Manager](https://github.com/RIAL0/SensorLab/wiki/File-Manager) | A file manager for the microSD card. |
| 9 | [Text Editor](https://github.com/RIAL0/SensorLab/wiki/Text-Editor) | Views and edits plain-text files (`.txt`, `.md`, `.csv`, `.json`, `.conf` and similar) up to 48 KB, with light colouring for Markdown headings, lists and quotes. |
| 10 | [IR Sender](https://github.com/RIAL0/SensorLab/wiki/IR-Sender) | Sends test infrared frames in common remote-control formats. |
| 11 | [Battery](https://github.com/RIAL0/SensorLab/wiki/Battery) | Cell voltage, percentage, a charging / on battery / full indicator, minimum and maximum, the trend in mV per minute, an estimate of time left, and a 16-minute graph. |
| 12 | [Chip Info](https://github.com/RIAL0/SensorLab/wiki/Chip-Info) | A scrollable report on the ESP32-S3. |
| 13 | [GPIO Pins](https://github.com/RIAL0/SensorLab/wiki/GPIO-Pins) | Every ESP32-S3 pin with its job on the Cardputer ADV, whether it is brought out to a connector, and its live state. |
| 14 | [I2C Scan](https://github.com/RIAL0/SensorLab/wiki/I2C-Scan) | Scans the internal I2C bus and the Grove port every 3 seconds and names what answers. |
| 15 | [Keys + Speaker](https://github.com/RIAL0/SensorLab/wiki/Keys-and-Speaker) | Shows the key matrix live, the modifier keys, HID codes and matrix coordinates, and plays a tone for every key. |
| 16 | [Screen](https://github.com/RIAL0/SensorLab/wiki/Screen) | Panel information and test patterns. |
| 17 | [Settings](https://github.com/RIAL0/SensorLab/wiki/Settings) | Preferences that are remembered across restarts, plus housekeeping actions. |

## Reference

- [[Files on the SD card|Files-on-the-SD-card]]
- [[Hardware limits|Hardware-limits]]
- [[Building from source|Building-from-source]]
- [[Responsible use|Responsible-use]]
