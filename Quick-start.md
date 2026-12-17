# Quick Start

## Without a radio: demo mode

```
./noisenext --demo
```

The last 24 hours are filled with simulated data, so you can try every view and key. Nothing is written to the log folder. Click the **M1** marker to see a before/after comparison, and press **D** to simulate a lost connection (**D** again brings it back).

## With the FT-891

1. Connect the antenna you normally use. Noise Next measures what your station hears.
2. Press **Settings** (**S**), pick the CAT port and the CAT rate, and press **Save** (see [[Installation]]).
3. Start Noise Next and press **Start logging** (or **Space**).
4. Leave it running. One cycle over the 11 default channels takes about 17 seconds; a new cycle starts every 60 seconds.
5. After an hour you have a useful graph; after 24 hours the **baseline** and the **alarm** start to work.

While logging, the program controls the radio: do not operate it in the meantime. **Stop** (or **Esc**) gives the radio back with its original settings.

## What to look at

- The **timeline** shows the noise of the selected channel over time. The amber dashed line is its 24-hour baseline.
- The **heatmap** (**V**) shows all channels at once: rows are bands, columns are time, brighter is noisier. A vertical bright stripe across many bands at the same time is a typical sign of local interference.
- The **daily profile** (**V** once more) shows the typical noise of every hour of the day over the last 7 or 14 days.
- Press **M** whenever you switch something on or off and type what you did. Click the marker later to see how much the noise changed.

Next: [[Finding RFI]]