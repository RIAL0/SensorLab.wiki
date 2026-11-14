# BLE Scan

Tool 3 of 16 in the main menu.

<img src="https://raw.githubusercontent.com/RIAL0/SensorLab/main/docs/screens/ble-scan.jpg" width="360" alt="BLE Scan">

Lists Bluetooth LE devices that are advertising and decodes what they broadcast: name, address and
address type, signal with minimum and maximum, transmit power, path loss, estimated distance,
advertising type, flags, appearance, observed advertising interval, manufacturer and its payload
(with Apple and Microsoft subtypes and iBeacon decoding), advertised services, service data and the
raw bytes. In the list, **C** marks connectable devices and **P** / **R** a public or random address.

**Why many devices have no name.** A phone's Bluetooth list gets most names from Bluetooth Classic,
from devices it has paired with, or by connecting. A BLE scanner only sees what is broadcast, and
many devices (all Apple devices, for privacy) broadcast no name. SensorLab shows the name when
there is one; otherwise it builds the best label it can from the broadcast: the AirPods or Beats
model, a Swift Pair name, the Windows or Xbox device type, a Fast Pair model code, the advertised
service or appearance, or the manufacturer.

| Key | Action |
|---|---|
| `;` `.` | Move through the list |
| `Enter` | Full detail for the selected device |
| `O` | Sort by signal, most recent, or name |
| `P` | Pause / resume scanning |
| `A` | Active / passive scan |
| `X` | Clear the list |
| `S` | Save the list as CSV |
| `F` | Filter: all, my tags, near (stronger than -60 dBm), named, no Apple, connectable |
| `T` | Tag the selected device with your own name |
| `G` | Connect to the selected device and read it (see below) |

**Finding your own device in a crowd.** Hold it next to the Cardputer and press `F` for the *near*
filter, or use *no Apple* to hide the usual crowd of phones and earbuds. Then tag it with `T`, or
connect with `G`: a successful connection labels the device with the name and model it reports.
Your own tags are marked `*` and labels learned by connecting are marked `+`; both also appear in
Signal Hunt. The *my tags* filter shows only the devices you named yourself, and *no Apple* hides
every Apple device except those. Devices with a fixed address are
remembered in `/SensorLab/ble_names.csv`; phones and earbuds rotate their address every 15 minutes
or so, and their tag lasts only until that happens.

**Connect and read (`G`).** SensorLab connects to the selected device, lists its services and
characteristics, reads every value the device allows (name, model, serial, firmware and hardware
revision, manufacturer, battery level and anything else readable), then disconnects. Choose
"Pair with passkey" for devices that protect their values behind a fixed 6-digit code. Devices that
show a new random code on their own screen while pairing are not supported, and Apple devices
generally refuse.

---
[[< WiFi Monitor|WiFi-Monitor]] &nbsp;|&nbsp; [[All tools|Home#tools]] &nbsp;|&nbsp; [[Signal Hunt >|Signal-Hunt]]
