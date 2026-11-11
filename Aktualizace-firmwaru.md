# Aktualizace firmwaru (USB disk UF2)

Platí pro desku, do které už byl nahraný náš balíček (viz [První nahrání firmwaru](Prvni-nahrani-firmwaru)).
Žádný program není potřeba, stačí zkopírovat soubor. Funguje na Windows, macOS i Linuxu.

## Postup

1. Připojte klíč k počítači.
2. **Dvakrát rychle stiskněte NRST** (oba stisky do půl sekundy).
3. Objeví se USB disk:

   | Název disku | Čip |
   |---|---|
   | **STMF411BOOT** | STM32F411 |
   | **BlackPill** | STM32F401 |

4. Zkopírujte na disk soubor **pro stejný čip**:

   | Čip | Soubor (verze 0.1.1) |
   |---|---|
   | STM32F411 | [cwkey-0.1.1-f411.uf2](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/dist/cwkey-0.1.1/cwkey-0.1.1-f411.uf2) |
   | STM32F401 | [cwkey-0.1.1-f401.uf2](https://raw.githubusercontent.com/OK2MTW/morse-key-hw/main/firmware/dist/cwkey-0.1.1/cwkey-0.1.1-f401.uf2) |

5. Klíč soubor zapíše, sám se restartuje a **disk zmizí**. Systém může hlásit „disk nebyl správně odpojen“, to je
   v pořádku.
6. Hotovo. Klíč se zase ohlásí jako klávesnice.

## Kde najdu nejnovější verzi
Adresář [firmware/dist](https://github.com/OK2MTW/morse-key-hw/tree/main/firmware/dist): každá verze má vlastní
složku `cwkey-<verze>`. Změny jsou v
[historii verzí](https://github.com/OK2MTW/morse-key-hw/blob/main/docs/nahravani-fw.md#9-historie-verzí-firmwaru).

## Co je na disku
| Soubor | Obsah |
|---|---|
| `INFO_UF2.TXT` | verze bootloaderu a typ desky (`Model:`, `Board-ID:`) |
| `CURRENT.UF2` | aktuálně nahraný firmware (záloha, jen ke čtení) |
| `INDEX.HTM` | odkaz na projekt bootloaderu |

## Nahrál jsem omylem soubor pro jiný čip
Nic se nestalo, bootloader zůstává. Klíč se jen nerozběhne (LED nebliká, klávesnice se neobjeví). Znovu 2× NRST
a zkopírujte správný soubor.
