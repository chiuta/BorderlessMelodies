# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.2.3 · **Ultimo data kana ladi nevimata:** 2026-11-22

**Stari:** stabilo · **Offline:** kompleto

Limbi la interfaceski: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jek generatori muzikakoro originalo, kerdo algoritmikones ando browseri, le opsionale shtrati tonurendar baro relaksarimasko ("Relaxation waves").

**Live:** https://chiuta.github.io/BorderlessMelodies/

![Screenshot](screenshot.en.png)

## So si

Borderless Melodies si jek HTML fișieri save kai sintetizin muzika ando chacho vaxt prekal Web Audio: bi samplurenge ni zapisurenge, numa procedurali sintezha. Alosares jek genuri, jek seed thaj jek duratia, thaj i aplikatsia komponil i melodia, o akompaniamenti thaj o bas, save šaj le ashunes vaj le eksportines.

## Funkționalitatsi

- Alosaripe le genuresko andar jek lista thaj jek editori vaš genuri aresko ("Create custom genre": skala, progresia, metrika 4/4, 3/4, 5/4, 7/4, tempo, melodia lead, pad/akordi, bas, tekstura, filtri, reverb, opsii avansate); le genurja si ghindine ande "My Genres" thaj šaj si eksportime/importime (JSON).
- Kompozitsia: Seed (le "Randomize"), Tempo, "Variety & arc", Duratia (2, 5, 10, 20 min vaj loop bi agorimasko), "Regenerate".
- "Relaxation waves": jek shtrati ajutatori ande modurja Pure tone, Binaural vaj Isochronic, le frekventsa purtatoreski, le frekventsa le ritmoski thaj le mixesko. I aplikatsia phenel kai on si dine numa vaš relaksarimos, na sar sastaripe medikalo, thaj si ande late avertismentura (epilepsia, graviditati, šoferimos).
- "Human voice": jek shtrati vokali bi lafengi, sintetizime prekal formanți, le maškar chara (shavoro, terno, baro, phuro, robotiko melodiozo).
- "Gong & conch": jek gong thaj jek conch sintetizime, save šaj si pingarde manualo vaj avtomatiko ando kezdo/agor.
- **Stop avtomatiko (sovipe):** pas 15, 30, 45, 60 vaj 90 minuti katar o Play, o volumi tromol 15 sekundenge thaj o ašunipe ačhol (o numaripe pale ghilol ke si pauza; Stop les anulil); i valoare si ande eksporti/importi le setingurengo JSON (`sleepMin`).
- Ašunipe le Play/Stop, volumi thaj jek vizualizatori fraktali pe sa o ekrani (2D/3D).
- Eksporti audio WAV vaj FLAC (1-20 min), eksporti/importi le setingurengo (JSON), jek kopertă generativo (PNG/WebP/JPEG) phandlo la seed, eksporti video WebM le vizualizatoreskoro.
- Interface ande 8 limbi: EN, RO, FR, IT, ES, PT, DE, HU.

## Nevimata (v1.1.0)

- **Sesiuni ghindine**: o genuri, i seed, o tempo, i duratia, o timeri thaj i duratia le fade-oski si ghindine tela jek nav (maximum 30; o isto nav, bi te dikhel mare/cine chara, dumuchil o purano); si load thaj te našaves andar i lista; ghindine local thaj ande kopia `.fff.json`. Datele xarabime andar `localStorage` den jek lista chuchi, bi greshale.
- **Kod QR / link**: i sesiunea avutni ola kerela jek kod QR (thaj jek link le `#…`) save šaj te ginalol aver instantsa andar jek imaž, tekst lipime vaj link. Jek link putardo **na ashuta** o zvuko avtomatiko. Le valorile avri andar o interval si zumavde ando interval, le genurja na ginoskime si refuzime; le genurja aresko na si xutavde.
- **Fade konfigurabilo ando stop avtomatiko** (15 s sar standardo, 1 min, 5 min, 10 min): o volumi tromol progresivo ande ultime sekundi le timereski, verifikime ando chacho vaxt ande teste.
- **Kit**: Transparentsa thaj kopia `.fff.json` (`core, label, bundle, qr`).
- **Limbi thaj traducerea**: Le neve teksturi si ande 8 limbi le aplikatsiakere (RO, EN, FR, IT, ES, PT, DE, HU). Le traducerea FR/IT/ES/PT/DE/HU si avtomatike thaj **na verifikime katar vorbitorurja nativa**; o dialogo le kitesko si ande 8 limbi.

## Ghid le xasnaritorjengo

1. Alosares i limba le butonenca EN / RO / FR / IT / ES / PT / DE / HU.
2. Alosares jek genuri (vaj "Create custom genre", konfigurisar les thaj ladares "Save").
3. Setinisar Seed (vaj 🎲 Randomize), Tempo thaj Duratia.
4. Opsionale: aktivinisar "Relaxation waves", "Human voice" vaj o gong/conch.
5. Ladares ▶ Play; Space sikavel/ačhavel o ašunipe (kana o fokusi na si pe jek câmpo vaj buton).
6. Ando vizualizatori fraktali: `+` / `=` boldel maj but, `-` / `_` boldel maj tikno, `0` reseta, Esc phandel.
7. Tela "Export" alosares i duratia thaj o formati (WAV vaj FLAC) thaj ladares "Export audio".
8. Te ghindines i konfigurasia: "Export settings (JSON)" thaj, maj palal, "Import settings"; sa gija "Export my genres" / "Import genres".
9. "Generate cover" kerel i kopertă, pala kodo "Export PNG" (vaj WebP/JPEG). "Record video" zapisil ando chacho vaxt (jek klipi vaš 20 minuti lel 20 minuti).

