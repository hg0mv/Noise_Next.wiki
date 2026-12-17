# Settings

## Settings window

![Settings window](https://github.com/hg0mv/Noise_Next/blob/main/docs/screenshot-settings.png?raw=true)

Press **Settings** or **S** (not while logging).

| Part | What you can set |
|---|---|
| Serial port | Pick a port from the list or type it. Linux lists `/dev/serial/by-id/...` names first (they do not change when you re-plug the radio), then `/dev/ttyUSB*` and `/dev/ttyACM*`. Windows lists the COM ports with their full names, so you can see which one is the **Enhanced COM Port**. **Refresh** reads the list again. |
| CAT rate | 4800, 9600, 19200 or 38400 – must match menu 05-06 |
| Cycle time | `interval_s`, 1–3600 seconds |
| Alarm threshold | `alarm_db`, 1–60 dB |
| Mode, Preamp, Attenuator, AGC, Noise blanker + NR | the receiver settings while measuring |
| Channels | on/off, name (1–7 characters, no comma), frequency in kHz (decimals allowed), **×** delete, **+ Channel**, **Defaults** |

Keys: **Tab** / **Shift+Tab** next / previous field, **↑ ↓** move between channel rows, **Enter** save, **Esc** cancel. The mouse wheel scrolls the port list and the channel list.

**Save** checks the values, writes the **whole** settings file again (the comments are regenerated, your `scal=` lines are kept), then reloads the channels and the last 14 days of history. Renaming a channel starts a new history for it, because the log files store the name.

## The settings file

The settings file is a plain text file:

| System | File |
|---|---|
| Linux | `~/.config/noisenext/noisenext.conf` |
| Windows | `%APPDATA%\noisenext\noisenext.conf` |

It is created at the first start. If you edit it by hand, do it while the program is closed. The keys `backend`, `rig_model`, `settle_ms`, `samples`, `sample_ms`, `percentile` and `scal=` are only in the file.

## All keys

| Key | Default | Meaning |
|---|---|---|
| `port` | `/dev/ttyUSB0` / `COM3` | CAT port (the FT-891's Enhanced port) |
| `baud` | 38400 | CAT speed, must match menu 05-06 |
| `lang` | en | `en` or `hu` |
| `backend` | native | `native` (FT-891 CAT) or `hamlib` |
| `rig_model` | 1036 | Hamlib model number (`rigctl -l`) |
| `mode` | USB | receive mode: USB, LSB, CW, AM |
| `interval_s` | 60 | a new cycle starts every N seconds |
| `settle_ms` | 400 | wait after tuning |
| `samples` | 10 | readings per channel |
| `sample_ms` | 100 | time between readings |
| `percentile` | 20 | noise floor percentile |
| `alarm_db` | 10 | alarm above baseline + N dB |
| `preamp` | off | `off` (IPO), `on`, `keep` |
| `att` | off | `off`, `on`, `keep` |
| `agc` | slow | `fast`, `mid`, `slow`, `keep` |
| `nb` | off | noise blanker and DSP NR: `off`, `on`, `keep` |
| `channel=` | | `name,frequency_Hz[,0]`, see [[Choosing Channels]] |
| `scal=` | | S-meter calibration point `raw,dB_rel_S9`, see [[S-Meter Calibration]] |

## Command line

| Option | Meaning |
|---|---|
| `-p PORT` | CAT port |
| `-b BAUD` | CAT speed |
| `-i SECONDS` | cycle interval |
| `--start` | start logging at once |
| `--demo` | demo mode with simulated data |

Example – start logging right after boot, every 30 seconds:

```
noisenext --start -i 30
```

## Good choices for long-term logging

- `preamp=off`, `agc=slow`, `nb=off`
- `interval_s=60` (enough for daily patterns, small files)
- Do not change the receiver settings between measurements you want to compare.