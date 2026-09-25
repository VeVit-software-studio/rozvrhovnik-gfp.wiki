# Průvodce novým rokem

Zelené tlačítko **✚ Vytvořit nový rok…** otevře průvodce, který z aktuálního roku připraví další školní rok: posune žáky o ročník, přidá nové žáky, zapíše propadlé a odchozí a přenese volitelné předměty.

Průvodce má 5 kroků (záložky nahoře v okně). Mezi kroky se dá vracet.

## 0 Rok

Označení nového roku – vyplní se samo (například 2027/28), dá se přepsat.

## 1 Noví žáci

Pro každou **vstupní třídu** (prima a první A) je textové pole. Napište nebo vložte jména – **jeden žák na řádek**:

```
Jana Nováková
Petr Svoboda
Nikola Dvořák; CH
```

- **Pohlaví** se odhadne ze jména (příjmení na -ová / -á = dívka). Když odhad nesedí, dopište za středník `; D` (dívka) nebo `; CH` (chlapec).
- **Načíst a rozdělit (15:15)** rozdělí žáky na skupiny angličtiny AJa/AJb napůl a s vyrovnaným poměrem dívek a chlapců.
- Žáka přesunete tlačítky **➡AJa / ➡AJb**, pohlaví opravíte výběrem, **⚖ Přerozdělit 15:15** rozdělí znovu.
- Náhled ukazuje například „15 žáků (8 D + 7 CH) · AJa 8 / AJb 7“.

## 2 Změny

Tabulka všech žáků. U každého vyberte, co se s ním na konci roku stane:

| Volba | Význam |
|---|---|
| **postupuje** | přejde do další třídy (výchozí) |
| **propadá** | zůstane ve stejné třídě |
| **odchází** | ze školy odchází, do nového roku se nepřenese |

- Sloupec **Nový rok** ukazuje, kam žák přejde. Maturanti (oktáva, čtvrtá A) odcházejí automaticky, zašedlí jsou i žáci, kteří už odešli.
- **Třída:** zúží seznam na jednu třídu.
- **Hledat jméno:** zúží seznam podle jména (nezáleží na velkých a malých písmenech). Dá se kombinovat s výběrem třídy.
- Nahoře vidíte, kolik žáků celkem propadá a odchází – počítají se všichni, i ti, které filtr právě skrývá.

## 3 Volitelné

Stejný editor jako na obrazovce [[Volitelné předměty]], ale nad novým rokem:

- katalogy voleb se zkopírují z minulého roku,
- **pokračující volby se přenesou automaticky** (3. jazyk, výtvarka / dramatka),
- nové volby doplníte ručně, importem z minulého roku, nebo **📝 Doplnit chybějící**.

> ⚠ Když se vrátíte do kroku 1 nebo 2, úpravy voleb z kroku 3 se zahodí.

## 4 Dokončení

Souhrn tříd (počet žáků, dívky / chlapci, AJa / AJb) a kontrola, jestli mají všichni kompletní volby.

Tlačítko **✔ Vytvořit rok a vygenerovat rozvrh**:

1. uloží dosavadní rok do historie (odtud se dají příště importovat volby a katalogy),
2. **smaže připnuté hodiny**,
3. spustí generování a po dokončení přepne na [[Report]].
