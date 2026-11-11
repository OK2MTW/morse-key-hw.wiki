# Ovládání a použití

## Tlačítko KEY a LED

| Akce | Výsledek |
|---|---|
| krátký stisk **KEY** | další rychlost: 20 → 30 → 40 → 50 → 60 → 20 WPM. Bzučák nové číslo odvysílá Morseovkou, už novou rychlostí. |
| dlouhý stisk **KEY** (1 s) | přepne režim USB **B ↔ C**, bzučák odvysílá „B“ nebo „C“ (ještě během držení) |
| stisk pádla během ohlášení | ohlášení přeruší |
| modrá LED po zapnutí | **1 dlouhé bliknutí** = vše v pořádku, **3 krátká** = nenaskočil krystal (USB může zlobit) |
| modrá LED při klíčování | svítí po dobu každé tečky a čárky |

Po zapnutí je vždy **20 WPM a režim B**. Nastavení se zatím po vypnutí nepamatuje.

## Klíčovač
- **Iambic B** s pamětí prvku: stisk druhého pádla během tečky nebo čárky se zapamatuje a odvysílá po ní.
  Při squeeze (obě pádla) se tečky a čárky střídají.
- Jednopáková pádla fungují na stejném zapojení.
- Poměr čárka : tečka = 3 : 1, mezera mezi prvky = 1 tečka.
- Krátký stisk dá vždy jen jednu tečku (od verze 0.1.1).
- Ruční (rovný) klíč zatím podporovaný není. Choval by se jako držené pádlo tečky.

## Co klíč posílá do počítače

Klíč je USB klávesnice. Klávesy chodí jen do okna, které má **fokus** (kliknutí do stránky trenéru).

| Režim | Klávesy | Kdy použít |
|---|---|---|
| **B** (výchozí) | **F13** stisknutá po dobu každé tečky a čárky | aplikace Morse Trainer, režim „HW klíčovač“ |
| **C** | F13 jako v B **+ Levý Ctrl** = pádlo tečka, **Pravý Ctrl** = pádlo čárka | trenéry s klávesami Ctrl (Vail, VBand, morsecode.world). Ty používají vlastní klíčovač a čtou jen Ctrl. |

Klávesa F13 je zatím prozatímní (ověřuje se chování iPhonu). Podrobnosti pro vývojáře:
[docs/klic-rozhrani.md](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/klic-rozhrani.md).

## Připojení k telefonu
- **Android:** USB-C kabel nebo OTG redukce. Klíč se ohlásí jako klávesnice.
- **iPhone/iPad:** s USB-C přímo, se starším konektorem Lightning přes „Lightning to USB 3 Camera Adapter“.
  Chování kláves v Safari se ještě ověřuje.

## Bez počítače
Klíč napájený z power banky klíčuje a hraje do bzučáku, tedy jako samostatný trenažér na klíčování.