## Privatitatea thaj reti

- O kit "borderless" (`fff-kit`, modulurja `core, label, bundle, qr`) si lipime ande `index.html`: na kerel ni jek cerere ande reti. O dialogo "Transparency" (ladares pe versia) sikavel i reti deklarime (0 cereri avrutne), le chavea `localStorage`, SHA-256 le fișieriskoro thaj del jek kopia backup `.fff.json` (opsionale kriptime la parola, AES-GCM). Le kodurja QR si kerde thaj ginde local; o ginipe kerela numa andar jek imaž alosardi katar o xasnaritori, bi kamera.

- I aplikatsia na xasnil `localStorage`, `sessionStorage` vaj IndexedDB: ništi na ačhola maškar sesiuni; ghindines numa prekal le fișieria eksportime.
- Na kerel ni jek cerere ande reti (na si late `fetch`, CDN vaj skripti avrutne); i pagina si la jek politika CSP restriktivo (`default-src 'none'`, skripti permisime numa prekal jek hash `sha256`, bi `'unsafe-inline'` vaš skripti; stil inline, imažuri thaj audio numa `data:`/`blob:`). Si late numa linkuri, putarde ko klik, kaj trom.tf, Buy Me a Coffee.

## Avertismenti

Kontinutsi informativo/eksperiencialo. O shtrati "Relaxation waves" (tonuri pure, binaurali, izokroni) si dino numa vaš relaksarimos, na si sastaripe medikalo thaj na lel o than le medikalo sfatuko; le dokazurja shtiintifike vaš le efektura le ritmenge binaurali/izokroni si limitime. Na si rekomandime ke epilepsia, aver bolimata neurologiko vaj graviditati bi o acordi le doktoreskoro; na ašunes kana šoferis; ačhav te ašunes te dikhes discomforto; xasnisar tikno volumi. O avertismenti si ando aplikatsia (o panou "Relaxation waves") thaj ando footeri le paginako.

## Te ašunes local / offline

Telecarisar `index.html` thaj putar les ando browseri; kerel buti kompleto bi internet.

## Licentsa

MIT — dikh o fișieri LICENSE

Le kompoziții eksportime (audio, MIDI) si dine tela CC0 1.0: xasnisar len slobodo, ande lende vaš komercialo, bi atribuire. I licentsa MIT acoperil numa o kodo le aplikatsiako.

## Audit

2026-10-10: verifikime kai o kodo na si ni `fetch`, XHR, WebSocket vaj resursi avrutne (0 cereri ande reti ando browseri) thaj kai na xasnil nijek stokaripe local. I pagina na si la politika CSP (meta). Rezolvime: nava accesibile vaš toggleuri/selectoruri, kontrast, jek notă avertismentoski ando footeri.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakti: alexio@trom.tf

## Kheiv alosardo manualo thaj partajarea reproducibilo (2.1.0)

**Kheiv (tonika):** jek selectori ando panou “Composition”: “Automatic (from the seed)” (implicit, sar maj anglal) vaj jek katar le 12 tonici (C … B). I isto kompozitsia (seed, genuri, tempo) si **transpusa** ando kheiv alosardo; ritmo, melodia thaj o ačhipe le kompozitsiako ačhon isto. Kontrolo **Style** ačhol o alosaripe/editarea le genureski (skala, progresia, metrika, tempo, tekstura). **Partajarea reproducibilo:** i seed thaj o kod skurto `BM1-…` (i isto kompozitsia pe sa) sas dija; jek kheiv manualo džal ando link `#bm1;…;k=…`, QR, sesiuni ghindine thaj setinguri JSON (`rootPc`), dar **na** ando kod skurto BM1 (savo ačhol chučo kana o kheiv na si “Automatic”). Eksporti audio (WAV/FLAC) thaj MIDI sas dino thaj xasnil o kheiv alosardo.

## Dikh vi: aplikatsii le leskere (na unite)

