# FAQ and troubleshooting

## Installing

**Launcher says the file is too big, or the install fails.**
SensorLab needs about 1.4 MB of app space. If Launcher's partition layout leaves less than that,
choose a layout with a larger app partition in Launcher's settings and install again.

**How do I get back to Launcher?**
Restart the Cardputer and press a key while Launcher's start screen is showing.

**The start screen says the ADV was not detected.**
SensorLab is written for the Cardputer ADV. On the original Cardputer it still starts, but the
tools that rely on ADV-only parts (the IMU and the ES8311 audio codec) will not work.

## WiFi

**My 5 GHz network is not listed.**
The ESP32-S3 radio is 2.4 GHz only. Networks on 5 GHz or 6 GHz are invisible to it.

**"Find devices on this network" shows only the router and the Cardputer.**
That is normal on guest and public networks, which stop clients from seeing each other. The same
isolation can make the router and internet pings fail while the DNS lookup still works.

**I cannot join my office network.**
Networks that ask for a username and a password (WPA2-Enterprise) are not supported.

## Bluetooth

**Why do most devices have no name?**
A phone's Bluetooth list gets most names from Bluetooth Classic, from devices it has already
paired with, or by connecting. A BLE scanner only sees what a device broadcasts, and many devices,
including every Apple device, broadcast no name. See [[BLE Scan]] for the labels SensorLab builds
instead.

**How do I find my own device among dozens of others?**
Hold it next to the Cardputer, press `F` in [[BLE Scan]] until the *near* filter is active, then
tag it with `T`. After that, the *my tags* filter shows only the devices you named.

**My tag disappeared after a while.**
Phones, watches and earbuds change their Bluetooth address every 15 minutes or so, on purpose.
A tag follows the address, so it is lost when the address changes. Devices with a fixed address
keep their tag permanently in `/SensorLab/ble_names.csv`.

**Signal Hunt says SIGNAL LOST.**
Either you moved out of range, or the device changed its address. Go back to the list and pick it
again.

## Audio

**My recording is very quiet.**
Raise the microphone gain with `;` in [[Mic Spectrum]] before recording. On playback, the
[[Sound Player]] brings quiet files up to full level automatically; `G` changes the gain by hand.

**There is no sound while Mic Spectrum is open.**
The microphone and the speaker share one audio bus, so the speaker is off while the microphone is
in use.

**A WAV file will not play.**
The player handles uncompressed PCM, 8 or 16 bit, mono or stereo. MP3 files, compressed WAV and
24 or 32 bit WAV are not supported.

## Files and text

**How do I move the cursor in the Text Editor?**
Hold `Fn` and use `;` `.` `,` `/`. Without `Fn` those keys type their characters. See
[[Text Editor]].

**I cannot leave the keyboard test.**
Press the **G0** button on the side. Every key is under test there, so none of them can exit.

**Files created on the Cardputer have no date.**
The Cardputer has no real-time clock, so SensorLab cannot stamp files with the time.

## Battery

**The percentage jumps around or seems wrong.**
The ADV has no fuel-gauge chip. The percentage is estimated from the cell voltage, which moves with
load and while charging.

**It takes a while to show CHARGING.**
With a computer attached, charging is detected straight away from the USB link. With a plain
charger it is inferred from the voltage rising, which can take around 30 seconds.
