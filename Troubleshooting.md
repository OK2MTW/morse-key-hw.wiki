# Troubleshooting

## The key does not react after connecting
- **LED does not blink at all after power-up:** the firmware is missing or is for the other chip. Try NRST twice: if a
  drive appears, copy the right `.uf2` ([Firmware update](Firmware-Update)). If no drive appears, the board does not have our
  bootloader yet – follow the [First firmware installation](First-Firmware-Installation).
- **LED blinks 3× short:** the 25 MHz crystal did not start, the board runs on the backup clock and USB may be unreliable.
  Try another cable and port; if it persists, the board is faulty.
- **No keyboard appears in the system:** try another cable (some USB-C cables only charge) and another port.

## Keys do not reach the application
- Click into the trainer window – keys only go to the focused window.
- Check the mode: the Morse Trainer application needs mode **B** (key F13). Trainers using Ctrl (Vail, VBand…) need mode
  **C** (long press KEY, the sidetone sends "C").

## Paddles
- **Dits and dahs swapped:** swap tip and ring of the jack, or turn the paddles around.
- **One tap sometimes gives two dits:** firmware older than 0.1.1 – update.
- **Random elements, especially when transmitting or with a long cable:** add the filter (4.7 kΩ, 1 kΩ, 22 nF), see
  [Hardware and wiring](Hardware-and-Wiring#noise-filter-recommended).

## Sidetone
- **Buzzer silent:** check the polarity (+ to B8). With the *buzzer* firmware the buzzer must be **active** (beeps by itself on 3 V).
- **Passive transducer / speaker silent or clicking:** it needs the *speaker* firmware and a transistor (see
  [Hardware and wiring](Hardware-and-Wiring#speaker-instead-of-the-buzzer)); check the diode and the transistor pins.
- **Too loud:** a 100–470 Ω resistor in series (buzzer).

## Transmitter
- **Rig keys on its own when the key is connected or restarted:** the 47 kΩ base pull-down resistors are missing.
- **Rig does not key:** check that the rig's key input is switched to ground (open collector) and the polarity of the jack.
  Rigs with high-voltage or positive keying are not supported by this simple output.
- **PTT drops too early / late:** the hang time is fixed at 500 ms in this version.

## The bootloader drive does not appear (NRST twice)
- Both presses must be quick, within half a second. If the key starts in between, the second press was too late.
- If the drive never appears, the board does not have our bootloader yet → [First firmware installation](First-Firmware-Installation).

## First installation over DFU failed
- **STM32CubeProgrammer does not see the board:** check that it is in DFU (hold BOOT0, press NRST, release BOOT0) and that
  **USB** is selected, not ST-LINK. On Windows the drivers from the STM32CubeProgrammer installer must be installed.
- **Writing fails or hangs:** on some F411 boards the factory DFU occasionally gets stuck. Unplug USB, enter DFU again and
  try **once more**. Repeating it over and over does not help.
- **Still no luck:** the board can be set up with an **ST-Link** programmer over the four SWD pins at the end of the board
  (3V3, SWDIO, SWCLK, GND), see [docs/firmware-flashing.md, section 7](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/firmware-flashing.md#7-recovery).
- **Never** try "Full chip erase" or changing option bytes. It does not help and can lock the board.

## The firmware does not run although flashing succeeded
Most often the file is for the other chip (F411 × F401). F411 firmware does not start on an F401 board at all.
Check the marking on the chip and flash the right file.
