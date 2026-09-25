# Nastavení

Obrazovka **⚙ Nastavení** ovlivňuje, jak generátor rozvrh skládá.

## Generování

- **Časový limit** – jak dlouho smí výpočet běžet. Delší limit = obvykle lepší rozvrh. Když generátor najde rozvrh bez problémů a dlouho ho nezlepší, skončí dřív.
- **Semínko varianty (🎲)** – jiné číslo dá jinou variantu rozvrhu. Když se vám výsledek nelíbí, zkuste 🎲 a vygenerujte znovu.

## Limity ročníků

- **Za den / za týden** – jestli se limity raných a odpoledních hodin počítají za každý den, nebo za celý týden.
- **Začátek odpoledne** – od které hodiny se počítá „odpoledne“ (výchozí 12:55).
- **Auto-uvolnění** – když se hodiny třídy do povoleného času nevejdou, generátor limit minimálně zvýší a napíše to do [[Reportu|Report]]. Viz [[Pravidla rozvrhu]].
- **Limity tříd** – u jednotlivých tříd lze přepsat počet raných / odpoledních hodin; odškrtnuté pole znamená bez limitu.
- **Následníci tříd**.

## Váhy (priority)

Posuvníky určují, co je pro vás při skládání rozvrhu důležitější. Vyšší váha = generátor se tomu víc vyhýbá.

| Kritérium | Výchozí váha |
|---|---|
| okna (volné hodiny mezi hodinami) u žáků | 5 za hodinu |
| den, kdy žák začíná v 7:20 | 3 |
| odpolední hodiny | 1 (do kvinty) / 2 (od sexty) |
| dvouhodinový seminář odpoledne | 2 za hodinu |
| stejný předmět dvakrát za den | 2 |
| okno učitele | 1 |
| hodina preferované třídy učitele v 7:20 nebo odpoledne | 3 |

Tato kritéria jsou „měkká“ – generátor se jim snaží vyhnout, ale může je porušit. Pevná pravidla (kolize, 7 hodin v kuse…) porušit nesmí – viz [[Pravidla rozvrhu]].
