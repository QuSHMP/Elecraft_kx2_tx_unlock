A stock KX2 stops at 25–28 MHz and shows `BND END`, and it blocks TX below
2 MHz. These three one-byte patches open the band gate.

Tested on a KX2 with MCU 3.02: the 11 m patch (line 3023) only. The open-TX
patch and the 160 m patch are checked by disassembly and byte compare, but
**not tested on hardware**.

This is an unofficial user patch. Elecraft does not support it.

## The change (MCU 3.02 only)

Open the official `bmcu0302.hex` in a text editor. Each line below is one row.
Replace the stock row with the patched row. Only one byte changes per row.
The last two hex digits are a checksum, so they change too.

**Row 1 — 160 m (1.8–2.0 MHz), optional** — line 3021, `0x00BCBC`, `02` → `01`

```
stock   :10BCB000030EBDC1DBFF040EBEC1DBFF020EDF5C65
patched :10BCB000030EBDC1DBFF040EBEC1DBFF010EDF5C66
```

**Row 2 — 11 m (25.000–27.999 MHz)** — line 3023, `0x00BCD5`, `E1` → `D0`

```
stock   :10BCD0009651010B24E10101E5BD07D0DF501808A2
patched :10BCD0009651010B24D00101E5BD07D0DF501808B3
```

**Row 3 — open TX gate (2–24 and 28–32 MHz)** — line 3027, `0x00BD11`, `E1` → `D0`

```
stock   :10BD100006E12E50800B03E02B51090802E2F36A82
patched :10BD100006D02E50800B03E02B51090802E2F36A93
```

Everything else in the file stays the same. Settings, memories, calibration and
filters are not touched.

## Which rows to use

| You want | Rows to change | File |
|---|---|---|
| Open TX, 160 m locked (recommended) | 2 + 3 | `bmcu0302_open_tx.hex` |
| Full open TX, 1–32 MHz | 1 + 2 + 3 | `bmcu0302_open_tx_160m.hex` |

- Row 3 alone opens 2.000–24.999 and 28.000–32.000 MHz. 25–27 MHz stays
  blocked until row 2 is also applied.
- Already running the 11 m patch? Just add row 3.


## Steps

1. Save your settings with KX2 Utility. Back up the original `.hex`.
2. Download MCU 3.02 from Elecraft:
   `ftp.elecraft.com/KX2/firmware/bmcu0302.hex`
3. Put `bmcu0302_open_tx.hex` (or `bmcu0302_open_tx_160m.hex`) in the KX2
   Utility firmware folder, renamed to `bmcu0302.hex`.
4. Run a normal firmware update. Power-cycle the radio.
5. Set `ATU MD = BYP`. Connect a 50 ohm dummy load. Start at 1–2 W.
6. Tune the band and key briefly (1–2 s). `BND END` must be gone.
7. Watch supply current and PA temperature. Read power on an external meter.
8. Check harmonics before you connect an antenna.

## 160 m warning (row 1)

The KX2 has no 160 m low-pass or band-pass filter. The lowest sections are
LPF80 and BPF80, designed for 80 m.

- BPF80 is in the TX drive path. A calculation gives about 22 dB loss at
  1.85 MHz and about 0.2 dB at 3.7 MHz. The PA gets little 1.85 MHz drive and
  much more 2nd harmonic. Drive may run out.
- LPF80 does not reject the 2nd harmonic (3.6–4.0 MHz) well.
- RX is also weak on 160 m (about 15–20 dB down), so do not judge TX by RX.

If you open 160 m:

1. Use a 50 ohm external 160 m LPF at the antenna jack. 7th order, cutoff
   about 2.1–2.3 MHz, rated 10 W or more.
2. Better still, add a BPF80 bypass or a 160 m BPF at low level. A LPF only
   cleans the output. It cannot restore the drive.
3. Test into a dummy load with an external wattmeter and spectrum analyser.
4. Use 1.800–1.999 MHz only. Do not transmit in the AM broadcast band.

## Go back

Flash the original `bmcu0302.hex` again. The patch is removed.

## Good to know

- The stock lines above match the official Elecraft file byte for byte.
  The patched lines have valid checksums.
- These rows open frequency ranges, not only amateur bands. Row 3 opens
  2–32 MHz. Transmit only where your licence allows it.
- 11 m (row 2): 25.000–27.999 MHz opens. Rules differ by country.
- At 27 MHz the radio uses its 12 m band slot. Power and SWR readings may
  be off.
- At 160 m the radio uses the 80 m slot. Power and SWR readings may be off.
- You flash modified firmware at your own risk.
