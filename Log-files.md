# Log Files

| System | Folder |
|---|---|
| Linux | `~/noisenext-logs/` |
| Windows | `Documents\noisenext-logs\` |

A new file is started every day. File names and times are in **UTC**; the program itself shows local time. At start-up the last 14 days are loaded back, so the graphs continue where they stopped.

## noise_YYYYMMDD.csv

One line per channel and cycle:

```
utc,epoch,channel,freq_hz,raw,db_rel_s9,s_units
2026-11-18T14:03:12Z,1763474592,40,7075000,62,-25.8,S5
```

| Column | Meaning |
|---|---|
| `utc` | time in ISO format, UTC |
| `epoch` | Unix time (seconds) |
| `channel` | channel name |
| `freq_hz` | frequency in Hz |
| `raw` | raw S-meter value (0–255; −1 with Hamlib) |
| `db_rel_s9` | noise floor in dB relative to S9 |
| `s_units` | the same in S-units, as text (`S5`, `S9+10`) |

dBm = `db_rel_s9` − 73.

## events_YYYYMMDD.csv

Markers, alarms and connection events:

```
utc,epoch,number,automatic,text
2026-12-17T19:42:10Z,1797536530,3,0,fridge switched off
2026-12-17T21:05:33Z,1797541533,0,2,Connection lost
2026-12-17T21:06:13Z,1797541573,0,3,Connection restored
```

| `automatic` | Meaning |
|---|---|
| `0` | a marker you placed with **M**; `number` is its number, `text` what you typed (or `M3` without text) |
| `1` | alarm |
| `2` | connection to the radio lost |
| `3` | connection restored |

The text is the last column and may contain commas. Files from 0.1-beta use only `0` and `1` and are read without change.

## Working with the files

The files open in any spreadsheet program (LibreOffice Calc, Excel). For a quick daily average per channel in Python:

```python
import pandas as pd
d = pd.read_csv("noise_20261118.csv", parse_dates=["utc"])
print(d.groupby("channel")["db_rel_s9"].describe())
```

In demo mode nothing is written to the log folder.