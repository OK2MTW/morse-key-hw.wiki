# První nahrání firmwaru (nový modul z e-shopu)

Nová deska Black Pill má od výroby jen tovární bootloader **USB DFU**. Přes něj **jednou** nahrajete soubor, který
obsahuje náš bootloader (USB disk) i firmware klíče. Pak už se aktualizuje jen kopírováním souboru, viz
[Aktualizace firmwaru](Aktualizace-firmwaru).

**Potřebujete počítač** (Windows, macOS nebo Linux). Telefon na první nahrání nestačí.

## 1. Stáhněte soubor podle čipu

| Čip na desce | Soubor |
|---|---|
| STM32F411CEU6 | [cwkey-0.1.1-f411-full.bin](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/dist/cwkey-0.1.1/cwkey-0.1.1-f411-full.bin) |
| STM32F401CCU6 / CDU6 / CEU6 | [cwkey-0.1.1-f401-full.bin](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/dist/cwkey-0.1.1/cwkey-0.1.1-f401-full.bin) |

Jak poznat čip: [Hardware a zapojení](Hardware-a-zapojeni#jak-poznat-f411-a-f401).

## 2. Nainstalujte STM32CubeProgrammer

Oficiální nástroj výrobce čipu, zdarma: <https://www.st.com/en/development-tools/stm32cubeprog.html>
→ *Get Software* → přijmout licenci.

- ST si vyžádá e-mail (pošle odkaz ke stažení) nebo účet myST.
- Instalátor je velký (stovky MB).
- Na **Windows** při instalaci nechte zaškrtnuté **ovladače**, nástroj si sám nainstaluje ovladač pro DFU.

Na macOS a Linuxu jde místo toho použít malý `dfu-util` (kap. 5).

## 3. Přepněte desku do DFU

1. Připojte desku USB kabelem k počítači.
2. **Držte BOOT0**, krátce stiskněte **NRST**, pusťte **BOOT0**.
3. Deska se ohlásí jako „STM32 BOOTLOADER“. LED nesvítí.

## 4. Nahrajte soubor

1. Spusťte STM32CubeProgrammer.
2. Vpravo nahoře v seznamu vyberte **USB** (místo ST-LINK) → tlačítko obnovit (šipky) → Port **USB1** → **Connect**.
3. Vpravo se zobrazí čip (*STM32F411xC/E* nebo *STM32F401xD/E*). **Zkontrolujte, že odpovídá staženému souboru.**
4. Vlevo ikona **Erasing & Programming** (šipka dolů do čipu).
5. **File path:** vyberte stažený `…-full.bin`.
6. **Start address:** `0x08000000`.
7. Zaškrtněte **Verify programming**. *Skip flash erase before programming* a *Run after programming* nechte
   **nezaškrtnuté**.
8. **Start Programming** → počkejte na „File download complete“ a „Download verified successfully“.
9. **Disconnect** (vpravo nahoře).
10. Na desce stiskněte **NRST**.

> ⚠️ **Nemačkejte „Full chip erase“ a neměňte nic v záložce „OB“ (Option bytes).** Není to potřeba a špatné
> nastavení option bytes může desku zablokovat.

## 5. Příkazová řádka (pro pokročilé)

STM32CubeProgrammer:
```
STM32_Programmer_CLI -c port=USB1 -w cwkey-0.1.1-f411-full.bin 0x08000000 -v
```
dfu-util (macOS: `brew install dfu-util`, Linux: `sudo apt install dfu-util`):
```
dfu-util -a 0 -d 0483:df11 -s 0x08000000 -D cwkey-0.1.1-f411-full.bin
```
Pro F401 použijte `…-f401-full.bin`. Nikdy nepoužívejte `-e all`, `-ob`, `-rdu` ani `:mass-erase`.

## 6. Hotovo

Po NRST LED **jednou dlouze blikne** a v systému se objeví nová klávesnice. Připojte pádla a vyzkoušejte, viz
[Ovládání a použití](Ovladani-a-pouziti).

Nepovedlo se? → [Řešení potíží](Reseni-potizi#první-nahrání-přes-dfu-selhalo).
