# Hardware and wiring

## Overview

```
                 ┌──────────────────────────────────────────────┐
   PADDLES       │              WeAct Black Pill                │
   3.5 mm jack ──┼─► B6 dit     STM32F411 or STM32F401          │   USB-C
   (TRS)       ──┼─► B7 dah     - contact bounce / noise filter  ├──────────► PC / phone (OTG) / power bank
               ──┼─► GND        - iambic B keyer, 20–40 WPM      │   USB keyboard (HID) + 5 V power
                 │              - speed announced in Morse       │
   BUZZER  ◄─────┼── B8         KEY button (PA0) on the board    │
   SPEAKER ◄─NPN─┼── A8         blue LED (PC13) on the board     │
   (either one)  │                                               │
   TRANSMITTER ◄─┼── B9 KEY ─► NPN ─► rig key input              │
               ◄─┼── B5 PTT ─► NPN ─► rig PTT input              │
                 └──────────────────────────────────────────────┘
```

No custom PCB is needed yet: a breadboard or a piece of perfboard and a few wires are enough.

## What to buy

| Part | Qty | Note |
|---|---|---|
| WeAct Black Pill (STM32F411CEU6 or STM32F401CxU6) | 1 | USB-C, BOOT0, NRST and KEY buttons. **Read the chip type on the package** – the firmware differs. |
| 3.5 mm stereo jack socket | 1 | panel or PCB mount, for the paddles |
| **either** active buzzer 3–5 V, Ø 12 mm | 1 | e.g. 32SC4120LF – **active** = beeps by itself on 3 V. Fixed pitch (~4 kHz). → pin **B8** |
| **or** mini speaker 8 Ω + 150 Ω resistor (simplest), or passive transducer Ø 12 mm / speaker + NPN transistor + 1N4148 + 1 kΩ + 10 kΩ (louder) | 1 | sine tone, pitch and volume set from the application. → pin **A8** |
| USB-C cable (+ OTG adapter for a phone) | 1 | |
| optional: 2× 4.7 kΩ, 2× 1 kΩ, 2× 22 nF | | noise filter for the paddle inputs |
| optional (transmitter): 2× NPN (2N2222/BC547), 2× 2.2 kΩ, 2× 47 kΩ, jack(s) for the rig | | KEY and PTT outputs |

### F411 or F401?
The square chip in the middle of the board is marked `STM32F411CEU6`, or `STM32F401CCU6` / `STM32F401CDU6` /
`STM32F401CEU6`. The "Black Pill" print on the board does not tell – both variants are sold under the same name.

## Pins (same on F411 and F401)

| Pin label | Function | Connect to |
|---|---|---|
| **B6** | dit paddle | jack tip |
| **B7** | dah paddle | jack ring |
| **B8** | sidetone, buzzer | active buzzer (+) |
| **A8** | sidetone, speaker | speaker via 100–150 Ω, or base resistor of the speaker transistor |
| **B9** | KEY output | base resistor of the KEY transistor |
| **B5** | PTT output | base resistor of the PTT transistor |
| **G** | ground | jack sleeve, buzzer (−), transistor emitters |

The same firmware drives **both** sidetone outputs at once – connect either a buzzer to B8 or a speaker to A8 (or both).
| KEY, LED | button and LED | nothing, already on the board |

**Do not use:** A11, A12 (USB), A13, A14 (SWD), B2 (BOOT1).

## Paddles and buzzer

```
  PADDLES – 3.5 mm stereo jack                     BLACK PILL
    tip    (dit) ────────────────────────────────► B6
    ring   (dah) ────────────────────────────────► B7
    sleeve (ground) ─────────────────────────────► G (GND)

  ACTIVE BUZZER
    (+) ─────────────────────────────────────────► B8
    (−) ─────────────────────────────────────────► G (GND)
```

- **Buzzer polarity matters:** + is usually the longer lead or marked "+".
- **Too loud?** A 100–470 Ω resistor in series. (Lowering the volume by PWM does not work with an active buzzer.)
- **Dits and dahs swapped?** Swap tip and ring, or turn the paddles around.

### Noise filter (recommended)
The firmware filters contact bounce itself, but a long cable or a nearby transmitter can inject spikes. For each paddle (B6 and B7):

