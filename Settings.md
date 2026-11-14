# Settings

Tool 17 of 17 in the main menu.

Preferences that are remembered across restarts, plus housekeeping actions.

| Setting | Choices |
|---|---|
| Screen brightness | 6% to 100% |
| Dim when idle | never, 15 s, 30 s, 1 min, 2 min (default), 5 min |
| Screen off when idle | never (default), 1, 2, 5, 10 or 30 min |
| Mic gain (default) | 0 to +30 dB; the level Mic Spectrum starts with |
| Sound volume | default volume for the Sound Player and Signal Hunt |

| Action | What it does |
|---|---|
| USB drive mode (SD card) | Shows the microSD card to a computer as a USB drive over the USB-C port. Leaving the mode restarts the Cardputer |
| Delete log files | Removes every numbered `.csv` and `.txt` file SensorLab created in `/SensorLab`, after confirmation |
| Delete recordings | Removes every `rec_NNNN.wav`, after confirmation |
| Reset settings | Back to the defaults |
| About | Version and where data is kept |

| Key | Action |
|---|---|
| `;` `.` | Select a row |
| `,` `/` | Change the value |
| `Enter` | Change the value, or run the action |

Any key wakes a dimmed screen. When the screen is off, the first key press only wakes it. Signal
Hunt and the Sound Player keep the screen on while they are tracking or playing. Delete actions
never touch your notes, `ble_names.csv` or `oui.csv`.

USB drive mode is slow, because the card is connected over SPI: expect it to suit small files, not
large copies. Eject the drive on the computer before leaving the mode.

---
[[< Screen|Screen]] &nbsp;|&nbsp; [[All tools|Home#tools]]
