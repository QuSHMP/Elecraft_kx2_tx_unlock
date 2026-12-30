# Elecraft KX2 / KX3: transmit on 11 m (27 MHz)

A stock KX2 or KX3 stops at 25–28 MHz and shows `BND END`. This one-byte patch
removes that stop. The radio then transmits on 25.000–27.999 MHz.

Tested on a KX2 with MCU 3.02 at 27.185 MHz. The KX3 patch is the same kind of
change, but it is **not tested on hardware**.

This is an unofficial user patch. Elecraft does not support it.

## The change (MCU 3.02 only)

Open the official `.hex` file in a text editor. Replace one line.

**KX2** — `bmcu0302.hex`, line 3023:

```
stock   :10BCD0009651010B24E10101E5BD07D0DF501808A2
patched :10BCD0009651010B24D00101E5BD07D0DF501808B3
```

**KX3 (not tested on hardware)** — `fmcu0302.hex`, line 3193:

```
stock   :10C7700006E21C0EDF5C03E29651010B23E1E5BDEE
patched :10C7700006E21C0EDF5C03E29651010B23D0E5BDFF
```

Only one data byte changes: `E1` → `D0` (KX2 at `0x00BCD5`, KX3 at `0x00C77D`).
The last two hex digits of the line are a checksum, so they change too.

That byte is part of a jump in the band check. Stock code jumps past the block
only when the band number is not zero. The patch jumps every time. The radio
never reaches the code that shows `BND END`.

Everything else in the file stays the same. Settings, memories, calibration and
filters are not touched.

## Steps

1. Download MCU 3.02 from Elecraft:
   - KX2: `ftp.elecraft.com/KX2/firmware/bmcu0302.hex`
   - KX3: `ftp.elecraft.com/KX3/firmware/fmcu0302.hex`
2. Open the file in a text editor. Replace the stock line with the patched line.
   Save it as a new file.
3. Flash it with the Elecraft KX2 Utility (or KX3 Utility) and the KXUSB cable.
4. Power-cycle the radio. Tune to 27 MHz into a dummy load. Key briefly.
   `BND END` is gone.

## Go back

Flash the original firmware file again. The patch is removed.

## Good to know

- The stock lines above match the official Elecraft files byte for byte.
  The patched lines have valid checksums.
- At 27 MHz the radio uses its 12 m band slot. That slot shares its low-pass
  filter with 10 m. Power and SWR readings may be off.
- The patch opens all of 25.000–27.999 MHz, not only CB channels.
- 11 m rules differ by country. Check the law where you are before you transmit.
- You flash modified firmware at your own risk.
