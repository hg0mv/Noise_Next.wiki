# Settings

The settings file is a plain text file:

| System | File |
|---|---|
| Linux | `~/.config/noisenext/noisenext.conf` |
| Windows | `%APPDATA%\noisenext\noisenext.conf` |

It is created at the first start. Edit it while the program is closed.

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