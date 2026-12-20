# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Poslední aktualizace:** 2026-11-22

**Stav:** stabilní · **Offline:** úplný

Jazyky rozhraní: **rumunština, angličtina, francouzština, italština, španělština, portugalština (PT), němčina, maďarština**

Generátor původní hudby, vytvářené algoritmicky v prohlížeči, s volitelnými tónovými vrstvami pro relaxaci („Relaxační vlny“).

**Živě:** https://chiuta.github.io/BorderlessMelodies/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Borderless Melodies je jediný soubor HTML, který v reálném čase syntetizuje hudbu pomocí Web Audio: žádné vzorky ani nahrávky, pouze procedurální syntéza. Zvolíte žánr, seed (výchozí hodnotu) a délku a aplikace složí melodii, doprovod a basu, které si můžete poslechnout nebo exportovat.

## Funkce

- Výběr žánru ze seznamu a editor pro vlastní žánry („Vytvořit vlastní žánr“: stupnice, progrese, takt 4/4, 3/4, 5/4, 7/4, tempo, hlavní melodie, pad/akordy, basa, textura, filtr, dozvuk, pokročilé možnosti); žánry se ukládají do „Moje žánry“ a lze je exportovat/importovat (JSON).
- Skladba: Seed (s „Náhodně“), Tempo, „Rozmanitost a oblouk“, Délka (2, 5, 10, 20 min nebo nepřetržitá smyčka), „Vygenerovat znovu“.
- „Relaxační vlny“: pomocná vrstva v režimech Čistý tón, Binaurální nebo Izochronní, s nosnou frekvencí, frekvencí rázů a mixem. Aplikace uvádí, že jsou nabízeny pouze pro relaxaci, nikoli jako lékařské ošetření, a obsahuje varování (epilepsie, těhotenství, řízení).
- „Lidský hlas“: vokální vrstva bez slov, syntetizovaná pomocí formantů, s několika charaktery (dítě, teenager, dospělý, senior, melodický robotický).
- „Gong a lastura“: syntetizovaný gong a lastura, které lze spustit ručně nebo automaticky na začátku/na konci.
- **Automatické zastavení (spánek):** po 15, 30, 45, 60 nebo 90 minutách od stisknutí Play se hlasitost během 15 sekund sníží a přehrávání se zastaví (odpočet pokračuje i při pozastavení; Stop jej zruší); hodnota je součástí exportu/importu nastavení v JSON (`sleepMin`).
- Přehrávání s Play/Stop, hlasitostí a fraktálním vizualizérem na celou obrazovku (2D/3D).
- Export zvuku do WAV nebo FLAC (1-20 min), export/import nastavení (JSON), generativní obal (PNG/WebP/JPEG) vázaný na seed, export videa vizualizéru do WebM.
- Rozhraní v 8 jazycích: EN, RO, FR, IT, ES, PT, DE, HU.

## Nové funkce (v1.1.0)

- **Uložené relace**: žánr, seed, tempo, délka, časovač a délka zeslabení se uchovávají pod názvem (maximálně 30; stejný název, bez ohledu na velikost písmen, přepíše). Načtení a smazání ze seznamu; uloženo lokálně a zahrnuto do kopie `.fff.json`. Poškozená data v `localStorage` dají prázdný seznam, bez chyb.
- **QR kód / odkaz**: aktuální relace se změní na QR kód (a odkaz s `#…`), který může jiná instance přečíst z obrázku, vloženého textu nebo odkazu. Otevřený odkaz **zvuk automaticky nespustí**. Hodnoty mimo rozsah se omezí, neznámé žánry se odmítnou; vlastní žánry se nesdílejí.
- **Nastavitelné zeslabení při automatickém zastavení** (výchozí 15 s, 1 min, 5 min, 10 min): hlasitost se postupně snižuje v posledních sekundách časovače, ověřeno v reálném čase v testech.
- **Kit**: Transparentnost a kopie `.fff.json` (`core, label, bundle, qr`).
- **Jazyky a překlady**: Nové texty jsou v 8 jazycích aplikace (RO, EN, FR, IT, ES, PT, DE, HU). Překlady FR/IT/ES/PT/DE/HU jsou automatické a **nebyly ověřeny rodilými mluvčími**; dialog kitu má 8 jazyků.

## Uživatelská příručka

