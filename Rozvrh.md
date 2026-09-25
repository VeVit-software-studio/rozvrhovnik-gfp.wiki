# Rozvrh

Obrazovka **📅 Rozvrh** zobrazuje vygenerovaný rozvrh a umožňuje ho ručně upravit.

## Zobrazení

Nahoře vyberte, čí rozvrh chcete vidět:

- **třída**, **učitel**, **místnost**,
- **student** – osobní rozvrh jednoho žáka (včetně jeho volitelných předmětů a seminářů).

Tmavší buňky jsou časy mimo limity dané třídy (rané / odpolední hodiny, viz [[Pravidla rozvrhu]]).

Značky v buňkách:

| Značka | Význam |
|---|---|
| `L·` / `S·` | hodina jen v lichém / sudém týdnu |
| `📌` | připnutá hodina |
| `⚠` | hodina s problémem (kolize, porušené pravidlo) |

## Přesun hodiny

1. **Klikněte na hodinu** – zvýrazní se modrým rámečkem a nad mřížkou se ukáže detail.
2. V cílové buňce klikněte na **➡ sem**. Přesune se celá „jednotka“ – například obě poloviny třídy u dělené hodiny nebo všechny skupiny jazyka, které musí běžet současně.
3. Aplikace hned přepočítá učebny a zkontroluje celý rozvrh. Problémy ukáže červeně nad mřížkou a značkou ⚠.

- `Esc` zruší výběr.
- `Ctrl+Z` nebo **↩ Zpět** vrátí poslední přesun (i několikrát za sebou).

## Připnutí hodiny

**📌 Připnout** u vybrané hodiny zajistí, že při dalším generování zůstane na svém místě. **Odepnout** ji zase uvolní. Připnutí se ukládá a přežije zavření aplikace; ruční přesun připnuté hodiny připnutí aktualizuje.

Typické použití: vygenerujte, připněte hodiny, které jsou dobře, a **↻ Přegenerovat** – zbytek se přeskládá kolem nich.

> Pokud po změně dat (učební plán, volby) připnutou hodinu nejde umístit, [[Report]] to nahlásí.

## Tlačítka

`⬇ Tisk tříd (HTML)`, `⬇ Učitelé (HTML)`, `⬇ Žáci (HTML)`, `⬇ CSV`, `⬇ XML` – viz [[Tisk a exporty]].
`↻ Přegenerovat`, `↩ Zpět`.
