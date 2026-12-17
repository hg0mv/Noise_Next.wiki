# Noise Next

**HF noise floor logger for the Yaesu FT-891** – free software for Linux and Windows.

Noise Next steps through a list of quiet frequencies, one per band, reads the radio's S-meter on each and records the noise floor. It can run for hours or days. The graphs show when and on which band the noise goes up, which helps you find interference (RFI): a solar inverter, a plasma TV, a switching power supply, LED lighting.

**The program only receives. It never transmits.**

![Timeline view](https://github.com/hg0mv/Noise_Next/blob/main/docs/screenshot-timeline.png?raw=true)

## Where to start

| If you want to… | Read |
|---|---|
| install the program | [[Installation]] |
| see results in five minutes | [[Quick Start]] |
| pick good frequencies | [[Choosing Channels]] |
| learn the screen and the keys | [[Using Noise Next]] |
| track down a noise source | [[Finding RFI]] |
| change a setting | [[Settings]] |
| work with the CSV files | [[Log Files]] |
| get exact dBm values | [[S-Meter Calibration]] |
| use another radio (Linux) | [[Hamlib]] |
| solve a problem | [[Troubleshooting]] |

## At a glance

- Up to 16 channels in a cycle (default: one quiet frequency on every band 160–6 m)
- Noise floor = a low percentile of several readings, so a station that happens to transmit does not spoil the value
- Timeline and heatmap views for 1 hour, 6 hours, 24 hours or 7 days
- Daily profile: the noise of every channel by hour of the day, over the last 7 or 14 days
- 24-hour baseline per channel and an alarm when the noise rises above it
- Markers with text: press **M** when you switch something on or off, and compare the noise before and after
- Automatic reconnect when the radio stops answering
- Settings window with a serial port list and a channel editor
- Daily CSV files; the last 14 days are loaded back at start-up
- Receiver settings are fixed while measuring and restored afterwards
- English and Hungarian interface

Noise Next is licensed under the GNU GPL v3.0 or later.