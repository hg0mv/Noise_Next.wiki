# Finding RFI

Noise Next does not tell you *what* the noise source is, but it shows *when* and *where* it is. With a little detective work that is usually enough.

## 1. Record a normal day

Let Noise Next run for at least 24 hours (better a few days) with the default channels. This gives you the baseline: what is normal at your station. After a week, the **daily profile** (**V**) shows the typical noise of each hour of the day: a bright block in the same columns on many bands is a source with a daily schedule.

## 2. Read the pattern

| What you see | What it often means |
|---|---|
| Noise rises on many bands at the same moment | A local source: a device switched on in the house or nearby |
| Noise rises in daylight only, on the lower bands | Solar inverter (PV system) |
| Noise from evening to late night | TV, LED lighting, phone and laptop chargers |
| Steps at the same time every day | Timers, heating, pumps, street lighting |
| Rise on one band only, slowly over hours | Usually propagation or band noise, not local RFI |
| Short random spikes | Electric fences, thermostats, motors switching |

## 3. Narrow it down at home

1. Enable **one channel**, on the band where the noise is worst, and set `interval_s=2` (see [[Choosing Channels]]).
2. Start logging.
3. Switch off the fuses or devices one by one. Press **M** after each change and type what you did (*fuse 3 off*, *TV off*).
4. When the line drops, the last marker shows the culprit. Click it: the box shows the median noise before and after it and the difference in dB, so even a small change is clear. With a short cycle a few minutes after the marker are enough.

Running the radio on a battery during this test helps: then the whole house can be switched off, too.

## 4. Check your neighbourhood

If the noise stays when your whole house is switched off, the source is outside. Compare the times of the rises with what you know about the neighbours (a PV system, outside lighting), and try a portable receiver on the street.

## 5. Keep the evidence

The CSV files keep the measurements in UTC with an exact time stamp. A graph of a few days, with markers, is good evidence when you talk to a neighbour or report interference to the authority. See [[Log Files]].

Tip: keep the receiver settings the same for all measurements (`preamp`, `att`, `agc`, `nb`), otherwise the values are not comparable.