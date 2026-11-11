# Firmware update (UF2 USB drive)

For a board that already has our package (see [First firmware installation](First-Firmware-Installation)).
No program is needed – just copy a file. Works on Windows, macOS and Linux.

## Steps

1. Connect the key to the computer.
2. **Press NRST twice quickly** (both presses within half a second).
3. A USB drive appears:

   | Drive name | Chip |
   |---|---|
   | **STMF411BOOT** | STM32F411 |
   | **BlackPill** | STM32F401 |

4. Copy the file **for the same chip and for what is connected to B8**:

   | Chip | Active buzzer | Speaker / passive transducer |
   |---|---|---|
   | STM32F411 | [cwkey-f411-buzzer.uf2](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/latest/cwkey-f411-buzzer.uf2) | [cwkey-f411-speaker.uf2](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/latest/cwkey-f411-speaker.uf2) |
   | STM32F401 | [cwkey-f401-buzzer.uf2](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/latest/cwkey-f401-buzzer.uf2) | [cwkey-f401-speaker.uf2](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/latest/cwkey-f401-speaker.uf2) |

5. The key writes the file, restarts by itself and **the drive disappears**. The system may say the drive was not
   ejected properly – that is fine.
6. Done – the key shows up as a keyboard again.

## Where is the newest version
The links above always point to the newest release (folder
[firmware/latest](https://github.com/OK2MTW/morse-key-hw/tree/main/firmware/latest)). Older versions and release notes:
[Releases](https://github.com/OK2MTW/morse-key-hw/releases), changes also in the
[version history](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/firmware-flashing.md#9-firmware-version-history).

## What is on the drive
| File | Content |
|---|---|
| `INFO_UF2.TXT` | bootloader version and board type (`Model:`, `Board-ID:`) |
| `CURRENT.UF2` | the firmware currently in the key (backup, read only) |
| `INDEX.HTM` | link to the bootloader project |

## I copied the file for the wrong chip
Nothing is broken – the bootloader stays. The key just does not start (LED does not blink, no keyboard appears).
Press NRST twice again and copy the right file. A wrong buzzer/speaker variant only gives no or a strange sidetone –
copy the other one.
