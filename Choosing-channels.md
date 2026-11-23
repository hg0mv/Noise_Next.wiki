# Choosing Channels

A channel is one frequency that Noise Next measures in every cycle. Up to 16 channels can be used.

## The rule: a quiet frequency

The **noise floor** is what you want to measure, not stations. Pick a frequency on every band where there is usually **no station**: outside the FT8/FT4 and other digital spots, away from nets, beacons and broadcast stations. Listen to it at different times of the day before you choose.

## Default channels

| Band | Frequency |
|---|---|
| 160 m | 1.950 MHz |
| 80 m | 3.630 MHz |
| 60 m | 5.360 MHz |
| 40 m | 7.075 MHz |
| 30 m | 10.125 MHz |
| 20 m | 14.105 MHz |
| 17 m | 18.090 MHz |
| 15 m | 21.125 MHz |
| 12 m | 24.910 MHz |
| 10 m | 28.900 MHz |
| 6 m | 50.400 MHz |

These are only a starting point. Check that they are quiet where you live, and that they are inside your licence and band plan (60 m differs from country to country).

## Changing the channels

The channels are in the settings file, one per line, in the form `name,frequency_in_Hz[,0]`:

```
channel=160,1950000
channel=80,3630000
channel=40,7075000
channel=20,14105000
channel=6,50400000,0
```

- The **name** is shown on the screen and written to the CSV file.
- A third value of `0` **disables** the channel.
- While not logging, select a channel and press **E** to switch it on or off.

## One channel only

With a single enabled channel Noise Next becomes a continuous monitor of one frequency. This is the best mode while you walk around the house switching things off. Use a short cycle, for example:

```
interval_s=2
```

See [[Finding RFI]].