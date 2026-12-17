# How It Works

## One measurement

For every enabled channel, in order:

1. Tune to the frequency, set the mode (`mode=`, default USB) and the receiver settings.
2. Wait `settle_ms` (default 400 ms) so the AGC can settle.
3. Take `samples` readings (default 10) of the S-meter, `sample_ms` (default 100 ms) apart.
4. Store the `percentile`-th percentile (default 20 %) as the noise floor.

The low percentile is the trick: if a station transmits during some of the readings, those readings are high, but the 20th percentile still shows the noise floor.

## One cycle

All enabled channels are measured one after the other. With the 11 default channels a cycle takes about 17 seconds. A new cycle starts every `interval_s` seconds (default 60). If a cycle takes longer than the interval, the next one starts right after it.

## Receiver settings

While logging, Noise Next sets the receiver the same way for every measurement:

| Setting | Default | Options |
|---|---|---|
| Preamp | off (IPO) | `off`, `on`, `keep` |
| Attenuator | off | `off`, `on`, `keep` |
| AGC | slow | `fast`, `mid`, `slow`, `keep` |
| Noise blanker and DSP NR | off | `off`, `on`, `keep` |

`keep` leaves the radio's own setting. The FT-891 stores these settings per band; at **Stop**, when the window closes or after an error, the original frequency, mode, preamp, attenuator, noise blanker, NR and AGC of every band that was touched are restored.

If the radio stops answering while logging, Noise Next keeps these saved settings, reopens the port every 10 seconds and continues when the radio answers again (see [[Using Noise Next]]).

## S-meter values

The FT-891 reports its S-meter as a raw value from 0 to 255. Noise Next converts it to dB relative to S9 and to dBm (S9 = −73 dBm) with an estimated table. See [[S-Meter Calibration]].