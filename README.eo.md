# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plena

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Generilo de originala muziko, kreata algoritme en la retumilo, kun laŭvolaj tonaj tavoloj por malstreĉiĝo ("Malstreĉaj ondoj").

**Viva:** https://chiuta.github.io/BorderlessMelodies/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Borderless Melodies estas unu sola HTML-dosiero, kiu sintezas muzikon en reala tempo per Web Audio: neniuj specimenoj aŭ registraĵoj, nur proceda sintezo. Vi elektas ĝenron, semon (seed) kaj daŭron, kaj la aplikaĵo komponas la melodion, la akompanon kaj la bason, kiujn vi povas aŭskulti aŭ eksporti.

## Funkcioj

- Elekto de ĝenro el listo kaj redaktilo por viaj propraj ĝenroj ("Krei propran ĝenron": gamo, progresio, metro 4/4, 3/4, 5/4, 7/4, tempo, gvida melodio, pad/akordoj, baso, teksturo, filtrilo, resono, altnivelaj opcioj); la ĝenroj estas konservataj en "Miaj ĝenroj" kaj povas esti eksportataj/importataj (JSON).
- Komponado: Semo (seed) (kun "Hazarde"), Tempo, "Varieco kaj arko", Daŭro (2, 5, 10, 20 min aŭ daŭra ciklo), "Regeneri".
- "Malstreĉaj ondoj": helpa tavolo en la reĝimoj Pura tono, Binaŭra aŭ Izokrona, kun portanta frekvenco, frekvenco de batoj kaj miksaĵo. La aplikaĵo deklaras, ke ili estas proponataj nur por malstreĉiĝo, ne kiel kuracado, kaj enhavas avertojn (epilepsio, gravedeco, stirado).
- "Homa voĉo": senvorta voĉa tavolo, sintezita per formantoj, kun pluraj karakteroj (infano, adoleskanto, plenkreskulo, maljunulo, melodia robota).
- "Gongo kaj konkilo": sintezita gongo kaj konkilo, kiuj povas esti ekigitaj permane aŭ aŭtomate je la komenco/fino.
- **Aŭtomata halto (dormo):** post 15, 30, 45, 60 aŭ 90 minutoj de Play, la laŭteco malleviĝas dum 15 sekundoj kaj la ludado haltas (la kontraŭnombrado daŭras dum paŭzo; Stop ĝin nuligas); la valoro estas inkluzivita en la JSON-eksporto/importo de agordoj (`sleepMin`).
- Ludado per Play/Stop, laŭteco kaj tutekrana fraktala vidigilo (2D/3D).
- Eksporto de aŭdio WAV aŭ FLAC (1-20 min), eksporto/importo de agordoj (JSON), generativa kovrilo (PNG/WebP/JPEG) ligita al la semo, WebM-videoeksporto de la vidigilo.
- Interfaco en 8 lingvoj: EN, RO, FR, IT, ES, PT, DE, HU.

## Novaj funkcioj (v1.1.0)

- **Konservitaj seancoj**: la ĝenro, semo, tempo, daŭro, tempigilo kaj daŭro de la malintensiĝo estas konservataj sub nomo (maksimume 30; la sama nomo, sen distingo de majuskloj kaj minuskloj, anstataŭas). Ŝargo kaj forigo el la listo; konservitaj loke kaj inkluzivitaj en la kopio `.fff.json`. Difektitaj datumoj en `localStorage` donas malplenan liston, sen eraroj.
- **QR-kodo / ligilo**: la nuna seanco fariĝas QR-kodo (kaj ligilo kun `#…`), kiun alia instanco povas legi el bildo, algluita teksto aŭ ligilo. Malfermita ligilo **ne ekigas la sonon** aŭtomate. Valoroj ekster la intervalo estas limigataj, nekonataj ĝenroj estas rifuzataj; proprajn ĝenrojn oni ne kunhavigas.
- **Agordebla malintensiĝo ĉe aŭtomata halto** (15 s implicite, 1 min, 5 min, 10 min): la laŭteco malpliiĝas laŭgrade en la lastaj sekundoj de la tempigilo, kontrolite en reala tempo en la testoj.
- **Kit**: Travidebleco kaj kopio `.fff.json` (`core, label, bundle, qr`).
- **Lingvoj kaj tradukoj**: La novaj tekstoj estas en la 8 lingvoj de la aplikaĵo (RO, EN, FR, IT, ES, PT, DE, HU). La tradukoj FR/IT/ES/PT/DE/HU estas aŭtomataj kaj **ne kontrolitaj de denaskaj parolantoj**; la dialogo de la kit estas en 8 lingvoj.

