# Sound Player

Tool 6 of 16 in the main menu.

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/sound-player.jpg" width="360" alt="Sound Player">

Plays WAV files from the SD card: uncompressed PCM, 8 or 16 bit, mono or stereo, any sample rate.
It opens in `/SensorLab`, where Mic Spectrum saves its recordings.

| Screen | Key | Action |
|---|---|---|
| File list | `;` `.` | Move through the list |
| File list | `Enter` | Play the file, or open the folder |
| File list | `,` | Up one folder |
| File list | `D` | Delete the file (asks first) |
| File list | `A` | Auto-next: continue through the folder |
| Playing | `Space` or `Enter` | Pause / resume |
| Playing | `,` `/` | Seek 5 seconds back / forward |
| Playing | `;` `.` | Volume up / down |
| Playing | `G` | Gain: auto, x1, x2, x4, x8 |
| Playing | `` ` `` | Stop |

Gain is automatic by default: the file is checked first and quiet recordings are raised to full
level, up to 16 times.

---
[[< Mic Spectrum|Mic-Spectrum]] &nbsp;|&nbsp; [[All tools|Home#tools]] &nbsp;|&nbsp; [[IMU Motion >|IMU-Motion]]