1. Vyberte jazyk tlačítky EN / RO / FR / IT / ES / PT / DE / HU.
2. Vyberte žánr (nebo „Vytvořit vlastní žánr“, nastavte jej a stiskněte „Uložit“).
3. Nastavte Seed (nebo 🎲 Náhodně), Tempo a Délku.
4. Volitelně: zapněte „Relaxační vlny“, „Lidský hlas“ nebo gong/lasturu.
5. Stiskněte ▶ Play; mezerník spouští/zastavuje přehrávání (když fokus není na poli nebo tlačítku).
6. Ve fraktálním vizualizéru: `+` / `=` přibližuje, `-` / `_` oddaluje, `0` obnoví, Esc zavře.
7. V části „Export“ vyberte délku a formát (WAV nebo FLAC) a stiskněte „Exportovat zvuk“.
8. Pro zachování konfigurace: „Exportovat nastavení (JSON)“ a později „Importovat nastavení“; stejně tak „Exportovat moje žánry“ / „Importovat žánry“.
9. „Vygenerovat obal“ vytvoří obal, poté „Exportovat PNG“ (nebo WebP/JPEG). „Nahrát video“ nahrává v reálném čase (20minutový klip trvá 20 minut).

## Soukromí a síť

- Kit „bez hranic“ (borderless) (`fff-kit`, moduly `core, label, bundle, qr`) je vložen do `index.html`: neprovádí žádné síťové požadavky. Dialog „Transparentnost“ (kliknutí na verzi) zobrazuje deklarovanou síť (0 externích požadavků), klíče `localStorage`, SHA-256 souboru a nabízí záložní kopii `.fff.json` (volitelně šifrovanou heslem, AES-GCM). QR kódy se generují a čtou lokálně; čtení probíhá pouze z obrázku zvoleného uživatelem, bez kamery.

- Aplikace nepoužívá `localStorage`, `sessionStorage` ani IndexedDB: mezi relacemi se nic neuchovává; ukládáte pouze prostřednictvím exportovaných souborů.
- Neprovádí žádné síťové požadavky (nemá `fetch`, CDN ani externí skripty); stránka má restriktivní politiku CSP (`default-src 'none'`, skript povolený pouze pomocí hashe `sha256`, bez `'unsafe-inline'` pro skripty; vložený styl, obrázky a zvuk pouze `data:`/`blob:`). Obsahuje pouze odkazy, otevírané kliknutím, na trom.tf, Buy Me a Coffee.

## Upozornění

Informativní/zážitkový obsah. Vrstva „Relaxační vlny“ (čisté, binaurální, izochronní tóny) je nabízena pouze pro relaxaci, není lékařským ošetřením a nenahrazuje lékařskou radu; vědecké důkazy o účincích binaurálních/izochronních rytmů jsou omezené. Nedoporučuje se při epilepsii, jiném neurologickém onemocnění nebo těhotenství bez souhlasu lékaře; neposlouchejte při řízení; přestaňte, pokud pocítíte nepohodlí; používejte nízkou hlasitost. Upozornění se zobrazuje v aplikaci (panel „Relaxační vlny“) a v patičce stránky.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; funguje zcela bez internetu.

## Licence

MIT — viz soubor LICENSE

Exportované skladby (zvuk, MIDI) jsou uvolněny pod CC0 1.0: používejte je volně, včetně komerčního využití, bez uvedení autora. Licence MIT se vztahuje pouze na kód aplikace.

## Audit

2026-10-10: ověřeno, že kód neobsahuje `fetch`, XHR, WebSocket ani externí zdroje (0 síťových požadavků v prohlížeči) a že se nepoužívá lokální úložiště. Stránka nemá politiku CSP (meta). Opraveno: přístupné názvy pro přepínače/výběry, kontrast, upozornění v patičce.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Ručně zvolená tónina a reprodukovatelné sdílení (2.1.0)

**Tónina (tónika):** výběr v panelu „Skladba“: „Automaticky (ze seedu)“ (výchozí, jako dříve) nebo jedna z 12 tonik (C … B). Stejná skladba (seed, žánr, tempo) se **transponuje** do zvolené tóniny; rytmus, melodie a zbytek skladby zůstávají totožné. Ovládací prvek **Styl** zůstává výběrem/úpravou žánru (stupnice, progrese, takt, tempo, textury). **Reprodukovatelné sdílení:** seed a krátký kód `BM1-…` (stejná skladba kdekoli) již existovaly; ručně zvolená tónina se promítá do odkazu `#bm1;…;k=…`, QR, uložených relací a nastavení JSON (`rootPc`), ale **ne** do krátkého kódu BM1 (který zůstává prázdný, dokud tónina není „Automaticky“). Export zvuku (WAV/FLAC) a MIDI již existoval a používá zvolenou tóninu.

## Viz také: související aplikace (nesloučené)

