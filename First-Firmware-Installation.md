# First firmware installation (a new board from the shop)

A new Black Pill only has the factory **USB DFU** bootloader. Use it **once** to write a file that contains our bootloader
(USB drive) and the keyer firmware. After that, updates are just a file copy – see [Firmware update](Firmware-Update).

**You need a computer** (Windows, macOS or Linux). A phone is not enough for the first installation.

## 1. Download the file for your chip

| Chip on the board | File |
|---|---|
| STM32F411CEU6 | [cwkey-f411-full.bin](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/latest/cwkey-f411-full.bin) |
| STM32F401CCU6 / CDU6 / CEU6 | [cwkey-f401-full.bin](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/latest/cwkey-f401-full.bin) |

How to tell the chip: [Hardware and wiring](Hardware-and-Wiring#f411-or-f401). The file contains the **buzzer** firmware;
with a speaker, copy the speaker `.uf2` afterwards ([Firmware update](Firmware-Update)).

## 2. Install STM32CubeProgrammer

The official tool from the chip maker, free: <https://www.st.com/en/development-tools/stm32cubeprog.html>
→ *Get Software* → accept the licence.

- ST asks for an e-mail (sends a download link) or a myST account.
- The installer is large (hundreds of MB).
- On **Windows** keep the **drivers** checked during installation – the tool installs the DFU driver itself.

On macOS and Linux you can use the small `dfu-util` instead (step 5).

## 3. Put the board into DFU mode

1. Connect the board to the computer with a USB cable.
2. **Hold BOOT0**, briefly press **NRST**, release **BOOT0**.
3. The board shows up as "STM32 BOOTLOADER". The LED is off.

## 4. Write the file

1. Start STM32CubeProgrammer.
2. Top right: select **USB** in the list (instead of ST-LINK) → refresh (arrows) → Port **USB1** → **Connect**.
3. The chip appears on the right (*STM32F411xC/E* or *STM32F401xD/E*). **Check that it matches the file you downloaded.**
4. On the left, the **Erasing & Programming** icon (arrow down into the chip).
5. **File path:** select the downloaded `…-full.bin`.
6. **Start address:** `0x08000000`.
7. Check **Verify programming**. Leave *Skip flash erase before programming* and *Run after programming* **unchecked**.
8. **Start Programming** → wait for "File download complete" and "Download verified successfully".
9. **Disconnect** (top right).
10. Press **NRST** on the board.

> ⚠️ **Do not press "Full chip erase" and do not change anything on the "OB" (Option bytes) tab.** It is not needed,
> and wrong option byte settings can lock the board.

## 5. Command line (advanced)

STM32CubeProgrammer:
```
STM32_Programmer_CLI -c port=USB1 -w cwkey-f411-full.bin 0x08000000 -v
```
dfu-util (macOS: `brew install dfu-util`, Linux: `sudo apt install dfu-util`):
```
dfu-util -a 0 -d 0483:df11 -s 0x08000000 -D cwkey-f411-full.bin
```
For F401 use `cwkey-f401-full.bin`. Never use `-e all`, `-ob`, `-rdu` or `:mass-erase`.

## 6. Done

After NRST the LED **blinks once, long**, and a new keyboard appears in the system. Connect the paddles and try it –
see [Usage](Usage).

Did not work? → [Troubleshooting](Troubleshooting#first-installation-over-dfu-failed).