## Uzogvidilo

1. Elektu la lingvon per la butonoj EN / RO / FR / IT / ES / PT / DE / HU.
2. Elektu ĝenron (aŭ "Krei propran ĝenron", agordu ĝin kaj premu "Konservi").
3. Starigu Semon (seed) (aŭ 🎲 Hazarde), Tempon kaj Daŭron.
4. Laŭvole: aktivigu "Malstreĉajn ondojn", "Homan voĉon" aŭ la gongon/konkilon.
5. Premu ▶ Play; Spacoklavo startigas/haltigas la ludadon (kiam la fokuso ne estas sur kampo aŭ butono).
6. En la fraktala vidigilo: `+` / `=` zomas pli proksimen, `-` / `_` zomas pli foren, `0` restarigas, Esc fermas.
7. Sub "Eksporto" elektu la daŭron kaj la formaton (WAV aŭ FLAC) kaj premu "Eksporti aŭdion".
8. Por konservi la agordaron: "Eksporti agordojn (JSON)" kaj, poste, "Importi agordojn"; same "Eksporti miajn ĝenrojn" / "Importi ĝenrojn".
9. "Generi kovrilon" kreas la kovrilon, poste "Eksporti PNG" (aŭ WebP/JPEG). "Registri videon" registras en reala tempo (20-minuta klipo daŭras 20 minutojn).

## Privateco kaj reto

- La "senlima" kit (`fff-kit`, moduloj `core, label, bundle, qr`) estas algluita en `index.html`: ĝi faras neniujn retajn petojn. La dialogo "Travidebleco" (klako sur la versio) montras la deklaritan reton (0 eksteraj petoj), la ŝlosilojn de `localStorage`, la SHA-256 de la dosiero kaj proponas rezervan kopion `.fff.json` (laŭvole ĉifritan per pasvorto, AES-GCM). QR-kodoj estas generataj kaj legataj loke; la legado okazas nur el bildo elektita de la uzanto, sen fotilo.

- La aplikaĵo ne uzas `localStorage`, `sessionStorage` aŭ IndexedDB: nenio restas inter seancoj; vi konservas nur per la eksportitaj dosieroj.
- Ĝi faras neniujn retajn petojn (ĝi ne havas `fetch`, CDN-ojn aŭ eksterajn skriptojn); la paĝo havas striktan CSP-politikon (`default-src 'none'`, skripto permesita nur per `sha256`-haketo, sen `'unsafe-inline'` por skriptoj; inline stilo, bildoj kaj aŭdio nur `data:`/`blob:`). Ĝi enhavas nur ligilojn, malfermatajn per klako, al trom.tf, Buy Me a Coffee.

## Averto

Informa/spertoriĉa enhavo. La tavolo "Malstreĉaj ondoj" (puraj, binaŭraj, izokronaj tonoj) estas proponata nur por malstreĉiĝo, ne estas kuracado kaj ne anstataŭas medicinan konsilon; la sciencaj pruvoj pri la efikoj de binaŭraj/izokronaj ritmoj estas limigitaj. Ne rekomendinda en kazo de epilepsio, alia neŭrologia stato aŭ gravedeco sen aprobo de kuracisto; ne aŭskultu dum stirado; haltu, se vi sentas malkomforton; uzu malaltan laŭtecon. La averto aperas en la aplikaĵo (panelo "Malstreĉaj ondoj") kaj en la piedo de la paĝo.

## Loka ruligo / senrete

