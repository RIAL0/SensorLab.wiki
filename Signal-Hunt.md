# Signal Hunt

Tool 4 of 16 in the main menu.

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/signal-hunt.jpg" width="360" alt="Signal Hunt">

A fox hunt for one transmitter. Pick a WiFi access point or a BLE device from a live list, lock on,
and walk: the screen shows a large signal reading, a warmer / colder indicator, a strength bar with
a peak marker and the last minute as a graph, while Geiger-style clicks speed up and rise in pitch
as you get closer.

| Screen | Key | Action |
|---|---|---|
| Target list | `;` `.` | Move through the list |
| Target list | `Tab` or `,` `/` | Switch between WiFi networks and BLE devices |
| Target list | `Enter` | Lock on to the selected target |
| Target list | `F` | BLE list filter: all, my tags, near, named, no Apple |
| Target list | `X` | Clear the list |
| Target list | `M` | Sound on / off |
| Tracking | `M` or `Space` | Sound on / off |
| Tracking | `;` `.` | Volume up / down |
| Tracking | `0` | Reset the peak marker |
| Tracking | `` ` `` | Back to the target list |

The antenna is not directional: the tool tells you stronger or weaker, not which way. BLE devices
that rotate their address (most phones and earbuds) are lost when the address changes and have to
be picked again.

---
[[< BLE Scan|BLE-Scan]] &nbsp;|&nbsp; [[All tools|Home#tools]] &nbsp;|&nbsp; [[Mic Spectrum >|Mic-Spectrum]]
