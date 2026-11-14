# Hardware limits

- **WiFi is 2.4 GHz only.** The ESP32-S3 cannot see 5 GHz or 6 GHz networks.
- **No battery fuel gauge.** The ADV exposes only the cell voltage, so the percentage, trend and
  time left are estimates from voltage. The charging indicator is certain when a USB host
  (computer) is connected and inferred from the voltage when a plain charger is used, which can
  take around 30 seconds to settle.
- **Microphone and speaker share one audio bus**, so the speaker is silent while Mic Spectrum is
  open.
- **Distances are rough.** Every distance shown is an order-of-magnitude estimate from signal
  strength.
- **File dates.** The Cardputer has no real-time clock, so files SensorLab creates carry no
  meaningful date.
- **SD card report.** Speed class, volume label and wear data are not available.
- **Expansion header labels.** Internal pin assignments come from M5Stack's libraries. The labels
  for the 14-pin EXT header in the GPIO tool should be checked against the board's silkscreen
  before wiring anything to those pins.
