# Usage

## KEY button and LED

| Action | Result |
|---|---|
| short press **KEY** | next speed: 20 → 24 → 28 → 32 → 36 → 40 → 20 WPM (from any other speed: the next step above). After power-up the key always starts at 20 WPM. The sidetone sends the new number in Morse, already at the new speed. |
| long press **KEY** (1 s) | switches the USB mode **B ↔ C**, the sidetone sends "B" or "C" (while you still hold the button) |
| paddle during an announcement | stops the announcement |
| blue LED after power-up | **1 long blink** = all fine, **3 short** = the crystal did not start (USB may misbehave) |
| blue LED while keying | lights for every dit and dah |

Since 0.4.0 the key **remembers its settings** (saved about 5 s after the last change). Factory defaults (20 WPM, mode B):
**hold KEY while plugging in** – the sidetone sends "R".

## Settings from the application (since 0.4.0)
In Chrome/Edge (PC, Android) and Firefox the key also appears as a MIDI device "CW Key". An application can then read and
change all settings – speed 5–60 WPM, iambic A/B, dah ratio, weight, element memory, paddle swap, USB mode, sidetone on/off,
speaker pitch (300–1200 Hz) and volume (0–300 %, above 100 % louder and harder), PTT on/off, lead and hang time – and switch the key into its bootloader for a firmware update.
Nothing on this channel can key the transmitter. Test page:
[tools/miditest.html](https://github.com/OK2MTW/morse-key-hw/blob/main/tools/miditest.html) (open it from https or localhost).
Safari / iPhone have no Web MIDI; there the button is the only control.

## Keyer
- **Iambic B** with element memory: pressing the other paddle during a dit or dah is remembered and sent after it.
  Squeezing both paddles alternates dits and dahs.
- Single-lever paddles work with the same wiring.
- Dah : dit = 3 : 1, gap between elements = one dit.
- A short tap always gives exactly one dit (since 0.1.1).
- A straight key is not supported yet (it would act as a held dit paddle).

## What the key sends to the computer

The key is a USB keyboard. Keys only go to the window that has **focus** (click into the trainer page).

| Mode | Keys | Use with |
|---|---|---|
| **B** (default) | **F13** held for the duration of each dit and dah | the Morse Trainer application ("HW keyer" mode) |
| **C** | F13 as in B **+ Left Ctrl** = dit paddle, **Right Ctrl** = dah paddle | trainers using the Ctrl keys (Vail, VBand, morsecode.world) – they run their own keyer and read only Ctrl |

F13 is provisional (iPhone behaviour is still being checked). Details for developers:
[docs/key-interface.md](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/key-interface.md).

## Keying a transmitter (KEY / PTT)
- **KEY** (B9) is closed for every dit and dah, **PTT** (B5) from the first element until **500 ms after the last one**.
- Only the paddles key the outputs – never the computer, never the speed/mode announcements.
- There is no training/transmit switch yet: unplug the rig cable when you only want to practise.
- Wiring: [Hardware and wiring](Hardware-and-Wiring#key-and-ptt-outputs-for-a-transmitter).

## Connecting to a phone
- **Android:** USB-C cable or OTG adapter. The key shows up as a keyboard.
- **iPhone/iPad:** with USB-C directly; with Lightning via the "Lightning to USB 3 Camera Adapter".
  Key behaviour in Safari is still being verified.

## Without a computer
Powered from a power bank, the key keys and plays the sidetone – a stand-alone keying trainer (and it can key a rig).
