# WiFi Scan

Tool 1 of 16 in the main menu.

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/wifi-scan.jpg" width="360" alt="WiFi Scan"> <img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/wifi-channels.jpg" width="360" alt="WiFi Scan">

Lists every 2.4 GHz access point in range, including hidden ones. The list is cumulative: SensorLab
scans one channel at a time and merges the results, greying out networks not heard for 15 seconds
and dropping them after 45.

Per network: SSID, BSSID, vendor, channel and frequency, bandwidth, signal in dBm and percent,
estimated distance, authentication mode, pairwise and group cipher, 802.11 b/g/n support, WPS, FTM,
and the country information the access point advertises. A second view charts how many networks sit
on each channel and names the least used one.

| Key | Action |
|---|---|
| `;` `.` | Move through the list |
| `Enter` | Full detail for the selected network |
| `C` or `,` `/` | Switch between the list and the channel chart |
| `P` | Toggle passive scan (listen for beacons only) |
| `A` | Auto-rescan on / off |
| `R` | Rescan now, when auto-rescan is off |
| `X` | Clear the list |
| `S` | Save the list as CSV |
| `J` | Join the selected network (see below) |

**Join a network (`J`).** For a network you have the password for, SensorLab connects and shows what
is visible from the inside. Open networks join without a password; hidden networks ask for the
name. The password is kept in memory until power-off and is never written to the card.

| Option | Shows |
|---|---|
| Connection details | Access point, channel, signal, security, your IP, subnet mask and prefix, network and broadcast addresses, router, DNS servers, MAC, hostname, router radio vendor |
| Connectivity test | Ping to the router, ping to `1.1.1.1`, a DNS lookup of `example.com`, and a verdict on internet access |
| Find devices on this network | Every device that answers an address request: IP, MAC and vendor, with the router and the Cardputer marked. Networks larger than 254 addresses are limited to your own /24 |
| Disconnect | Leaves the network and returns to scanning |

WPA2-Enterprise (username and password) networks are not supported.

---
[[All tools|Home#tools]] &nbsp;|&nbsp; [[WiFi Monitor >|WiFi-Monitor]]