Elŝutu `index.html` kaj malfermu ĝin en la retumilo; ĝi funkcias tute sen interreto.

## Licenco

MIT — vidu la dosieron LICENSE

Eksportitaj pecoj (aŭdio, MIDI) estas publikigitaj laŭ CC0 1.0: uzu ilin libere, ankaŭ komerce, sen atribuo. La licenco MIT kovras nur la kodon de la aplikaĵo.

## Revizio

2026-10-10: kontrolite, ke la kodo enhavas neniun `fetch`, XHR, WebSocket aŭ eksteran rimedon (0 retaj petoj en la retumilo) kaj ke neniu loka konservejo estas uzata. La paĝo ne havas CSP-politikon (meta). Korektite: alireblaj nomoj por ŝaltiloj/elektiloj, kontrasto, averta noto en la piedo.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Permane elektita ŝlosilo kaj reprodukteblo de kunhavigo (2.1.0)

**Ŝlosilo (toniko):** elektilo en la panelo "Komponado": "Aŭtomata (el la semo)" (implicite, kiel antaŭe) aŭ unu el la 12 tonikoj (C … B). La sama peco (semo, ĝenro, tempo) estas **transponita** al la elektita ŝlosilo; ritmo, melodio kaj la cetero de la komponaĵo restas identaj. La kontrolilo **Stilo** restas la elekto/redakto de la ĝenro (gamo, progresio, metro, tempo, teksturoj). **Reprodukta kunhavigo:** la semo kaj la mallonga kodo `BM1-…` (la sama peco ĉie) jam ekzistis; permana ŝlosilo iras en la ligilon `#bm1;…;k=…`, QR-kodon, konservitajn seancojn kaj JSON-agordojn (`rootPc`), sed **ne** en la mallongan kodon BM1 (kiu restas malplena dum la ŝlosilo ne estas "Aŭtomata"). La eksporto de aŭdio (WAV/FLAC) kaj MIDI jam ekzistis kaj uzas la elektitan ŝlosilon.

## Vidu ankaŭ: rilataj aplikaĵoj (ne kunfanditaj)

