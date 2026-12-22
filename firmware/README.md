# ocn-ePaper firmware

Firmware for the ocn-ePaper board's MSP430FR2422 and its Good Display GDEY0213B74 e-paper panel. It counts
minutes from when the magnet comes off the board and shows HH:MM in large seven-segment digits, freezing at
99:59, with a status line under them: a battery gauge and voltage on the left, the temperature on the right.
Putting the magnet back stops the count and switches to the stored screen, which shows the stopped time.

Adapted from the [ocn-LCD](https://github.com/z2amiller/ocn-LCD) firmware, which does the same on a segment
LCD. The build is about 5.0 KB; the FR2422 has 7,296 bytes of FRAM and 2 KB of RAM.

Status: running on the first revision 0.3 board (2026-11-24): counting, the stored screen and the 2 s magnet
hold all work as described below. The weekly redraw and the brownout handling haven't been exercised on it yet.
The FR2111 boards (revisions 0.1 and 0.2), where the magnet switches the power, run the firmware as of commit
54b0ff0.

## Measured on revision 0.3

On the first revision 0.3 board, at room temperature, with a fresh CR2032 (3.05 V) in its holder and a Nordic
PPK2 in line with it through a cut JP1 (`tools/ppk.py --ampere`):

| | Charge | Time | Peak |
|---|---|---|---|
| Partial update (each minute) | 1.10 mC | 0.8 s | 59 mA |
| Full refresh (every sixth update, each switch of screen, the weekly redraw) | 3.28 mC | 2.3 s | 60 mA |
| Power-up, before the first full refresh | 0.1 mC | 0.25 s | |
| RTC wake while stored, every 2,048 s | 0.37 µC | 1.8 ms | |
| Asleep between updates, counting | about 0.6 µA | | |
| Stored, between wakes | 0.93 µA | | |

That averages about 24 µA while counting, over the six-minute cycle of five partial updates and a full
refresh. The updates are nearly all of it: one partial update costs as much as about half an hour asleep.

Stored averages 0.94 µA: about 0.6 µA for the chip and the sleeping panel, 0.31 µA through R3 while the
magnet holds WAKE high, and well under 0.01 µA for the wakes and the weekly redraw. That is about 8.2 mAh a
year, and over a 9.3-hour run every hour averaged between 0.925 and 0.940 µA. The board's
[README](../README.md#power) turns these into cell life.

## How it works

- The chip sleeps in LPM3.5, where only the RTC, the 32-byte backup memory and the port interrupts keep
  running. Every wake is a reset: `main()` runs again. The count and the mode live in backup memory, since
  RAM doesn't survive.
- **The magnet** closes the reed switch, which pulls P1.0 (WAKE) high; R3 pulls it low otherwise. The chip
  stays powered either way. Before each sleep it arms Port 1 for the edge that would change the mode: rising
  while counting, falling while stored. Every wake, whatever caused it, compares the pin with the mode, so a
  missed or bouncing edge can't leave them out of step. **A change takes a 2 s hold:** the reed has to stay in
  its new position for 2 s, checked every 100 ms while the chip sleeps, before the mode changes. A magnet that
  brushes past during a capture, or is fumbled for a moment during storage, changes nothing. The second case
  matters most, because taking the magnet off starts a new count and the stopped time is lost.
- **Counting** (magnet off). The RTC, clocked from the 32.768 kHz crystal, wakes the chip once a minute. Each
  wake wakes the panel with a hardware reset, sends it the old and the new count, and starts a partial update
  (about 0.8 s, 1.1 mC). After every five partial updates comes a full refresh (about 2.3 s; the
  panel flashes black and white), which clears the ghosting that partial updates leave. Then the panel goes
  back into deep sleep, where it draws about 1 µA.
- **At 99:59** the count stops, drawn with a full refresh. The RTC then drops to the stored mode's wakes every
  34 minutes, and the 99:59 screen is drawn again about weekly, with a fresh status line, so a board left there
  doesn't keep one picture unrefreshed for months; once the battery reads empty those redraws stop, as in
  storage. The magnet still works: hold it on and the stored screen shows 99:59. `FAST=1 START=9958` reaches
  99:59 within seconds and redraws every 30 s.
- **Stored** (magnet on). The count stops where it is, including any minute the RTC counted that the panel
  hadn't shown yet, and the stored screen shows it with a full refresh. The stopped time also goes into the
  chip's information FRAM, which keeps it through any reset and with no cell fitted. The RTC then wakes the
  chip every 2,048 s (34 minutes, the longest it can), and every 295th wake, about weekly, the stored screen is
  drawn again. Good Display asks for a full refresh about once a week on a panel that keeps showing the same
  picture. Once the battery reads empty, the weekly redraw stops: a refresh the cell can't finish could leave
  the stopped time unreadable.
- **Taking the magnet off** starts a new count from 00:00 with a full refresh.
- **Power-up** (fitting the cell, or the programmer's supply returning), or any reset other than an LPM3.5
  wake, starts afresh: from 00:00 counting if the magnet is off, or, if it's on, the stored screen with the
  last stopped time from FRAM (00:00 on a new chip).
- **A brownout partway through an update.** A cold or aged CR2032 sags most during a full refresh, and if it
  falls far enough the supervisor resets the chip. FRAM marks each update as under way until it finishes, and a
  start that finds the mark draws nothing, so a cell that can't manage a refresh can't loop through them. It
  does still send the panel's controller to sleep, without running the booster: the controller comes up awake
  with the power and idles at about 16 µA until told to sleep (measured on the first revision 0.3 board, where
  a start like that sat at 16 µA until the next minute's update). The next update tries again, a minute later
  while counting or a week later while stored. This also means a start after a reset in the middle of an
  update (a debugger, say) leaves the picture alone once; power-cycle again.
- While the panel works, the chip waits in LPM3 for BUSY to fall, with Timer_A0 as a timeout, so a missing or
  stuck panel costs a few seconds per update, not a flat cell.
- The supply supervisor (SVSH) stays on in LPM3.5, at about 0.24 µA. If the cell ever sags below ~1.8 V, it
  resets the chip cleanly. Without it, the brownout reset is only guaranteed once the supply falls below 0.1 V,
  and the RTC and backup memory could run on below their minimum voltage.
- The panel sleeps in its deep-sleep mode 2, 1 µA typical, which doesn't keep the panel's RAM. Nothing
  needs it to: every update writes both RAMs.
- The RST pin uses the chip's internal pull-up, which the firmware turns on explicitly, so R1 and C11 can be
  left off the board.

**The status line.** `sense.c` uses the ADC and the chip's internal 1.5 V reference, as TI's FR211x examples
do (the FR2422 has the same internal channels and calibration addresses):
- **Battery.** The reference measured against the supply gives the supply: 1.5 V × 1023 / reading, averaged
  over eight readings 1 ms apart. It is read 150 ms into each update, while the panel's booster loads the
  CR2032, and shown at the next update; at power-up it is read before the first drawing. Under that load the
  reading follows the cell's internal resistance, which climbs with age and cold, so it warns before an update
  could pull the supply under the panel's 2.2 V minimum: a fresh cell reads about 2.75-2.9 V there. The gauge
  shows four bars from 2.75 V, three from 2.62, two from 2.50, one from 2.40, and none below: replace the
  cell. The reference is good to a few percent, so treat it as a warning, not a fuel gauge.
- **Temperature.** The chip's own sensor, read at each wake and scaled between TI's factory calibration
  readings at 30 and 85 °C (stored in the chip). The chip sleeps almost all the time, so it sits at the
  temperature around it. On the first board it read 23 °C from the first minute on, in a room at about
  22 °C, but 26 °C on the power-up screen, every time; the cause isn't pinned down (see `sense.c`).

The status line also settles which way up the panel is, which 00:00 alone doesn't. The stored screen reads
portrait, with the MAGNET DISABLE end at the bottom: the stopped time across the top, a placeholder for a
graphic ([yours, if you like](#a-graphic-on-the-stored-screen)), and the battery gauge and voltage.

**Drawing without a frame buffer.** The panel's frame is 250 × 122 pixels, 3.8 KB, more than the FR2422's
2 KB of RAM. `render.c` computes each 16-byte RAM row as it is sent, straight from the digits' geometry; the
only picture data is a 75-byte 5 × 7 font for the status line, drawn at twice size. The firmware divides with
its own small loops rather than the compiler's library routines, which saves about 400 bytes.

**Telling a wake from a power-up.** As on ocn-LCD: `SYSRSTIV` keeps every reset cause since it was last
emptied, so the code empties it at every start-up and counts a start-up as a wake only when the LPM3.5 wake
is its one cause.

**The panel.** The command sequence follows GxEPD2's driver for this panel (`GxEPD2_213_B74`) and Good
Display's demo code. Both panel RAMs are written on every update (the previous count, then the new one), so a
partial update doesn't depend on anything the panel kept through deep sleep. SPI runs at 4 MHz from an 8 MHz
clock locked to the crystal, on eUSCI_A0's default pins, transmit only.

## Source

- `src/main.c`: the count, the magnet, the two modes, clocks, pins and LPM3.5.
- `src/board.h`: which pin is which.
- `src/epd.c`, `src/epd.h`: the SSD1680 driver: SPI, reset, the update sequence, the BUSY wait and deep sleep.
- `src/render.c`, `src/render.h`: the two screens, one RAM row at a time. Plain C, so it also builds on the
  Mac for the preview.
- `src/sense.c`, `src/sense.h`: the supply voltage and the temperature from the ADC.
- `src/timer.c`, `src/timer.h`: Timer_A0, for waits and timeouts in LPM3.
- `tools/preview.c`: `make preview` draws the panel on the Mac as `build/preview.pbm`.
- `tools/ppk.py`: measures the current with a Nordic PPK2, supplying the board or in line with its cell, for
  seconds or overnight: it reduces the samples as they arrive, logs a row a second and a row per wake, and
  reports whenever it's stopped. Its notes give the wiring on revision 0.3.
- `targets/msp430fr2422.ccxml`: the DSLite target config for a LaunchPad's eZ-FET programmer.

## Toolchain (macOS)

The same as ocn-LCD's. TI's tools are Intel programs, which an Apple Silicon Mac runs through Rosetta 2.

**1. The flasher.** Install [Code Composer Studio](https://www.ti.com/tool/CCSTUDIO) with its MSP430 support. It
includes DSLite, TI's command-line flasher; there is nothing separate to install for it. The Makefile looks for
version 21.0.1, at `/Applications/ti/ccs2101/ccs/ccs_base/DebugServer/bin/DSLite`. For another version, give
`make` its path with `DSLITE=`.

**2. Apple's command-line tools and Rosetta**, for `make`, `git` and running TI's tools. Skip either one if the
Mac says it's already installed:

```
xcode-select --install
softwareupdate --install-rosetta
```

**3. The compiler and the device files**, msp430-gcc 9.3.1.11 and its support files 1.212, about 100 MB from TI's
[MSP430-GCC page](https://www.ti.com/tool/MSP430-GCC-OPENSOURCE). They go in `~/ti`, where the Makefile looks:

```
mkdir -p ~/ti && cd ~/ti
TI_DL=https://dr-download.ti.com/software-development/ide-configuration-compiler-or-debugger/MD-LlCjWuAbzH/9.3.1.2
curl -LO $TI_DL/msp430-gcc-9.3.1.11_macos.tar.bz2
curl -LO $TI_DL/msp430-gcc-support-files-1.212.zip
tar -xjf msp430-gcc-9.3.1.11_macos.tar.bz2
unzip -q msp430-gcc-support-files-1.212.zip
ln -s msp430-gcc-9.3.1.11_macos msp430-gcc
```

Use these archives rather than TI's all-in-one macOS installer for the compiler, which hangs on macOS 26.

**4. This firmware:**

```
git clone https://github.com/z2amiller/ocn-ePaper.git
cd ocn-ePaper/firmware
make
```

`make` ends by printing the size of the build, about 5.1 KB. Then wire up the board and `make flash`.

**PPK2 (optional):** `uv venv .venv && uv pip install --python .venv/bin/python ppk2-api numpy`, in this folder.

Other locations work too: set `TI=`, `GCC=`, `SUPPORT=` or `DSLITE=` on the `make` command line.

## Use

Run these from this folder, with the board wired to a LaunchPad as in the board's
[README](../README.md#programming) (cell out).

```
make                              # build
make flash                        # build, program, verify, hard reset
make FLIP=1 flash                 # the picture turned through 180 degrees
make FAST=1 START=9958 flash      # test build: one count a second from 99:58; stored screen redrawn every 30 s
make FULL_EVERY=10 flash          # ten partial updates between full refreshes instead of five
make preview DIGITS=1234 VBAT=298 TEMP=17   # draw the counting screen on the Mac: build/preview.pbm
make preview DIGITS=4207 VBAT=286 STORED=1  # the stored screen, stopped at 42:07
make LOGO=path/to/logo.h flash    # your own graphic on the stored screen (see below)
make DIAG=1 flash                 # log each panel update in backup memory...
make DIAG=1 readlog               # ...and read it back (halts the chip: power-cycle afterwards)
make DIAG=1 LOOP=1 flash          # full refreshes back to back, for metering the booster
make cycle                        # PPK2 power off and on: a clean power-up, like fitting the cell
make measure SECONDS=130          # power-cycle, then measure current for 130 s
```

For a long run, call the script directly: it runs until Ctrl-C, keeps the Mac awake meanwhile, and writes
`night-1s.csv`, `night-events.csv` and, when stopped, `night-report.txt`. `--ampere` is for the cell in line
through a cut JP1 (wiring in `tools/ppk.py`); `--volts` is then the cell's own voltage.

```
.venv/bin/python tools/ppk.py --ampere --volts 3.05 --seconds 0 --every 60 --log night
.venv/bin/python tools/ppk.py --summarize night   # the report again, from the CSVs
```

Each variant builds into its own folder under `build/`; use `make -B` after changing `EXTRA` or
switching to a different `LOGO` file.

- **After flashing, power-cycle the board.** The panel shows its first screen straight away, but the chip
  stays in the debugger's session after DSLite finishes, and in that state it doesn't wake from LPM3.5: it
  won't count or see the magnet. Unplug the LaunchPad's USB and plug it back in (or `make cycle` with the
  PPK2 as the supply).
- **The magnet.** Hold it at the MAGNET DISABLE end: after 2 s the count stops and the stored screen comes up.
  Take it away, and 2 s later a new count starts from 00:00. A shorter touch, either way, changes nothing.
  `FAST=1` shows the stored screen's weekly redraw every 30 s instead.
- **Which way up.** With the board read with the MAGNET DISABLE end on the right, the digits should read
  upright. Nothing on the panel's drawing says which end its first RAM row is, so if they come out upside
  down, reflash with `FLIP=1`. The picture is never mirrored: the RAM order is the one GxEPD2 uses for this
  panel.
- **Without the panel** the firmware still runs: each update waits out its timeouts (about 10 s for a full
  refresh, 3 s for a partial update) and carries on.
- **00:00 that never counts, even after a power cycle,** means the crystal (Y1) didn't start: check its
  joints and C9/C10. The firmware gives the crystal about 3 s, then draws its first screen anyway and sleeps
  rather than spin and flatten the cell. The magnet still switches screens, but nothing counts.
- **A blank panel.** Flash `DIAG=1`, power-cycle, then `make DIAG=1 readlog`. Bytes 8 onwards say whether
  BUSY rose after the update command and how long it stayed high (see `src/epd.c`); a working panel holds it
  for about 2-3 s on a full refresh. If BUSY never rises, meter C8 (the panel's own VDD): 1.8 V long after
  power-up means the panel is powered but never heard a command, since the firmware's last command puts it
  to sleep, which turns VDD off. On the first board that was a bad joint between the MCU and DS2, fixed by
  reflowing again; check DS2 pin 8 (BS1) to ground too, since a floating BS1 selects 3-wire SPI.
- `FAST=1` counts once a second, as far as the panel keeps up: a full refresh takes longer than a second, so
  the count falls behind the clock around them.

## A graphic on the stored screen

`make LOGO=path/to/logo.h flash` draws a graphic of your own where the stored screen has its hatched
placeholder, in black, white and one grey. Add `LOGO=` to `make preview STORED=1` to see it on the Mac first, as
`build/preview.pgm`. The file can live anywhere, so artwork can stay out of this repo. Without `LOGO=` the
build is the same as ever.

The file is a C header that defines three things, which `src/render.c` includes:

- `LOGO_W` and `LOGO_H`: the size in pixels, as the stored screen is read (portrait). The graphic is centred on
  the placeholder, which is 110 × 137.
- `logo[]`: the picture, as `static const uint8_t`. The rows follow each other from the top, and nothing marks
  where one ends.

Each row is a count and then that many runs of pixels, left to right, one byte per run:

| Byte | Meaning |
|---|---|
| first | how many runs follow (0 for a blank row) |
| `0x00` + length | a run of white |
| `0x40` + length | a run of grey |
| `0x80` + length | a run of black |

A length is 1 to 63 pixels; split anything longer into more runs. White at the end of a row can be left out.
There must be exactly `LOGO_H` rows. This one is a 20 × 6 black box with a grey middle and a tab under it:

```c
#define LOGO_W 20
#define LOGO_H 6
static const uint8_t logo[] = {
    1, 0x94,                // 20 black
    3, 0x82, 0x50, 0x82,    // 2 black, 16 grey, 2 black
    3, 0x82, 0x50, 0x82,
    1, 0x94,
    0,                      // blank
    2, 0x05, 0x8A,          // 5 white, 10 black
};
```

There's room for about 2,000 bytes of picture. Flat shapes are small: one of 110 × 115 pixels took 643 bytes.
Photos and dithering won't fit, and the link fails if a picture is too big.

**The grey** is a second pass after the stored screen's full refresh. The refresh draws the grey pixels white,
then a short pulse darkens just those, so everything else keeps the panel's own temperature-corrected waveform.
`GREY=` sets the pulse's length in frames of about 10 ms. The default, 1, gives a light grey at room temperature,
and higher is darker. It isn't corrected for temperature, so expect it lighter in the cold.

## License

The firmware is under the [MIT License](LICENSE); the rest of the repository (the board) is under the
CERN-OHL-P v2. `tools/ppk.py` uses [ppk2-api](https://github.com/IRNAS/ppk2-api-python) (GPL-2.0), which
isn't included here; install it separately as above.
