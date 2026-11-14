# Settings

Tool 17 of 17 in the main menu.

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/settings.jpg" width="360" alt="Settings"> <img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/web-files.jpg" width="360" alt="Settings"> <img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/web-screen.jpg" width="360" alt="Settings">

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
| Web mode (WiFi + browser) | Turns the Cardputer into a WiFi access point with a browser interface (see below) |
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

**Web mode.** The Cardputer creates its own password-protected WiFi network and shows the network
name, the password and the address `192.168.4.1` on its screen. Join that network with a phone or
computer and open the address in a browser:

| Page | What you can do |
|---|---|
| Files | Browse the SD card; download, upload (button or drag and drop), rename and delete; create folders and text files |
| Editor | Edit text files up to 64 KB in the browser; CSV files can also be shown as a table; WAV files play and images open in the page |
| Screen | A live view of the Cardputer's screen, with buttons and keyboard keys that act as the Cardputer's keys, and a button to save the picture |
| System | Firmware version, battery, processor, memory and SD card usage, refreshed every few seconds |
| GPIO | Every pin with its function, level and direction, refreshed every 2 seconds |
| WiFi scan | A list of nearby networks with channel, signal and security |
| Settings | The same settings as on the device |

The password is generated once and kept; press `R` on the web mode screen for a new one. `Enter`
stops web mode. `B` leaves it running and returns to the menu, so the other tools can be watched
and controlled from the Screen page; the header then shows `WEB`. The radio is busy being an access
point, so WiFi Scan, WiFi Monitor, BLE Scan and Signal Hunt ask to stop web mode first. Memory is
tight while web mode runs, so heavy tools may respond more slowly. On a phone, switch off mobile data
if the page does not load, because the Cardputer's network has no internet access.

USB drive mode is slow, because the card is connected over SPI: expect it to suit small files, not
large copies. Eject the drive on the computer before leaving the mode.

---
[[< Screen|Screen]] &nbsp;|&nbsp; [[All tools|Home#tools]]
