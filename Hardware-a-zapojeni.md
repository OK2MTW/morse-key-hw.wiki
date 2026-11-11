# Hardware a zapojení

## Přehled

```
                 ┌──────────────────────────────────────────────┐
   PÁDLA         │              WeAct Black Pill                │
   jack 3,5 mm ──┼─► B6 tečka   STM32F411 nebo STM32F401        │   USB-C
   (TRS)       ──┼─► B7 čárka   ─ filtr zákmitů a rušení         ├──────────► PC / telefon (OTG) / power banka
               ──┼─► GND        ─ klíčovač iambic B, 20–60 WPM   │   USB klávesnice (HID) + napájení 5 V
                 │              ─ ohlášení rychlosti Morseovkou  │
   BZUČÁK  ◄─────┼── B8         tlačítko KEY (PA0) na desce      │
   aktivní ◄─────┼── GND        modrá LED (PC13) na desce        │
                 └──────────────────────────────────────────────┘
```

Vlastní DPS zatím není potřeba. Stačí nepájivé pole, nebo kousek univerzální destičky a pár drátů.

## Co koupit

| Díl | Ks | Poznámka |
|---|---|---|
| WeAct Black Pill (STM32F411CEU6 nebo STM32F401CxU6) | 1 | Na desce je USB-C a tlačítka BOOT0, NRST a KEY. **Typ čipu přečtěte z pouzdra**, firmware je pro každý jiný. |
| zdířka jack 3,5 mm stereo | 1 | do panelu nebo do DPS |
| aktivní bzučák 3–5 V, Ø 12 mm | 1 | např. 32SC4120LF. Musí být **aktivní** (s oscilátorem): po připojení na 3 V sám píská. |
| kabel USB-C (+ OTG redukce pro telefon) | 1 | |
| odpory 4,7 kΩ a 1 kΩ, kondenzátory 22 nF | 2+2+2 | volitelně, filtr proti rušení |
| odpor 100–470 Ω | 1 | volitelně, ztišení bzučáku |

### Jak poznat F411 a F401
Na čtverečku čipu uprostřed desky je nápis `STM32F411CEU6`, nebo `STM32F401CCU6`, `STM32F401CDU6`, `STM32F401CEU6`.
Nápis „Black Pill“ na desce typ čipu neurčuje, prodávají se obě varianty.

## Piny

| Pin (popisek) | Funkce | Připojit |
|---|---|---|
| **B6** | pádlo tečka | hrot jacku |
| **B7** | pádlo čárka | kroužek jacku |
| **B8** | bzučák | (+) bzučáku |
| **G** | zem | objímka jacku, (−) bzučáku |
| KEY, LED | tlačítko a LED na desce | nic, už jsou na desce |

**Nepoužívat:** A11, A12 (USB), A13, A14 (SWD), B2 (BOOT1).

## Zapojení

```
  PÁDLA – jack 3,5 mm stereo                       BLACK PILL
    hrot    (tečka) ─────────────────────────────► B6
    kroužek (čárka) ─────────────────────────────► B7
    objímka (zem)   ─────────────────────────────► G (GND)

  AKTIVNÍ BZUČÁK
    (+) ─────────────────────────────────────────► B8
    (−) ─────────────────────────────────────────► G (GND)
```

- **Polarita bzučáku:** + je obvykle delší vývod nebo je u něj značka „+“. Obráceně nepíská.
- **Tečky a čárky prohozené?** Prohoďte hrot a kroužek, nebo otočte pádla.

### Filtr proti rušení (doporučeno)
Kontakty pádel vstupy sepnou proti zemi. Firmware filtruje zákmity sám, ale delší kabel nebo blízký vysílač může do
vstupů zanést špičky. Pro každé pádlo (B6 i B7):

```
                     3V3
                      │
                    [4k7]
                      │
  hrot jacku ──[1k]───┼──────► B6
                      │
                    [22n]
                      │
                     GND
```

### Hlasitost bzučáku
- **Tišší:** odpor 100–470 Ω do série s bzučákem. Ztlumení firmwarem (PWM) jsme zkoušeli a u aktivního bzučáku
  nefunguje: buď hraje stejně, nebo vůbec.
- **Hlasitější:** (+) bzučáku na **5V**, (−) na kolektor tranzistoru NPN (BC547, 2N2222), emitor na GND, báze přes
  2,2 kΩ z B8.

## Napájení
Celý klíč bere proud jen z USB-C (5 V) a méně než 100 mA. Funguje z počítače, nabíječky, telefonu přes OTG i z power
banky. Některé power banky se při malém odběru samy vypínají, pak pomůže banka s režimem pro malý odběr.

## Elektrické údaje
| | |
|---|---|
| Vstupy pádel | logika 3,3 V, vnitřní pull-up (~40 kΩ), proud kontaktem < 0,1 mA (s vnějším 4,7 kΩ ~0,7 mA) |
| Výstup bzučáku | 3,3 V při tónu, jen pro aktivní bzučák s odběrem do ~10 mA |
| Odběr | < 100 mA z USB 5 V |
