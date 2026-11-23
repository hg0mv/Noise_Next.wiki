# Hamlib (Linux)

The Linux version can use [Hamlib](https://hamlib.github.io/) instead of the FT-891's own CAT commands. This allows other radios that report their S-meter.

## Building with Hamlib

```
sudo apt install libhamlib-dev
make clean && make HAMLIB=1
```

## Settings

```
backend=hamlib
rig_model=1036
port=/dev/ttyUSB0
baud=38400
```

Find your radio's model number with `rigctl -l`.

To share the radio with other programs, run `rigctld` and connect to it:

```
rig_model=2
port=localhost:4532
```

## Differences from the native mode

- Hamlib reports the S-meter already in dB relative to S9, so `scal=` lines are not used.
- Noise Next sets only the frequency and the mode. Preamp, attenuator, AGC and noise blanker stay as they are on the radio: set them by hand before logging, and keep them the same.
- The Windows build has no Hamlib support.