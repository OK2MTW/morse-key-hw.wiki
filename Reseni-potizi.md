# Řešení potíží

## Klíč po připojení nereaguje
- **LED po zapnutí nebliká vůbec:** firmware nejspíš chybí, nebo je pro jiný čip. Zkuste 2× NRST: když se objeví disk,
  nahrajte správný `.uf2` ([Aktualizace](Aktualizace-firmwaru)). Když se disk neobjeví, deska ještě nemá náš
  bootloader, postupujte podle [Prvního nahrání](Prvni-nahrani-firmwaru).
- **LED 3× krátce blikne:** nenaskočil krystal 25 MHz, deska běží na záložní takt a USB může být nespolehlivé.
  Zkuste jiný kabel a port. Pokud to trvá, deska je vadná.
- **V systému se neobjeví klávesnice:** zkuste jiný kabel (některé kabely USB-C jen nabíjejí) a jiný port.

## Klávesy nechodí do aplikace
- Klikněte do okna trenéru, klávesy jdou jen do okna s fokusem.
- Zkontrolujte režim: aplikace Morse Trainer potřebuje režim **B** (klávesa F13). Trenéry s klávesami Ctrl (Vail,
  VBand…) potřebují režim **C** (dlouhý stisk KEY, bzučák odvysílá „C“).

## Pádla
- **Tečky a čárky jsou prohozené:** prohoďte hrot a kroužek jacku, nebo otočte pádla.
- **Jeden stisk občas dá dvě tečky:** máte firmware starší než 0.1.1, aktualizujte.
- **Náhodné prvky, hlavně při vysílání nebo s dlouhým kabelem:** doplňte filtr (4,7 kΩ, 1 kΩ, 22 nF), viz
  [Hardware a zapojení](Hardware-a-zapojeni#filtr-proti-rušení-doporučeno).

## Bzučák
- **Nepíská:** zkontrolujte polaritu (+ na B8). Bzučák musí být **aktivní** (po připojení na 3 V sám píská).
  Pasivní piezo s tímto firmwarem nehraje.
- **Je moc hlasitý:** odpor 100–470 Ω do série.

## Disk bootloaderu se neobjeví (2× NRST)
- Oba stisky musí být rychle po sobě, do půl sekundy. Když se mezitím rozběhne klíč, druhý stisk byl pozdě.
- Pokud se disk neobjeví nikdy, deska ještě nemá náš bootloader → [První nahrání firmwaru](Prvni-nahrani-firmwaru).

## První nahrání přes DFU selhalo
- **STM32CubeProgrammer desku nevidí:** zkontrolujte, že je v DFU (BOOT0 držet, NRST stisknout, BOOT0 pustit) a že je
  vybrané **USB**, ne ST-LINK. Na Windows musí být nainstalované ovladače z instalátoru STM32CubeProgrammer.
- **Zápis skončí chybou nebo se zasekne:** u některých kusů s F411 tovární DFU občas uvázne. Odpojte USB, znovu
  přepněte do DFU a zkuste **ještě jednou**. Opakovanými pokusy to nespravíte.
- **Pořád nejde:** deska jde zprovoznit programátorem **ST-Link** přes čtyři piny SWD na konci desky (3V3, SWDIO, SWCLK, GND),
  viz [docs/nahravani-fw.md, kap. 7](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/nahravani-fw.md#7-záchrana).
- **Nikdy** nezkoušejte „Full chip erase“ ani změny option bytes. Nepomůžou a mohou desku zablokovat.

## Program na desce nefunguje, i když nahrání proběhlo
Nejčastěji je nahraný soubor pro jiný čip (F411 × F401). Firmware pro F411 na desce s F401 vůbec nenaběhne.
Ověřte nápis na čipu a nahrajte správný soubor.
