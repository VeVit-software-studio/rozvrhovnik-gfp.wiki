# Časté otázky

### Kde jsou moje data a jak je zálohovat?
V souboru `skola_data.json` ve složce aplikace. Zálohujete ho prostým zkopírováním. Viz [[Instalace a spuštění]].

### Zavřel/a jsem aplikaci a změny zmizely.
Aplikace ukládá při běžném zavření okna. Pokud byla ukončena násilně (Ctrl+C v terminálu, pád, vypnutí počítače), neuložené změny se ztratí. Průběžně ukládejte tlačítkem **💾 Uložit**.

### Proč Report hlásí „AUTO-UVOLNĚNO“ u primy až tercie?
Jejich hodiny se nevejdou do povoleného času 8:10–12:45. Generátor proto minimálně povolí odpolední hodinu. Vysvětlení v [[Pravidla rozvrhu]].

### Report hlásí „Kapacita: … (30 žáků) v … (kapacita 28)“.
Skupina je větší než učebna. Buď skupinu rozdělte (**✂ Rozdělit** ve [[Volitelných|Volitelné předměty]]), nebo upravte kapacitu místnosti v [[Číselnících|Číselníky]], pokud je zadaná špatně.

### Rozvrh se mi nelíbí. Jak dostanu jiný?
V [[Nastavení]] klikněte na **🎲** (jiná varianta) a vygenerujte znovu. Hodiny, které chcete zachovat, předtím **📌 připněte**.

### Můžu rozvrh upravit ručně?
Ano – klikněte na hodinu a pak na **➡ sem** v cílovém místě. Aplikace hned zkontroluje, jestli úprava nezpůsobila kolizi. Viz [[Rozvrh]].

### Nevidím změny, které jsem udělal/a v učebním plánu nebo volbách.
Rozvrh se nepřepočítává sám – klikněte na **▶ Generovat** (nebo **↻ Přegenerovat**).

### Jsou výchozí data skutečná?
Ne úplně. Třídy, učebny a zkratky učitelů jsou z předběžného rozvrhu 2026/27, ale **hodinové dotace, přiřazení učitelů k hodinám, velikosti tříd a volby žáků jsou odhad**. Před ostrým použitím je ověřte v [[Učebním plánu|Učební plán]], [[Číselnících|Číselníky]] a [[Studentech|Studenti]].

### Kvarta B nemá předchozí třídu – je to chyba?
Aplikace ji bere jako **dobíhající** třídu: v dalším roce do ní nikdo nepostoupí a prázdná třída se z rozvrhu vynechá.
