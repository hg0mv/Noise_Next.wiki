# Using Noise Next

![Timeline view](https://github.com/hg0mv/noisenext/blob/main/docs/screenshot-timeline.png?raw=true)

## The screen

| Part | What it shows |
|---|---|
| Left: channel keys | One key per channel, with an LED: **green** normal, **yellow** 6 dB or more above the baseline, **red** alarm |
| Middle: graph | Timeline of the selected channel, or the heatmap of all channels |
| Right: readout | Current value in dBm and S-units, an analogue S-meter, the 24-hour baseline, the difference, the 24-hour minimum and maximum |
| Bottom | **Start logging**, **Stop**, **Heatmap/Timeline**, **Range**, **Mark** and the language button |

## Keys

| Key | Action |
|---|---|
| **Space** | Start logging / stop |
| **Esc** | Stop |
| **V** | Timeline ↔ heatmap |
| **R** | Range: 1 h → 6 h → 24 h → 7 d |
| **M** | Place a numbered marker at the current time |
| **E** | Switch the selected channel on/off (only while not logging) |
| **Q** | Quit |

Click a channel on the left to select it. Move the mouse over the graph or the heatmap to read a value at that time.

## Timeline

The line is the noise floor of the selected channel. The **amber dashed line** is the 24-hour baseline (median); the amber tick on the meter shows the same value.

## Heatmap

![Heatmap view](https://github.com/hg0mv/noisenext/blob/main/docs/screenshot-heatmap.png?raw=true)

Rows are channels, columns are time, colour is the noise level. Use it to see whether a rise is on one band only (often a single station or a band opening) or on many bands at once (usually local interference).

## Baseline and alarm

- The **baseline** is the median of the last 24 hours of a channel. It appears after at least 10 measurements.
- The **alarm** goes off when a channel is `alarm_db` (default 10) dB or more above its baseline. An automatic marker is placed and written to the events file. The alarm clears when the level falls 3 dB below the threshold.

## Markers

Press **M** when you change something: switch off a device, unplug a charger, turn off a fuse. Markers are numbered, shown on the graphs and saved in the events file, so you can find them later too.

## Language

The interface is English by default. The **Magyar** / **English** button switches the language; the choice is saved.