Kala aplikatsii si le isto skopo (zvuko mišto vaš relaksarimos thaj sovipe) dar kerel buti diferit thaj **na si unite**. **BorderlessMelodies** si jek kompozitori muzikakoro originalo pe genuri thaj seed (le eksporti WAV/FLAC/MIDI thaj kodurja partajabile), le shtrati relaksarimaske opsionale. Dikh vi: [ASMR](https://chiuta.github.io/ASMR/) — jek mixeri le peizajurenge zvukoske thaj le trigerenge de atingere (ASMR), le scene temporizime thaj jek timeri vaš sovipe; [CalmWaves](https://chiuta.github.io/CalmWaves/) — jek kompozitsia ambient generativo (intentsa, paleta tonali, densitati) le jek kod le variantako, glaso sintetizime thaj vizualizari; [Aurora](https://chiuta.github.io/Aurora/) — tonuri chakra, ritmura binaurali thaj jek ghid le sasteskoro vaš meditatsia. Alosares ko kamipe: peizajurja zvukoske thaj trigerura = ASMR; jek bucata ambient kerdi = CalmWaves; muzika pe genuri/seed = BorderlessMelodies; meditatsia chakra = Aurora.

## Istoria / Changelog
- **2.1.0 — 2026-10-27:** selectori le kheivesko manualo (tonika), dino ando link/QR/sesiuni/setinguri JSON; notă “dikh vi” (ASMR, CalmWaves, Aurora), bi unire; rindurja Status/Offline; CHANGELOG.md (maj anglal: v2.0.0).

- 1.2.8 — 2026-10-23: Chavea le stokaripeske si le prefixi le aplikatsiako (`borderlessmelodies.sessions`); le datele ke si (sesiuni ghindine) si migrime avtomatiko ko start, thaj le kopii `.fff.json` phurane šaj ke si importime. fff-kit 1.2.0: stokaripe bi prefixi rezolvime
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: zonurja de atingere thaj mărimea minimo le tekstoski
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 iteratsii, protecția anti-clickjacking
- 1.2.4 — 2026-10-22: le dialogurja blokante `alert()`/`confirm()` (našavipe le genureskoro, greshale ande importi le setingurengo thaj le pachetoske le genurenge, avertismenti vaš video ando progres) si ankerde le notice inline traduse thaj jek konfirmare inline; mărimea minimo le tekstoski 12 px thaj zonurja de atingere ≥ 24 px ando mobili.
- 1.2.3 — 2026-10-22: Etiketurja le opsiilenge ando editori le genureskoro thaj ando eksporti (forme de undă, modeluri vaš bas thaj arpegiu, tekstur, skali, progresii, formati audio) si akana traduse ande sa le 8 limbi thaj nevion kana ladol i limba.
- 1.2.2 — 2026-10-22: Etiketurja vaš cititorura de ekran (phandipe, avrikeripe, play/pauză, mini player, zoom, sesiuni ghindine, formati le kopertako thaj le videoski, stop, suporti, 2D/3D) si akana traduse thaj nevion kana ladol i limba.
- 1.2.1 — 2026-10-22: **rezolvime**: o disclaimeri medikalo, o tooltip le vizualizatoreskoro pe sa o ekrani thaj o ARIA label le barako de opra si akana traduse ande sa le oxto limbi.
- 1.1.0 — 2026-10-14: sesiuni ghindine, QR/link vaš sesiunea, fade konfigurabilo, kit "borderless". Teste: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** i versia thaj i data le ultimo nevimataki si sikade ando aplikatsia
- **1.0.3 — 11 oktombri 2026:** tema khamutni avtomatiko (`prefers-color-scheme: light`; i tema kalo ačhol implicito) thaj jek stilo vaš printarimos; verifikime ando Chromium le schemurja khamutne thaj kale (axe 0 violări ko 1280×800 thaj 360×740) thaj le ašunipe chacho (pala Play i stari avel "Playing", o kontekst audio keźdil ko gestu le xasnaritoreskoro).
- **1.0.2 — 11 oktombri 2026:** stop avtomatiko (sovipe) le fade 15 s, ande ando eksporti/importi le setingurengo (le valorile na ginoskime si ignorime ando importi); le etiketurja le frekvențenge Solfeggio si akana sikade ande limba le interfaceski (maj anglal ankalenas ande English ando FR/IT/ES/PT/DE); CSP le hash `sha256` vaš skripti (bi `'unsafe-inline'` ando `script-src`); le neve teksturi si ande 7 limbi; testime le CSP aktivo (0 greshale) thaj axe-core 0 violări ko 1280×800 thaj 360×740.

- **1.0.1 — 11 oktombri 2026:** o eksporti audio si maj reproducibilo: zgomoto, reverb, gong thaj conch xasnin, ando eksporti, jek generatori pseudo-aleatoro derivime andar i seed (maj anglal xasnin `Math.random`). Limita ke ačhol: duj eksporturja le isto setinguri diferin ke ±1 LSB ando ~0,05% le samplurendar (măsurime pe 1 min audio), deci na si bit cu bit isto, ke i aritmetika floating-point le motoreskoro audio le browsereskoro.
- Jek notă ande 7 limbi avili tela le frekvenții “Solfeggio”: le etiketurja (eliberare, regenerare, harmonia…) si atribuiri traditsionale/ezoterike, bi dokazurja shtiintifike; sa gija le nava le valurenge cerebrale si indikative.
- Siguranța/accesibilitatea: jek CSP meta sas thodo (`default-src 'none'`), landmarkurja `region` vaš o bari de opra thaj o mini-player; axe-core 0 violări ko 1280×800 thaj 360×740. O formati le fișierieskoro le setingurengo (JSON) ačhol `version: 1.0` vaš kompatibilitati ando importi.
