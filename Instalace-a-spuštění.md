# Instalace a spuštění

Aplikace je napsaná v jazyce Rust. Zatím se nedistribuuje jako hotový instalační soubor – spouští se ze zdrojového kódu.

## 1. Instalace nástrojů (jednou)

1. Nainstalujte **Rust** podle návodu na <https://rustup.rs> (Windows, macOS i Linux).
2. Stáhněte si repozitář – tlačítkem **Code → Download ZIP** na GitHubu, nebo příkazem
   ```bash
   git clone https://github.com/VeVit-software-studio/rozvrhovnik-gfp.git
   ```

**Linux** navíc potřebuje běžné grafické knihovny (`libxkbcommon-x11-0`, OpenGL / Mesa) – na desktopových distribucích bývají nainstalované.

## 2. Spuštění

V terminálu ve složce `rozvrhovnik-gfp`:

```bash
cargo run --release
```

První spuštění trvá asi 2 minuty (překládá se program), další jsou rychlá.

Aplikace otevře okno 1500 × 950 bodů (nejméně 900 × 600).

## Kde jsou data

Všechno – škola, žáci, volby, nastavení, připnuté hodiny i poslední vygenerovaný rozvrh – je v jednom souboru **`skola_data.json`** ve složce aplikace.

- Ukládá se **automaticky při zavření okna** a kdykoli tlačítkem **💾 Uložit**.
- Když soubor neexistuje, aplikace načte **výchozí data** se zástupnými žáky („Žákyně 01“, „Žák 02“…), takže jde rozvrh hned vyzkoušet.
- Jiný soubor otevřete tlačítkem **📁 Otevřít**, nebo při spuštění: `cargo run --release -- muj_soubor.json`.

> 💡 **Zálohujte** `skola_data.json` – stačí ho zkopírovat. Je to jediný soubor, který obsahuje vaši práci.

> ⚠ Pokud aplikaci ukončíte násilně (Ctrl+C v terminálu, pád, vypnutí počítače), neuložené změny se ztratí. Před koncem práce klikněte na 💾 Uložit.

## Rozdíly mezi systémy

| | Windows / macOS | Linux |
|---|---|---|
| Otevření / uložení souboru | běžné systémové okno | zadání cesty textem |
| Kam se ukládají exporty | vyberete v okně | složka `export` ve složce aplikace |

## Generování bez okna (pro pokročilé)

```bash
cargo run --release -- --generuj --cas 60 --export export
```

Vygeneruje rozvrh, vypíše report a uloží všechny exporty do složky `export`. Další volby: `--data <soubor.json>`, `--seed <číslo>`, `--uloz`. Nápověda: `cargo run --release -- --help`.
