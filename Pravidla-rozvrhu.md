# Pravidla rozvrhu

## Časy hodin

12 hodin denně, 5 dní v týdnu, hodina = 45 minut:

`7:20 · 8:10 · 9:00 · 10:00 · 10:55 · 12:00 · 12:55 · 13:45 · 14:35 · 15:25 · 16:15 · 17:05`

**Raná hodina** = 7:20. **Odpolední** = 12:55 a později (nastavitelné).

## Pevná pravidla (nesmí se porušit)

- učitel, žák ani učebna nemohou být ve dvou hodinách současně,
- **žák nesmí mít víc než 7 hodin v kuse** – po sedmé hodině musí následovat aspoň hodina volna,
- žák nejvýše 8 hodin denně,
- stejný předmět téže skupiny nejvýše 2 hodiny denně,
- učitel nejvýše tolik hodin denně, kolik má nastaveno, a nic v době svého volna,
- limity raných a odpoledních hodin podle ročníku (tabulka níže),
- každá hodina musí mít vhodnou učebnu s dostatečnou kapacitou,
- skupiny volitelných jazyků a výchov stejného menu běží ve stejnou hodinu.

## Limity ročníků

| Ročník | Nejvíc raných hodin | Nejvíc odpoledních hodin |
|---|---|---|
| prima – tercie | 0 | 0 |
| kvarta | 1 | 1 |
| kvinta, první A | 2 | 2 |
| sexta – oktáva, druhá A – čtvrtá A | bez limitu | bez limitu |

Limity se počítají za den nebo za týden podle [[Nastavení]].

### Proč Report hlásí „AUTO-UVOLNĚNO“

Prima až tercie mají bez rané a odpolední hodiny k dispozici jen **25 hodin týdně** (8:10–12:45 × 5 dní), ale podle učebního plánu potřebují víc. Přísná pravidla tedy nejdou splnit. Generátor proto limit **co nejméně zvýší** (typicky na 1 odpolední hodinu denně) a napíše to do [[Reportu|Report]], například:

```
AUTO-UVOLNĚNO prima: kapacita 25 < potřeba 28 h ➡ raných 0 / odpoledních 0 ➡ raných 0 / odpoledních 1 (/den).
```

Trvalé řešení je buď povolit hodinu 12:55, nebo snížit hodinové dotace.

## Učebny

- **kmenová učebna** třídy slouží pro běžné předměty,
- **odborné učebny** mají přednost u svých předmětů; některé předměty se smí učit **jen** v odborné učebně (tělocvik v hale, plavání v bazénu, informatika, výtvarka, hudebka, praktika),
- když kmenová učebna není volná, může se hodina učit ve volné kmenové učebně jiné třídy.

## Lichý / sudý týden

Některé předměty se střídají po týdnech (například dramatická ↔ výtvarná výchova). V rozvrhu mají značku `L·` / `S·` a sdílejí jednu hodinu.

## Co generátor vylepšuje

Kromě pevných pravidel se snaží o co nejméně oken, málo raných a odpoledních hodin, semináře dopoledne a dvě hodiny stejného předmětu za sebou. Priority nastavíte váhami v [[Nastavení]].
