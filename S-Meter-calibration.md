# S-Meter Calibration

The FT-891 reports its S-meter as a raw number from 0 to 255. Noise Next converts it to dB relative to S9, and from that to dBm (S9 = −73 dBm), with an **estimated** table.

For finding RFI you usually do not need calibration: what matters is the **change** of the noise level, and that is shown well with the default table.

## When to calibrate

- You want to compare your values with other stations or with published noise levels.
- You want to state the noise floor in dBm (for example in an interference report).

## How to calibrate

You need a signal generator with a known, adjustable output level (and an attenuator if needed).

1. Connect the generator to the antenna socket instead of the antenna.
2. Tune the radio to the generator frequency in the receive mode you use (`mode=`).
3. Set known levels, for example −120, −110, … −53 dBm. For each level let Noise Next log a few cycles on that one frequency (a single channel, see [[Choosing Channels]]) and read the raw value from the `raw` column of the CSV file (see [[Log Files]]).
4. For every point compute `dB relative to S9 = level_dBm + 73` and add a line to the settings file:

```
scal=12,-48
scal=40,-36
scal=80,-18
scal=130,0
scal=172,20
```

Use at least five points over the range you need, with increasing raw values. Between the points the value is interpolated linearly. Your own `scal=` lines replace the whole default table.

Calibrate with the same preamp, attenuator and AGC settings you use for logging. The FT-891's S-meter also differs a little from band to band.