Tyto aplikace se překrývají účelem (klidný zvuk pro relaxaci a spánek), ale fungují odlišně a **nebyly sloučeny**. **BorderlessMelodies** je skladatel původní hudby podle žánru a seedu (s exportem WAV/FLAC/MIDI a sdílitelnými kódy), s volitelnými relaxačními vrstvami. Viz také: [ASMR](https://chiuta.github.io/ASMR/) — mixér zvukových kulis a hmatových spouštěčů (ASMR), s časovanými scénami a časovačem spánku; [CalmWaves](https://chiuta.github.io/CalmWaves/) — generativní ambientní skladba (záměr, tónová paleta, hustota) s kódem varianty, syntetizovaným hlasem a vizualizacemi; [Aurora](https://chiuta.github.io/Aurora/) — tóny čaker, binaurální rytmy a dechový průvodce pro meditaci. Vybírejte podle potřeby: zvukové kulisy a spouštěče = ASMR; generovaná ambientní skladba = CalmWaves; hudba podle žánru/seedu = BorderlessMelodies; meditace čaker = Aurora.

## Historie / Seznam změn
- **2.1.0 — 2026-10-27:** výběr ručně zvolené tóniny (tóniky), přenášené v odkazu/QR/relacích/nastavení JSON; poznámka „viz také“ (ASMR, CalmWaves, Aurora), bez sloučení; řádky Stav/Offline; CHANGELOG.md (předchozí: v2.0.0).

- 1.2.8 — 2026-10-23: Klíče úložiště nyní nesou předponu aplikace (`borderlessmelodies.sessions`); stávající data (uložené relace) se při spuštění automaticky migrují a staré kopie `.fff.json` lze stále importovat. fff-kit 1.2.0: opraveno úložiště bez předpony
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dotykové cíle a minimální velikost textu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu
- 1.2.4 — 2026-10-22: blokující dialogy `alert()`/`confirm()` (smazání žánru, chyby importu nastavení a balíčků žánrů, upozornění na probíhající video) jsou nahrazeny přeloženými vloženými oznámeními a vloženým potvrzením; minimální velikost textu 12 px a dotykové cíle ≥ 24 px na mobilu.
- 1.2.3 — 2026-10-22: Popisky možností v editoru žánrů a v exportu (průběhy vln, vzory basy a arpeggia, textury, stupnice, progrese, formát zvuku) jsou nyní přeloženy do všech 8 jazyků a při změně jazyka se aktualizují.
- 1.2.2 — 2026-10-22: Popisky pro čtečky obrazovky (zavřít, ukončit, přehrát/pozastavit, mini přehrávač, přiblížení, uložené relace, formát obalu a videa, stop, podpora, 2D/3D) jsou nyní přeloženy a při změně jazyka se aktualizují.
- 1.2.1 — 2026-10-22: **oprava**: lékařské upozornění, nápověda vizualizéru na celou obrazovku a popisek ARIA horní lišty jsou nyní přeloženy do všech osmi jazyků.
- 1.1.0 — 2026-10-14: uložené relace, QR/odkaz pro relaci, nastavitelné zeslabení, kit „bez hranic“ (borderless). Testy: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** verze a datum poslední aktualizace se zobrazují v aplikaci
- **1.0.3 — 11. října 2026:** automatický světlý motiv (`prefers-color-scheme: light`; tmavý motiv zůstává výchozí) a tisková šablona stylů; ověřeno v Chromiu se světlým i tmavým schématem (axe 0 porušení při 1280×800 a 360×740) a se skutečným přehráváním (po Play se stav změní na „Playing“, audio kontext se spustí na gesto uživatele).
- **1.0.2 — 11. října 2026:** automatické zastavení (spánek) se zeslabením 15 s, zahrnuté v exportovaných/importovaných nastaveních (neznámé hodnoty se při importu ignorují); popisky frekvencí Solfeggio se nyní zobrazují v jazyce rozhraní (dříve se ve FR/IT/ES/PT/DE objevovaly anglicky); CSP s hashem `sha256` pro skript (bez `'unsafe-inline'` v `script-src`); nové texty jsou v 7 jazycích; testováno s aktivní CSP (0 chyb) a axe-core 0 porušení při 1280×800 a 360×740.

- **1.0.1 — 11. října 2026:** export zvuku je lépe reprodukovatelný: šum, dozvuk, gong a lastura při exportu používají pseudonáhodný generátor odvozený ze seedu (dříve používaly `Math.random`). Zbývající omezení: dva exporty se stejným nastavením se stále liší o ±1 LSB u ~0,05 % vzorků (změřeno na 1 min zvuku), takže nejsou bit po bitu totožné, kvůli aritmetice s plovoucí desetinnou čárkou zvukového jádra prohlížeče.
- Pod frekvencemi „Solfeggio“ se objevila poznámka v 7 jazycích: popisky (uvolnění, regenerace, harmonie…) jsou tradiční/esoterická připsání, bez vědeckých důkazů; stejně tak názvy mozkových vln jsou orientační.
- Bezpečnost/přístupnost: byl přidán CSP meta (`default-src 'none'`), orientační body `region` pro horní lištu a mini přehrávač; axe-core 0 porušení při 1280×800 a 360×740. Formát souboru nastavení (JSON) zůstává `version: 1.0` kvůli kompatibilitě importu.
