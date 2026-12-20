# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Generátor pôvodnej hudby, vytváranej algoritmicky v prehliadači, s voliteľnými tónovými vrstvami na relaxáciu („Relaxation waves“).

**Naživo:** https://chiuta.github.io/BorderlessMelodies/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Borderless Melodies je jeden súbor HTML, ktorý syntetizuje hudbu v reálnom čase cez Web Audio: žiadne vzorky ani nahrávky, iba procedurálna syntéza. Vyberiete žáner, počiatočnú hodnotu (seed) a dĺžku a aplikácia zloží melódiu, sprievod a basu, ktoré si môžete vypočuť alebo exportovať.

## Funkcie

- Výber žánru zo zoznamu a editor vlastných žánrov („Create custom genre“: stupnica, postupnosť akordov, takt 4/4, 3/4, 5/4, 7/4, tempo, vedúca melódia, pad/akordy, basa, textúra, filter, dozvuk, pokročilé možnosti); žánre sa ukladajú do „My Genres“ a dajú sa exportovať/importovať (JSON).
- Skladba: Seed (s „Randomize“), Tempo, „Variety & arc“, dĺžka (2, 5, 10, 20 min alebo nepretržitá slučka), „Regenerate“.
- „Relaxation waves“: pomocná vrstva v režimoch Pure tone, Binaural alebo Isochronic, s nosnou frekvenciou, frekvenciou rázov a mixom. Aplikácia uvádza, že sa ponúkajú iba na relaxáciu, nie ako lekárske ošetrenie, a obsahuje upozornenia (epilepsia, tehotenstvo, šoférovanie).
- „Human voice“: vokálna vrstva bez slov, syntetizovaná pomocou formantov, s niekoľkými charaktermi (dieťa, tínedžer, dospelý, senior, melodický robotický).
- „Gong & conch“: syntetizovaný gong a lastúra, ktoré sa dajú spustiť ručne alebo automaticky na začiatku/konci.
- **Automatické zastavenie (spánok):** po 15, 30, 45, 60 alebo 90 minútach od Play sa hlasitosť počas 15 sekúnd zníži a prehrávanie sa zastaví (odpočítavanie pokračuje počas pozastavenia; Stop ho zruší); hodnota je súčasťou exportu/importu nastavení JSON (`sleepMin`).
- Prehrávanie s Play/Stop, hlasitosť a celoobrazovkový fraktálny vizualizér (2D/3D).
- Export zvuku WAV alebo FLAC (1 – 20 min), export/import nastavení (JSON), generatívny obal (PNG/WebP/JPEG) viazaný na seed, export videa vizualizéra vo formáte WebM.
- Rozhranie v 8 jazykoch: EN, RO, FR, IT, ES, PT, DE, HU.

## Novinky (v1.1.0)

- **Uložené relácie**: žáner, seed, tempo, dĺžka, časovač a dĺžka vyblednutia sa uchovávajú pod názvom (maximálne 30; rovnaký názov, bez ohľadu na veľkosť písmen, sa prepíše). Načítanie a vymazanie zo zoznamu; ukladajú sa lokálne a sú súčasťou kópie `.fff.json`. Poškodené dáta v `localStorage` dajú prázdny zoznam, bez chýb.
- **QR kód / odkaz**: aktuálna relácia sa zmení na QR kód (a odkaz s `#…`), ktorý môže iná inštancia načítať z obrázka, vloženého textu alebo odkazu. Otvorený odkaz **nespustí zvuk** automaticky. Hodnoty mimo rozsahu sa obmedzia, neznáme žánre sa odmietnu; vlastné žánre sa nezdieľajú.
- **Nastaviteľné vyblednutie pri automatickom zastavení** (predvolene 15 s, 1 min, 5 min, 10 min): hlasitosť sa postupne znižuje v posledných sekundách časovača, čo sa v testoch overuje v reálnom čase.
- **Kit**: transparentnosť a kópia `.fff.json` (`core, label, bundle, qr`).
- **Jazyky a preklady**: nové texty sú v 8 jazykoch aplikácie (RO, EN, FR, IT, ES, PT, DE, HU). Preklady FR/IT/ES/PT/DE/HU sú automatické a **neoverili ich rodení hovoriaci**; dialóg kitu je v 8 jazykoch.

## Používateľská príručka

1. Vyberte jazyk tlačidlami EN / RO / FR / IT / ES / PT / DE / HU.
2. Vyberte žáner (alebo „Create custom genre“, nastavte ho a stlačte „Save“).
3. Nastavte Seed (alebo 🎲 Randomize), Tempo a dĺžku.
4. Voliteľne: zapnite „Relaxation waves“, „Human voice“ alebo gong/lastúru.
5. Stlačte ▶ Play; medzerník spúšťa/zastavuje prehrávanie (keď fokus nie je na poli alebo tlačidle).
6. Vo fraktálnom vizualizéri: `+` / `=` približuje, `-` / `_` oddiaľuje, `0` resetuje, Esc zatvára.
7. V časti „Export“ vyberte dĺžku a formát (WAV alebo FLAC) a stlačte „Export audio“.
8. Na uloženie konfigurácie: „Export settings (JSON)“ a neskôr „Import settings“; rovnako „Export my genres“ / „Import genres“.
9. „Generate cover“ vytvorí obal, potom „Export PNG“ (alebo WebP/JPEG). „Record video“ nahráva v reálnom čase (20-minútový klip trvá 20 minút).

