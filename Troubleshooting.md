# Troubleshooting

| Problem | What to do |
|---|---|
| The port cannot be opened | Check the port in **Settings**. Windows: use the **Enhanced** COM port. Linux: add your user to the `dialout` group and log in again. Close other programs that use the CAT port (WSJT-X, flrig, loggers). |
| No answer from the radio | The CAT rate in **Settings** must match menu 05-06 CAT RATE. Check that the cable is the USB cable to the radio and that the radio is on. |
| "Connection lost" while logging | The radio stopped answering. Noise Next retries every 10 seconds and continues by itself. If it never comes back: check the cable and the power; on Linux use a `/dev/serial/by-id/...` port, because `/dev/ttyUSB0` may become `/dev/ttyUSB1` after a USB reset. |
| No ports in the Settings list | Linux: is the radio connected and on? Windows: install the CP210x driver. You can also type the port name. |
| Settings cannot be opened | Stop logging first. |
| The COM ports do not appear (Windows) | Install the Silicon Labs CP210x driver. |
| All values are the same or very low | The antenna is not connected, the attenuator is on, or `preamp`/`att` is set to `keep` with unusual radio settings. |
| A channel shows high values all the time | A station is on that frequency. Choose a quieter one (see [[Choosing Channels]]). |
| The baseline is missing | It needs at least 10 measurements in the last 24 hours. |
| Too many alarms | Increase `alarm_db`, for example to 15. |
| The radio settings changed after a crash | Noise Next restores them at Stop, at closing and after an error. After a power cut, check preamp, attenuator, AGC and NB on the bands that were measured. |
| The values do not match another receiver | The S-meter table is an estimate. See [[S-Meter Calibration]]. |
| The window shows wrong accented letters (Linux) | Install a font with UTF-8 support (for example `fonts-dejavu`). |

## Reporting a problem

Open an issue on GitHub and include:

- the program version (shown in the title bar),
- Windows or Linux,
- the radio and how it is connected,
- the message the program showed,
- if possible, the settings file (without personal data) and a screenshot.