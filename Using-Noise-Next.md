# Using Noise Next

![Timeline view](https://github.com/hg0mv/Noise_Next/blob/main/docs/screenshot-timeline.png?raw=true)

## The screen

| Part | What it shows |
|---|---|
| Left: channel keys | One key per channel, with an LED: **green** normal, **yellow** 6 dB or more above the baseline, **red** alarm |
| Middle: graph | Timeline, heatmap or daily profile |
| Right: readout | Current value in dBm and S-units, an analogue S-meter, the 24-hour baseline, the difference, the 24-hour minimum and maximum |
| Bottom | **Start logging**, **Stop**, **View**, **Range**, **Mark**, **Settings** and the language button |

## Keys

| Key | Action |
|---|---|
| **Space** | Start logging / stop |
| **Esc** | Stop (when not logging: clear the marker selection) |
| **V** | View: timeline → heatmap → daily profile |
| **R** | Range: 1 h → 6 h → 24 h → 7 d; in the daily profile 7 d ↔ 14 d |
| **M** | Place a marker at the current time and type what happened |
| **S** | Settings (only while not logging) |
| **E** | Switch the selected channel on/off (only while not logging) |
| **Q** | Quit |

Click a channel on the left to select it (in the heatmap and the daily profile you can also click its row). Move the mouse over the graph, the heatmap or the daily profile to read a value. Click a marker to select it.

## Timeline

The line is the noise floor of the selected channel. The **amber dashed line** is the 24-hour baseline (median); the amber tick on the meter shows the same value.

## Heatmap

![Heatmap view](https://github.com/hg0mv/Noise_Next/blob/main/docs/screenshot-heatmap.png?raw=true)

Rows are channels, columns are time, colour is the noise level. Use it to see whether a rise is on one band only (often a single station or a band opening) or on many bands at once (usually local interference).

## Daily profile

![Daily profile](https://github.com/hg0mv/Noise_Next/blob/main/docs/screenshot-profile.png?raw=true)

Rows are channels, the 24 columns are the hours of the day in local time. Each cell is the **median** of all measurements of that channel in that hour over the last **7 or 14 days** (**R** switches). A source that is on every day at the same time – an inverter in daylight, lighting in the evening, a pump at night – shows up as a bright block in the same columns, even if single days are noisy. Move the mouse over a cell to see the value and the number of measurements behind it. The amber tick above the grid marks the current hour.

## Baseline and alarm

- The **baseline** is the median of the last 24 hours of a channel. It appears after at least 10 measurements.
- The **alarm** goes off when a channel is `alarm_db` (default 10) dB or more above its baseline. An automatic marker is placed and written to the events file. The alarm clears when the level falls 3 dB below the threshold.

## Markers

Press **M** when you change something: switch off a device, unplug a charger, turn off a fuse. The time is taken at the moment you press the key, then a box asks what happened (for example *fridge switched off*):

- **Enter** (or **OK**) saves the marker with your text,
- **Esc** saves it without text, as **M1**, **M2**, …

The marker is written to the events file only when you close the box. Markers are numbered, shown on the graphs and loaded back at the next start.

### Before and after

Click a marker on the timeline (or the heatmap) to select it. The box in the lower left corner shows, for the **selected channel**:

- **Before** – the median noise in the 30 minutes before the marker (blue),
- **After** – the median noise in the 30 minutes after it (amber),
- **Difference** – after minus before; green when the noise dropped by 3 dB or more, red when it rose by 3 dB or more.

If another marker is closer than 30 minutes, the window stops there, so two quick changes are not mixed. While the 30 minutes after the marker are still running, the box says *collecting*. Select another channel on the left to see the same marker on another band.

## When the connection is lost

If the radio does not answer three readings in a row (cable pulled, radio switched off, USB reset), logging does **not** stop:

1. The port is closed, a red **×** marker (*Connection lost*) is written to the events file, the **CAT** light turns red and the status line counts down to the next try.
2. Every 10 seconds the port is opened again and the radio is asked for its frequency.
3. When it answers, a green **OK** marker (*Connection restored*) is written and the cycle continues.

The radio settings saved when you pressed Start are kept, so **Stop** still restores the original state. If you press Stop while the radio cannot be reached, the program tries once more and tells you if the settings could not be restored. On the timeline the outage is shaded red and the line is not drawn across it.

Tip: on Linux choose the `/dev/serial/by-id/...` port in [[Settings]]. That name stays the same when the radio comes back on another USB socket, so the reconnect finds it.

## Language

The interface is English by default. The **Magyar** / **English** button switches the language; the choice is saved.