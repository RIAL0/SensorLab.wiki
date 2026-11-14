# Installation

## Hardware

| | |
|---|---|
| Board | M5Stack **Cardputer ADV** (StampS3A, ESP32-S3, 8 MB flash) |
| Display | 1.14" ST7789V2, 240 x 135 |
| Used by SensorLab | WiFi 2.4 GHz, Bluetooth LE, ES8311 audio codec (mic + speaker), BMI270 IMU, TCA8418 keyboard, IR LED, RGB LED, microSD, battery voltage |
| microSD | Optional, FAT32. Needed for recording, logging, the File Manager, the Text Editor and the Sound Player |

SensorLab is written for the **ADV**. On the original Cardputer it starts and warns that the ADV
was not detected; tools that depend on ADV-only parts (the IMU, the ES8311 codec) will not work.

## Install

### With M5Launcher (recommended)

1. Download `SensorLab-CardputerADV-vX.Y.bin` from the [latest release](https://github.com/RIAL0/SensorLab/releases/latest), or from the [`release`](https://github.com/RIAL0/SensorLab/blob/main/release) folder.
2. Copy it to the microSD card.
3. Start the Cardputer in Launcher, open **SD**, select the file and choose **Install**.

Launcher's WebUI upload works too. To return to Launcher, reboot and press a key on its start
screen.

### Over USB from source

```bash
pio run -t upload
```

This flashes SensorLab as the only firmware on the device, replacing Launcher.
