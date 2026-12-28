# Power estimates, 2026-12-28

These are calculations, not test results. Only the torque, efficiency, warming
and endurance figures come from the project README.

## Method

Output power (W) = torque (N·m) x output speed (RPM) x 2π / 60

Assumed: 1.2 N·m output, about 42% gearbox efficiency (the README's static
figure at 0.6 A), about 0.9 W of motor heat, and a few tenths of a watt lost in
the electronics. The motor heat is a guess, not a datasheet value.

## Results

| Supply | Output power | Output speed | Run time, one drive |
|---|---|---|---|
| Two AAs | about 0.3 W | about 2 RPM | 1 to 2 hours |
| One 9V | about 0.3 W | 2 to 3 RPM | under 1 hour |
| Two 9V in series | about 1.2 W | about 9 RPM | under 1 hour |
| USB-C PD bank, 10,000 mAh | about 2.5 W | about 20 RPM | about 3 hours |
| 18 V drill battery, 2 Ah | about 2.5 W | about 20 RPM | about 3 hours |
| 18 V drill battery, 5 Ah | about 2.5 W | about 20 RPM | about 8 hours |
| 24 V wall adapter | about 2.5 W | about 20 RPM | no supply limit |

## Correction: the drive may wear out before the battery does

The run times above are how long the **energy** lasts. They were first given
without checking them against the drive's tested life, and that was a mistake.

- Longest test: 9,713 flex cycles with no damage, in about 34 minutes.
- 20 RPM at the output is 600 motor turns a minute.
- Three hours at that speed is 108,000 motor turns. Even counting only one flex
  cycle per turn, that is about 11 times the tested life. Eight hours is about
  30 times.
- The wave generator is an oval with two lobes. If each lobe counts as a cycle,
  those figures double.

The drive may last that long, but nobody has shown it.

## Other weak spots

- **20 RPM is untested.** The endurance test works out to about 5 or 10 RPM at
  the output, depending on how a flex cycle is counted.
- **Efficiency is static.** It was measured stalled against a load cell.
  Running efficiency isn't known.
- **Heat isn't modelled.** The README reports about 12% softening after 20
  minutes of running.

## Tests that would settle this

1. Output speed and input power at 0.5, 1.0 and 1.2 N·m, at 5, 10 and 20 RPM.
2. A longer endurance run at 1.0 to 1.2 N·m, stating how cycles are counted.
3. Flexspline temperature over an hour of continuous running.