## Súkromie a sieť

- Súprava „borderless“ (`fff-kit`, moduly `core, label, bundle, qr`) je vložená do `index.html`: nevykonáva žiadne sieťové požiadavky. Dialóg „Transparency“ (kliknite na verziu) zobrazuje deklarovanú sieť (0 externých požiadaviek), kľúče `localStorage`, SHA-256 súboru a ponúka záložnú kópiu `.fff.json` (voliteľne zašifrovanú heslom, AES-GCM). QR kódy sa vytvárajú a čítajú lokálne; čítanie prebieha iba z obrázka, ktorý vyberie používateľ, bez kamery.

- Aplikácia nepoužíva `localStorage`, `sessionStorage` ani IndexedDB: medzi reláciami sa nič neuchováva; ukladáte iba prostredníctvom exportovaných súborov.
- Nevykonáva žiadne sieťové požiadavky (nemá `fetch`, CDN ani externé skripty); stránka má reštriktívnu politiku CSP (`default-src 'none'`, skript povolený iba cez hash `sha256`, bez `'unsafe-inline'` pre skripty; vložený štýl, obrázky a zvuk iba `data:`/`blob:`). Obsahuje iba odkazy, otvárané po kliknutí, na trom.tf, Buy Me a Coffee.

## Upozornenie

Informatívny/zážitkový obsah. Vrstva „Relaxation waves“ (čisté, binaurálne, izochronické tóny) sa ponúka iba na relaxáciu, nie je lekárskym ošetrením a nenahrádza lekársku radu; vedecké dôkazy o účinkoch binaurálnych/izochronických rytmov sú obmedzené. Neodporúča sa pri epilepsii, inom neurologickom ochorení alebo tehotenstve bez súhlasu lekára; nepočúvajte pri šoférovaní; ak pocítite nepohodlie, prestaňte; používajte nízku hlasitosť. Upozornenie sa zobrazuje v aplikácii (panel „Relaxation waves“) a v pätičke stránky.

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; funguje úplne bez internetu.

## Licencia

MIT — pozri súbor LICENSE

Exportované skladby (zvuk, MIDI) sú vydané pod CC0 1.0: používajte ich voľne, vrátane komerčného využitia, bez uvedenia autorstva. Licencia MIT sa vzťahuje iba na kód aplikácie.

## Audit

2026-10-10: overilo sa, že kód neobsahuje `fetch`, XHR, WebSocket ani externé zdroje (0 sieťových požiadaviek v prehliadači) a že sa nepoužíva lokálne úložisko. Stránka nemá politiku CSP (meta). Opravené: prístupné názvy prepínačov/výberov, kontrast, upozorňujúca poznámka v pätičke.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Ručne zvolený kľúč a reprodukovateľné zdieľanie (2.1.0)

**Kľúč (tónina):** výber na paneli „Composition“: „Automatic (from the seed)“ (predvolené, ako predtým) alebo jedna z 12 tónin (C … B). Rovnaká skladba (seed, žáner, tempo) sa **transponuje** do zvoleného kľúča; rytmus, melódia a zvyšok skladby ostávajú rovnaké. Ovládací prvok **Style** ostáva výberom/úpravou žánru (stupnica, postupnosť akordov, takt, tempo, textúry). **Reprodukovateľné zdieľanie:** seed a krátky kód `BM1-…` (rovnaká skladba kdekoľvek) už existovali; ručne zvolený kľúč sa dostane do odkazu `#bm1;…;k=…`, QR, uložených relácií a nastavení JSON (`rootPc`), ale **nie** do krátkeho kódu BM1 (ktorý ostáva prázdny, kým kľúč nie je „Automatic“). Export zvuku (WAV/FLAC) a MIDI už existoval a používa zvolený kľúč.

## Pozri tiež: súvisiace aplikácie (nezlúčené)

