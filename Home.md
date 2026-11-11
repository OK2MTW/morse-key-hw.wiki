# CW Key – a USB keyer for Morse paddles

Welcome to the wiki of [morse-key-hw](https://github.com/OK2MTW/morse-key-hw). **CW Key** is a small keyer built on a
cheap **WeAct Black Pill** board. Connect iambic or single-lever paddles and it:

- forms dits and dahs with machine timing (iambic B, 20–60 WPM),
- plays them immediately on a buzzer or speaker, so the sidetone has no delay,
- sends the keying to a computer or phone as a **USB keyboard**, without drivers, to any browser,
- can key a transmitter through its KEY and PTT outputs.

It is made mainly for practising Morse sending with a web application (the Morse Trainer project). In mode C it also works
with trainers that use the Ctrl keys (Vail, VBand, morsecode.world).

## Where to start

1. [Hardware and wiring](Hardware-and-Wiring) – what to buy and how to connect it.
2. [First firmware installation](First-Firmware-Installation) – a new board from the shop, once, on a computer.
3. [Usage](Usage) – button, modes, speeds, LED, KEY/PTT.
4. [Firmware update](Firmware-Update) – when the board already has our bootloader (USB drive).
5. [Troubleshooting](Troubleshooting).

## Project status

Prototype, firmware **0.4.0**. Done: keyer, paddle filter, buzzer and speaker sidetone outputs, button control, USB keyboard,
KEY/PTT outputs, settings stored in the key and adjustable from the application over USB MIDI (0.4.0 is not yet tested on
hardware). Planned: headphone output with PC audio mix, galvanically isolated KEY/PTT with a training/transmit switch.
Plan: [docs/stage-plan.md](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/stage-plan.md).

## Detailed documentation (in the repository)

- [Requirements](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/specification.md)
- [Firmware flashing – technical specification (also for web applications)](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/firmware-flashing.md)
- [What the key sends over USB (for application developers)](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/key-interface.md)
