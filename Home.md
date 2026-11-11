# CW Key – USB klíčovač pro telegrafní pádla

Vítejte na wiki projektu [morse-key-hw](https://github.com/OK2MTW/morse-key-hw). **CW Key** je malý klíčovač
postavený na levné desce **WeAct Black Pill**. Připojíte k němu iambická nebo jednopáková pádla a on:

- sám tvoří tečky a čárky se strojovým časováním (iambic B, 20–60 WPM),
- hned je pípá do bzučáku, takže příposlech nemá zpoždění,
- posílá klíčování do počítače nebo telefonu jako **USB klávesnice**, bez ovladačů, do libovolného prohlížeče.

Je určený hlavně pro trénink vysílání Morseovky ve webové aplikaci (projekt Morse Trainer). V režimu C funguje
i s trenéry, které používají klávesy Ctrl (Vail, VBand, morsecode.world).

## Kde začít

1. [Hardware a zapojení](Hardware-a-zapojeni): co koupit a jak to propojit.
2. [První nahrání firmwaru](Prvni-nahrani-firmwaru): nový modul z e-shopu, jednou, na počítači.
3. [Ovládání a použití](Ovladani-a-pouziti): tlačítko, režimy, rychlosti, LED.
4. [Aktualizace firmwaru](Aktualizace-firmwaru): když už je v modulu náš bootloader (USB disk).
5. [Řešení potíží](Reseni-potizi).

## Stav projektu

Prototyp, firmware **0.1.1**. Hotový je klíčovač, filtr pádel, bzučák, ovládání tlačítkem a USB klávesnice.
Připravuje se sluchátkový výstup s mixem zvuku z PC, galvanicky oddělené výstupy KEY/PTT pro vysílač, pamatování
nastavení a nastavování z aplikace přes USB MIDI. Plán je v [docs/plan-etap.md](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/plan-etap.md).

## Podrobná dokumentace (v repozitáři)

- [Zadání a požadavky](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/spec-klic.md)
- [Nahrávání firmwaru: technická specifikace (i pro webovou aplikaci)](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/nahravani-fw.md)
- [Co klíč posílá do USB (pro vývojáře aplikací)](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/klic-rozhrani.md)