Tiuj aplikaĵoj interkovras laŭ celo (trankvila sono por malstreĉiĝo kaj dormo), sed funkcias alie kaj **ne estas kunfanditaj**. **BorderlessMelodies** estas komponisto de originala muziko laŭ ĝenro kaj semo (kun eksporto WAV/FLAC/MIDI kaj kunhavigeblaj kodoj), kun laŭvolaj malstreĉaj tavoloj. Vidu ankaŭ: [ASMR](https://chiuta.github.io/ASMR/) — miksilo de sonpejzaĝoj kaj tuŝaj ekigiloj (ASMR), kun tempigitaj scenoj kaj dormtempigilo; [CalmWaves](https://chiuta.github.io/CalmWaves/) — generativa ĉirkaŭsona komponaĵo (intenco, tona paletro, denseco) kun varianta kodo, sintezita voĉo kaj bildigoj; [Aurora](https://chiuta.github.io/Aurora/) — ĉakraj tonoj, binaŭraj batoj kaj spirgvidilo por meditado. Elektu laŭ bezono: sonpejzaĝoj kaj ekigiloj = ASMR; generita ĉirkaŭsona peco = CalmWaves; muziko laŭ ĝenro/semo = BorderlessMelodies; ĉakra meditado = Aurora.

## Historio / Ŝanĝprotokolo
- **2.1.0 — 2026-10-27:** permana elektilo de ŝlosilo (toniko), portata en la ligilo/QR/seancoj/JSON-agordoj; noto "vidu ankaŭ" (ASMR, CalmWaves, Aurora), sen kunfando; linioj Stato/Senrete; CHANGELOG.md (antaŭa: v2.0.0).

- 1.2.8 — 2026-10-23: Konservaj ŝlosiloj nun portas la prefikson de la aplikaĵo (`borderlessmelodies.sessions`); ekzistantaj datumoj (konservitaj seancoj) estas aŭtomate migrataj ĉe starto, kaj malnovaj kopioj `.fff.json` ankoraŭ povas esti importataj. fff-kit 1.2.0: sen-prefiksa konservado korektita
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking
- 1.2.4 — 2026-10-22: la blokaj dialogoj `alert()`/`confirm()` (forigo de ĝenro, eraroj de importo de agordoj kaj ĝenra pako, averto pri video en progreso) estas anstataŭitaj de tradukitaj inline avizoj kaj inline konfirmo; minimuma teksta grandeco 12 px kaj tuŝceloj ≥ 24 px en poŝtelefono.
- 1.2.3 — 2026-10-22: La etikedoj de opcioj en la ĝenra redaktilo kaj en la eksporto (ondoformoj, bas- kaj arpeĝaj ŝablonoj, teksturoj, gamoj, progresioj, aŭdioformato) nun estas tradukitaj en ĉiujn 8 lingvojn kaj ĝisdatiĝas kiam la lingvo ŝanĝiĝas.
- 1.2.2 — 2026-10-22: La etikedoj por ekranlegiloj (fermi, eliri, play/pause, mini-ludilo, zomo, konservitaj seancoj, formato de kovrilo kaj video, stop, subteno, 2D/3D) nun estas tradukitaj kaj ĝisdatiĝas kiam la lingvo ŝanĝiĝas.
- 1.2.1 — 2026-10-22: **korekto**: la medicina rezigno de respondeco, la ilokonsilo de la tutekrana vidigilo kaj la ARIA-etikedo de la supra breto nun estas tradukitaj en ĉiujn ok lingvojn.
- 1.1.0 — 2026-10-14: konservitaj seancoj, QR/ligilo por la seanco, agordebla malintensiĝo, "senlima" kit. Testoj: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo
- **1.0.3 — 11 oktobro 2026:** aŭtomata hela temo (`prefers-color-scheme: light`; la malhela temo restas implicita) kaj presa stilfolio; kontrolite en Chromium kun helaj kaj malhelaj kolorskemoj (axe 0 malobservoj ĉe 1280×800 kaj 360×740) kaj kun reala ludado (post Play la stato fariĝas "Playing", la aŭdia kunteksto ekas per gesto de la uzanto).
- **1.0.2 — 11 oktobro 2026:** aŭtomata halto (dormo) kun malintensiĝo de 15 s, inkluzivita en la eksportitaj/importitaj agordoj (nekonataj valoroj estas ignorataj ĉe importo); la etikedoj de la Solfeĝaj frekvencoj nun estas montrataj en la interfaca lingvo (antaŭe ili aperis en la angla en FR/IT/ES/PT/DE); CSP kun `sha256`-haketo por la skripto (sen `'unsafe-inline'` en `script-src`); la novaj tekstoj estas en 7 lingvoj; testite kun aktiva CSP (0 eraroj) kaj axe-core 0 malobservoj ĉe 1280×800 kaj 360×740.

- **1.0.1 — 11 oktobro 2026:** la aŭdioeksporto estas pli reproduktebla: bruo, resono, gongo kaj konkilo uzas, ĉe eksporto, pseŭdohazardan generilon derivitan el la semo (antaŭe ili uzis `Math.random`). Restanta limigo: du eksportoj kun la samaj agordoj ankoraŭ diferencas je ±1 LSB en ~0,05% de la specimenoj (mezurite sur 1 min da aŭdio), do ili ne estas bito-post-bite identaj, pro la glitkoma aritmetiko de la aŭdia motoro de la retumilo.
- Noto en 7 lingvoj aperis sub la frekvencoj "Solfeggio": la etikedoj (liberigo, regenero, harmonio…) estas tradiciaj/ezoteraj atribuoj, sen scienca pruvo; same la nomoj de la cerbaj ondoj estas indikaj.
- Sekureco/alireblo: aldoniĝis CSP-meta (`default-src 'none'`), `region`-orientiloj por la supra breto kaj la mini-ludilo; axe-core 0 malobservoj ĉe 1280×800 kaj 360×740. La formato de la agorda dosiero (JSON) restas `version: 1.0` por kongrueco de importo.
