# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt

„Kartičky“: česká jednostránková PWA pro učení ve stylu Anki. Vestavěný balíček obsahuje otázky k zápočtu z předmětu BMS (senzory). Komunikace s uživatelem i texty v aplikaci jsou česky.

Technologie: čisté HTML, CSS a JS bez buildu a bez závislostí v repozitáři; KaTeX 0.16.11 z CDN jsDelivr; `localStorage`; service worker a web manifest. Web běží na Netlify, zdrojový repozitář je `koulekole7-pixel/k-WORLD` na GitHubu.

## Struktura

- `index.html`: celá aplikace (styly, značky, data balíčku, logika)
- `sw.js`, `manifest.webmanifest`, `eso-*.png`: instalace a offline provoz
- `img/`: grafy a charakteristiky k odpovědím
- `bms_karticky.json`: kopie vestavěného balíčku pro nahrání jako soubor
- `ZDROJE.txt`: autoři spekter z Wikimedia Commons

Podklady leží mimo repozitář: `../protokoly/` (protokoly úloh, `Otazky_k_Zapoctu2.pdf`, `cv07_datasheets/`) a `../Prezentace/` (přednášky).

## Příkazy

Build, lint ani testy v repozitáři nejsou.

```sh
python3 -m http.server 8000     # http://localhost:8000 (service worker nefunguje z file://)
node --check sw.js              # syntaxe service workeru
```

## Architektura

**Data.** Vestavěný balíček je JSON v `<script id="builtin">` v `index.html`. Stejný obsah je v `bms_karticky.json`, takže se **změny kartiček dělají na obou místech**. Pole karty: `otazka`, `odpoved`, `okruh`, volitelně `mimo` (doplnění mimo protokoly, zobrazuje se zvlášť s upozorněním) a `obrazek` (pole cest). V textu odpovědi `**…**` znamená tučně a `==…==` decentní zvýraznění (skládá je `math()`); potřebný vztah se rámuje přes `\boxed{}` v KaTeXu. `normalize()` přijímá i anglické názvy polí a sjednocuje vestavěná i nahraná (JSON/CSV) data.

**Pokrok.** `localStorage` s prefixem `flash:`, pro každý balíček zvlášť. ID karty je hash z `okruh|otázka`, takže **přeformulování otázky nebo přejmenování okruhu zahodí uložený pokrok** té karty.

**Studium.** `start()` sestaví frontu (splatné karty, nebo všechny při „Projít všechny znovu“ a zamíchání), `rate()` a `skip()` ji mění a ukládají stav do `history`, ze které čte `back()`. `render()` vykresluje aktuální kartu a `flip()` jen animuje přechod kolem něj.

**UI.** Nativní `<select>` jsou skryté a dál drží hodnotu; viditelné rozbalovací nabídky nad nimi staví kód `dropdowns` a po změně možností je potřeba `sync()`. Text z karet se vkládá jen přes textové uzly (`math()`), nikdy přes `innerHTML`, protože nahrané soubory jsou cizí vstup.

**Offline a aktualizace.** `sw.js` bere vlastní soubory nejdřív ze sítě a KaTeX z mezipaměti. Po přidání, přejmenování nebo smazání souboru **uprav seznam `FILES` a zvyš `CACHE`**; chybějící soubor v seznamu shodí celou instalaci workeru. Otevřená aplikace se sama znovu načte jen tehdy, když se změní `index.html`.

## Pravidla pro obsah kartiček

- Primárním zdrojem jsou protokoly (a jejich datasheety). Co v nich není, patří do pole `mimo`.
- Ke každé otázce jedna stručná, ale dostatečně vysvětlující odpověď.
- Obrázky: grafy, charakteristiky a průběhy. Schémata tam patří, když si je uživatel vyžádá nebo je chce otázka (např. „nakreslete“). Žádné fotky měřicích sestav ani nevyplněné šablony z protokolů.
- Zkouškový balíček (`bms_zkouska.json`, v `index.html` blok `builtin-zk`) má v `img/zk/` výřezy slajdů z `../Prezentace/`, včetně schémat. Vzorce a odvození v odpovědích vycházejí z týchž slajdů; kde je na slajdu chyba, odpověď uvádí správný tvar.
- Obrázky z internetu (spektra) nesmí odporovat protokolům. Na stránce se zdroje neuvádějí; autory zapisuj do `ZDROJE.txt`, licence CC BY-SA to vyžaduje.
- Popisky nad spektry (název světelného zdroje) jsou v mapě `NAMES` v `index.html`, klíčované cestou k obrázku.

## Design a UI pravidla

- Neupravuj současný design, barvy, typografii, rozložení (layout) ani CSS styly.
- Při přidávání nových funkcí nebo opravách chyb přesně zachovej stávající vzhled projektu.
- Pokud by nějaká úprava vyžadovala změnu vzhledu, nejdříve se mě zeptej a počkej na potvrzení.
