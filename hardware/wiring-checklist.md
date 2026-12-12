# INMP441 / MAX98357A wiring checklist

Status: **checklist only — not yet verified on a VoxPuck sample unit.**
Example pin numbers from community builds differ between projects;
they are **not** VoxPuck board wiring. The verified VoxPuck wiring table
will be published here after sample testing.

## Before powering on

- [ ] INMP441: VDD to 3.3V (not 5V), GND to GND
- [ ] INMP441 L/R pin tied to GND (left channel) or 3.3V (right) — matches your config
- [ ] MAX98357A: VIN to 5V, GND to GND, speaker on SPK+/SPK− (4Ω)
- [ ] No short between 3.3V and 5V rails; check with a multimeter
- [ ] I2S lines (BCLK / LRCLK / DIN / DOUT) match the firmware/YAML pin map exactly
- [ ] USB cable is a data cable, not charge-only

## If the microphone is silent

1. Confirm the L/R channel selection matches the config.
2. Check 3.3V actually reaches the INMP441.
3. Verify BCLK/LRCLK are not swapped.
4. Read the boot log before changing pins at random.

## If there is no sound

1. Confirm 5V on MAX98357A VIN under load.
2. Check speaker impedance (4Ω) and solder joints.
3. Verify DIN/BCLK/LRC against the config.