```
                     3V3
                      │
                    [4k7]
                      │
  jack tip ───[1k]────┼──────► B6
                      │
                    [22n]
                      │
                     GND
```

## Speaker instead of the buzzer

Use this for a softer tone: since firmware 0.4.3 a **sine tone** (default 700 Hz, 5 ms soft edges, no clicks; pitch
300–1200 Hz and volume 0–300 % from the application). It uses pin **A8**; the firmware is the same.

**Simplest:** an 8 Ω mini speaker with a **100–150 Ω resistor** in series, straight from A8 to GND – no transistor.
With 100 Ω the pin is at its current limit (~25–30 mA peak); 150 Ω is safer. If it is too quiet, raise the volume
above 100 % (up to 300 %, closer to a square wave) or use the transistor stage below.

Part: a **passive electromagnetic transducer Ø 12 mm** (same size and 7.6 mm pin pitch as the 12 mm buzzer), coil
16–42 Ω, rated 3–5 V – e.g. Same Sky/CUI CEM-1203(42) or a generic "12085 passive 16 Ω" type (check the datasheet).
For a fuller, lower tone: a **mini speaker Ø 20–28 mm, 8 Ω** with a 33–47 Ω series resistor.
A passive part must **not** beep on DC – if it does, it is an active buzzer.

```
   5V ───┬────────────┐
         │            │
     (+) TRANSDUCER   1N4148 (cathode to 5V)
     (−) │            │
         ├────────────┘
         │  [10–47 Ω, optional, limits the coil current]
         │
         └──────── collector
                        NPN 2N2222 / S8050 (BC547 only with the 12 mm transducer, not with an 8 Ω speaker)
   A8 ──[1k]──┬──── base
              │
           [10k]    keeps the transistor off while A8 floats (reset, bootloader)
              │
   G  ────────┴──── emitter
```

## KEY and PTT outputs for a transmitter

Each output switches the rig's key or PTT line to ground through an NPN transistor (open collector, for modern rigs):

```
                          collector ─────► rig KEY input (jack tip)   – B5 the same for PTT
   B9 ──[2.2k]──┬── base  NPN 2N2222 / BC547
                │         emitter ───────► rig ground (jack sleeve) and G
             [47k]
                │
   G  ──────────┘
```

- **The 47 kΩ resistor is required:** while the board starts or is in the bootloader, the pins float; without it the rig could key.
- **KEY** follows every dit and dah exactly. **PTT** closes with the first element and opens **500 ms after the last one**.
- **No galvanic isolation yet:** the computer's USB ground is connected to the rig ground. Check your rig's key/PTT input:
  it must be a low-voltage line switched to ground (≤ 12 V, a few mA). Older rigs with high voltage or positive keying are
  not supported.
- There is no training/transmit switch yet: **unplug the rig cable for training.** Nothing from USB can ever key the
  outputs – only the paddles.

## Power
The key takes power only from USB-C (5 V), under 100 mA. It works from a computer, a charger, a phone (OTG) or a power bank.
Some power banks switch off at low load; use one with a low-current mode.

## Electrical data
| | |
|---|---|
| Paddle inputs | 3.3 V logic, internal pull-up (~40 kΩ), contact current < 0.1 mA (~0.7 mA with an external 4.7 kΩ) |
| Sidetone outputs | B8: 3.3 V for an active buzzer up to ~10 mA; A8: 48 kHz PWM sine tone, 3.3 V – 8 Ω speaker via 100–150 Ω, or a transistor base |
| KEY/PTT outputs B9/B5 | 3.3 V logic to a transistor base, active HIGH |
| Supply | < 100 mA from USB 5 V |

## Enclosure and paddles (3D print)

A printable enclosure with built-in paddles (designed in Onshape): STL files in
[`mechanics/`](https://github.com/OK2MTW/morse-key-hw/tree/main/mechanics) of the repository, licensed
**CC BY-NC 4.0** (free to print, modify and share, not for sale). The paddle contacts are set screws in the side
walls and a spring centres the paddles; they are not in the model.

![Printed enclosure](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/docs/images/enclosure-photo.jpg)