Tieto aplikácie sa účelom prekrývajú (pokojný zvuk na relaxáciu a spánok), ale fungujú inak a **neboli zlúčené**. **BorderlessMelodies** je skladateľ pôvodnej hudby podľa žánru a seedu (s exportom WAV/FLAC/MIDI a zdieľateľnými kódmi), s voliteľnými relaxačnými vrstvami. Pozri tiež: [ASMR](https://chiuta.github.io/ASMR/) — mixér zvukových scenérií a dotykových spúšťačov (ASMR), s časovanými scénami a časovačom spánku; [CalmWaves](https://chiuta.github.io/CalmWaves/) — generatívna ambientná skladba (zámer, tónová paleta, hustota) s kódom variantu, syntetizovaným hlasom a vizualizáciami; [Aurora](https://chiuta.github.io/Aurora/) — tóny čakier, binaurálne rázy a sprievodca dýchaním na meditáciu. Vyberte podľa potreby: zvukové scenérie a spúšťače = ASMR; vygenerovaná ambientná skladba = CalmWaves; hudba podľa žánru/seedu = BorderlessMelodies; meditácia čakier = Aurora.

## História / Zoznam zmien
- **2.1.0 — 2026-10-27:** výber ručného kľúča (tóniny), prenášaný v odkaze/QR/reláciách/nastaveniach JSON; poznámka „pozri tiež“ (ASMR, CalmWaves, Aurora), bez zlúčenia; riadky Stav/Offline; CHANGELOG.md (predchádzajúca: v2.0.0).

- 1.2.8 — 2026-10-23: kľúče úložiska teraz nesú predponu aplikácie (`borderlessmelodies.sessions`); existujúce dáta (uložené relácie) sa pri spustení automaticky migrujú a staré kópie `.fff.json` sa stále dajú importovať. fff-kit 1.2.0: opravené úložisko bez predpony
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu
- 1.2.4 — 2026-10-22: blokujúce dialógy `alert()`/`confirm()` (vymazanie žánru, chyby importu nastavení a balíkov žánrov, upozornenie na prebiehajúce video) sú nahradené preloženými vloženými oznámeniami a vloženým potvrdením; minimálna veľkosť textu 12 px a dotykové plochy ≥ 24 px na mobile.
- 1.2.3 — 2026-10-22: Popisy možností v editore žánrov a exporte (priebehy vĺn, vzory basy a arpeggia, textúry, stupnice, postupnosti akordov, zvukový formát) sú teraz preložené do všetkých 8 jazykov a aktualizujú sa pri zmene jazyka.
- 1.2.2 — 2026-10-22: Popisy pre čítače obrazovky (zavrieť, ukončiť, prehrať/pozastaviť, miniprehrávač, priblíženie, uložené relácie, formát obalu a videa, stop, podpora, 2D/3D) sú teraz preložené a aktualizujú sa pri zmene jazyka.
- 1.2.1 — 2026-10-22: **oprava**: lekárske upozornenie, popis celoobrazovkového vizualizéra a ARIA popis hornej lišty sú teraz preložené do všetkých ôsmich jazykov.
- 1.1.0 — 2026-10-14: uložené relácie, QR/odkaz pre reláciu, nastaviteľné vyblednutie, súprava „borderless“. Testy: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii
- **1.0.3 — 11. októbra 2026:** automatická svetlá téma (`prefers-color-scheme: light`; tmavá téma ostáva predvolená) a štýl pre tlač; overené v Chromiume so svetlou aj tmavou schémou (axe 0 porušení pri 1280×800 a 360×740) a so skutočným prehrávaním (po Play sa stav zmení na „Playing“, zvukový kontext sa spustí na gesto používateľa).
- **1.0.2 — 11. októbra 2026:** automatické zastavenie (spánok) s vyblednutím 15 s, zahrnuté v exportovaných/importovaných nastaveniach (neznáme hodnoty sa pri importe ignorujú); popisy frekvencií Solfeggio sa teraz zobrazujú v jazyku rozhrania (predtým sa vo FR/IT/ES/PT/DE zobrazovali po anglicky); CSP s hashom `sha256` pre skript (bez `'unsafe-inline'` v `script-src`); nové texty v 7 jazykoch; otestované s aktívnym CSP (0 chýb) a axe-core 0 porušení pri 1280×800 a 360×740.

- **1.0.1 — 11. októbra 2026:** export zvuku je lepšie reprodukovateľný: šum, dozvuk, gong a lastúra pri exporte používajú pseudonáhodný generátor odvodený zo seedu (predtým používali `Math.random`). Zostávajúce obmedzenie: dva exporty s rovnakými nastaveniami sa stále líšia o ±1 LSB pri ~0,05 % vzoriek (meraná na 1 min zvuku), takže nie sú identické bit po bite, kvôli aritmetike s pohyblivou rádovou čiarkou zvukového jadra prehliadača.
- Pod frekvenciami „Solfeggio“ sa objavila poznámka v 7 jazykoch: popisy (uvoľnenie, regenerácia, harmónia…) sú tradičné/ezoterické pripisovania bez vedeckých dôkazov; rovnako aj názvy mozgových vĺn sú orientačné.
- Bezpečnosť/prístupnosť: pridaný CSP meta (`default-src 'none'`), orientačné body `region` pre hornú lištu a miniprehrávač; axe-core 0 porušení pri 1280×800 a 360×740. Formát súboru nastavení (JSON) ostáva `version: 1.0` kvôli kompatibilite importu.
