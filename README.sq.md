# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësimi i fundit:** 2026-11-22

**Statusi:** i qëndrueshëm · **Jashtë linje:** i plotë

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një gjenerator muzike origjinale, e krijuar në mënyrë algoritmike në shfletues, me shtresa toni opsionale për relaksim ("Valët e relaksimit").

**Drejtpërdrejt:** https://chiuta.github.io/BorderlessMelodies/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Borderless Melodies është një skedar i vetëm HTML që sintetizon muzikë në kohë reale përmes Web Audio: pa mostra apo regjistrime, vetëm sintezë procedurale. Ju zgjidhni një zhanër, një farë (seed) dhe një kohëzgjatje, dhe aplikacioni kompozon melodinë, shoqërimin dhe basin, të cilat mund t'i dëgjoni ose t'i eksportoni.

## Veçoritë

- Zgjedhja e zhanrit nga një listë dhe një redaktues për zhanret tuaja ("Krijo zhanër të personalizuar": shkallë, progresion, metrikë 4/4, 3/4, 5/4, 7/4, tempo, melodia kryesore, pad/akorde, bas, teksturë, filtër, reverb, opsione të avancuara); zhanret ruhen te "Zhanret e mia" dhe mund të eksportohen/importohen (JSON).
- Kompozimi: Farë (seed) (me "Rastësisht"), Tempo, "Larmi dhe hark", Kohëzgjatja (2, 5, 10, 20 min ose cikël i vazhdueshëm), "Rigjenero".
- "Valët e relaksimit": një shtresë ndihmëse në mënyrat Ton i pastër, Binaural ose Izokron, me frekuencë bartëse, frekuencë ritmi dhe përzierje. Aplikacioni deklaron se ofrohen vetëm për relaksim, jo si trajtim mjekësor, dhe përmban paralajmërime (epilepsi, shtatzëni, drejtim automjeti).
- "Zëri njerëzor": një shtresë vokale pa fjalë, e sintetizuar përmes formantëve, me disa karaktere (fëmijë, adoleshent, i rritur, i moshuar, robotik melodioz).
- "Gong dhe guaskë": një gong dhe një guaskë të sintetizuara, që mund të aktivizohen manualisht ose automatikisht në fillim/fund.
- **Ndalimi automatik (gjumi):** pas 15, 30, 45, 60 ose 90 minutash nga Play, volumi ulet gjatë 15 sekondave dhe luajtja ndalet (numërimi mbrapsht vazhdon gjatë pauzës; Stop e anulon); vlera përfshihet në eksportin/importin e cilësimeve JSON (`sleepMin`).
- Luajtja me Play/Stop, volumi dhe një vizualizues fraktal në ekran të plotë (2D/3D).
- Eksport audio WAV ose FLAC (1-20 min), eksport/import cilësimesh (JSON), një kopertinë gjenerative (PNG/WebP/JPEG) e lidhur me farën, eksport video WebM i vizualizuesit.
- Ndërfaqe në 8 gjuhë: EN, RO, FR, IT, ES, PT, DE, HU.

## Veçori të reja (v1.1.0)

- **Sesione të ruajtura**: zhanri, fara, tempo, kohëzgjatja, kohëmatësi dhe kohëzgjatja e zbehjes ruhen me një emër (maksimumi 30; i njëjti emër, pa dallim shkronjash të mëdha e të vogla, e mbishkruan). Ngarkohen dhe fshihen nga lista; ruhen lokalisht dhe përfshihen në kopjen `.fff.json`. Të dhënat e dëmtuara në `localStorage` japin një listë bosh, pa gabime.
- **Kod QR / lidhje**: sesioni aktual bëhet kod QR (dhe lidhje me `#…`) që një instancë tjetër mund ta lexojë nga një imazh, tekst i ngjitur ose lidhje. Një lidhje e hapur **nuk e nis zërin** automatikisht. Vlerat jashtë intervalit kufizohen, zhanret e panjohura refuzohen; zhanret e personalizuara nuk ndahen.
- **Zbehje e konfigurueshme në ndalimin automatik** (15 s si parazgjedhje, 1 min, 5 min, 10 min): volumi zvogëlohet gradualisht në sekondat e fundit të kohëmatësit, e verifikuar në kohë reale në teste.
- **Kit**: Transparencë dhe kopje `.fff.json` (`core, label, bundle, qr`).
- **Gjuhët dhe përkthimet**: Tekstet e reja janë në 8 gjuhët e aplikacionit (RO, EN, FR, IT, ES, PT, DE, HU). Përkthimet FR/IT/ES/PT/DE/HU janë automatike dhe **nuk janë verifikuar nga folës amtarë**; dialogu i kit-it është në 8 gjuhë.

## Udhëzues përdorimi

1. Zgjidhni gjuhën me butonat EN / RO / FR / IT / ES / PT / DE / HU.
2. Zgjidhni një zhanër (ose "Krijo zhanër të personalizuar", konfigurojeni dhe shtypni "Ruaj").
3. Caktoni Farën (seed) (ose 🎲 Rastësisht), Tempon dhe Kohëzgjatjen.
4. Opsionalisht: aktivizoni "Valët e relaksimit", "Zërin njerëzor" ose gongun/guaskën.
5. Shtypni ▶ Play; Hapësira nis/ndalon luajtjen (kur fokusi nuk është në një fushë ose buton).
6. Në vizualizuesin fraktal: `+` / `=` zmadhon, `-` / `_` zvogëlon, `0` rivendos, Esc mbyll.
7. Te "Eksport" zgjidhni kohëzgjatjen dhe formatin (WAV ose FLAC) dhe shtypni "Eksporto audion".
8. Për të ruajtur konfigurimin: "Eksporto cilësimet (JSON)" dhe, më vonë, "Importo cilësimet"; po kështu "Eksporto zhanret e mia" / "Importo zhanret".
9. "Gjenero kopertinën" krijon kopertinën, pastaj "Eksporto PNG" (ose WebP/JPEG). "Regjistro video" regjistron në kohë reale (një klip 20-minutësh zgjat 20 minuta).

## Privatësia dhe rrjeti

- Kit-i "pa kufij" (`fff-kit`, modulet `core, label, bundle, qr`) është ngjitur në `index.html`: nuk bën asnjë kërkesë rrjeti. Dialogu "Transparencë" (klikim mbi versionin) tregon rrjetin e deklaruar (0 kërkesa të jashtme), çelësat e `localStorage`, SHA-256 të skedarit dhe ofron një kopje rezervë `.fff.json` (opsionalisht e enkriptuar me fjalëkalim, AES-GCM). Kodet QR gjenerohen dhe lexohen lokalisht; leximi bëhet vetëm nga një imazh i zgjedhur nga përdoruesi, pa kamerë.

- Aplikacioni nuk përdor `localStorage`, `sessionStorage` apo IndexedDB: asgjë nuk ruhet mes sesioneve; ruani vetëm përmes skedarëve të eksportuar.
- Nuk bën asnjë kërkesë rrjeti (nuk ka `fetch`, CDN apo skripte të jashtme); faqja ka një politikë të rreptë CSP (`default-src 'none'`, skripti lejohet vetëm përmes një hash-i `sha256`, pa `'unsafe-inline'` për skripte; stili inline, imazhet dhe audioja vetëm `data:`/`blob:`). Përmban vetëm lidhje, që hapen me klikim, drejt trom.tf, Buy Me a Coffee.

## Paralajmërim

Përmbajtje informuese/përvojore. Shtresa "Valët e relaksimit" (tone të pastra, binaurale, izokrone) ofrohet vetëm për relaksim, nuk është trajtim mjekësor dhe nuk zëvendëson këshillën mjekësore; dëshmitë shkencore për efektet e ritmeve binaurale/izokrone janë të kufizuara. Nuk rekomandohet në rast epilepsie, çrregullimi tjetër neurologjik ose shtatzënie pa miratimin e mjekut; mos e dëgjoni gjatë drejtimit të automjetit; ndaloni nëse ndjeni shqetësim; përdorni volum të ulët. Paralajmërimi shfaqet në aplikacion (paneli "Valët e relaksimit") dhe në fund të faqes.

## Ekzekutimi lokal / jashtë linje

Shkarkoni `index.html` dhe hapeni në shfletues; funksionon plotësisht pa internet.

## Licenca

MIT — shihni skedarin LICENSE

Pjesët e eksportuara (audio, MIDI) lëshohen nën CC0 1.0: përdorini lirisht, përfshirë në mënyrë komerciale, pa atribuim. Licenca MIT mbulon vetëm kodin e aplikacionit.

## Auditimi

2026-10-10: u verifikua që kodi nuk përmban `fetch`, XHR, WebSocket apo burime të jashtme (0 kërkesa rrjeti në shfletues) dhe që nuk përdoret ruajtje lokale. Faqja nuk ka politikë CSP (meta). Të korrigjuara: emra të aksesueshëm për ndërruesit/përzgjedhësit, kontrasti, një shënim paralajmërues në fund të faqes.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Çelës i zgjedhur manualisht dhe ndarje e riprodhueshme (2.1.0)

**Çelësi (toni bazë):** një përzgjedhës në panelin "Kompozimi": "Automatik (nga fara)" (parazgjedhja, si më parë) ose një nga 12 tonet bazë (C … B). I njëjti kompozim (farë, zhanër, tempo) **transpozohet** në çelësin e zgjedhur; ritmi, melodia dhe pjesa tjetër e kompozimit mbeten identike. Kontrolli **Stili** mbetet zgjedhja/redaktimi i zhanrit (shkallë, progresion, metrikë, tempo, tekstura). **Ndarja e riprodhueshme:** fara dhe kodi i shkurtër `BM1-…` (i njëjti kompozim kudo) ekzistonin tashmë; një çelës manual shkon në lidhjen `#bm1;…;k=…`, QR, sesionet e ruajtura dhe cilësimet JSON (`rootPc`), por **jo** në kodin e shkurtër BM1 (që mbetet bosh për sa kohë çelësi nuk është "Automatik"). Eksporti audio (WAV/FLAC) dhe MIDI ekzistonin tashmë dhe përdorin çelësin e zgjedhur.

## Shihni edhe: aplikacione të lidhura (të pabashkuara)

Këto aplikacione përputhen në qëllim (zë i qetë për relaksim dhe gjumë) por funksionojnë ndryshe dhe **nuk janë bashkuar**. **BorderlessMelodies** është një kompozitor muzike origjinale sipas zhanrit dhe farës (me eksport WAV/FLAC/MIDI dhe kode të ndashme), me shtresa opsionale relaksimi. Shihni edhe: [ASMR](https://chiuta.github.io/ASMR/) — një mikser peizazhesh zanore dhe nxitësish prekjeje (ASMR), me skena të kohëzuara dhe kohëmatës gjumi; [CalmWaves](https://chiuta.github.io/CalmWaves/) — një kompozim ambient gjenerativ (synim, paletë tonale, dendësi) me kod varianti, zë të sintetizuar dhe vizualizime; [Aurora](https://chiuta.github.io/Aurora/) — tone çakrash, ritme binaurale dhe një udhëzues frymëmarrjeje për meditim. Zgjidhni sipas nevojës: peizazhe zanore dhe nxitës = ASMR; një pjesë ambient e gjeneruar = CalmWaves; muzikë sipas zhanrit/farës = BorderlessMelodies; meditim çakrash = Aurora.

## Historiku / Regjistri i ndryshimeve
- **2.1.0 — 2026-10-27:** përzgjedhës manual i çelësit (toni bazë), bartur në lidhje/QR/sesione/cilësime JSON; shënimi "shihni edhe" (ASMR, CalmWaves, Aurora), pa bashkim; rreshtat Statusi/Jashtë linje; CHANGELOG.md (e mëparshmja: v2.0.0).

- 1.2.8 — 2026-10-23: Çelësat e ruajtjes tani mbajnë parashtesën e aplikacionit (`borderlessmelodies.sessions`); të dhënat ekzistuese (sesionet e ruajtura) migrohen automatikisht në nisje, dhe kopjet e vjetra `.fff.json` mund të importohen ende. fff-kit 1.2.0: ruajtja pa parashtesë u korrigjua
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking
- 1.2.4 — 2026-10-22: dialogët bllokues `alert()`/`confirm()` (fshirja e zhanrit, gabimet e importit të cilësimeve dhe paketës së zhanreve, paralajmërimi i videos në vazhdim) zëvendësohen me njoftime inline të përkthyera dhe një konfirmim inline; madhësia minimale e tekstit 12 px dhe objektivat e prekjes ≥ 24 px në celular.
- 1.2.3 — 2026-10-22: Etiketat e opsioneve në redaktuesin e zhanrit dhe në eksport (format valësh, modele basi dhe arpezhi, tekstura, shkallë, progresione, formati audio) tani përkthehen në të 8 gjuhët dhe përditësohen kur ndryshon gjuha.
- 1.2.2 — 2026-10-22: Etiketat për lexuesit e ekranit (mbyll, dil, play/pause, mini lojtar, zmadhim, sesionet e ruajtura, formati i kopertinës dhe i videos, stop, mbështetje, 2D/3D) tani përkthehen dhe përditësohen kur ndryshon gjuha.
- 1.2.1 — 2026-10-22: **korrigjim**: mohimi mjekësor, këshilla e vizualizuesit në ekran të plotë dhe etiketa ARIA e shiritit të sipërm tani përkthehen në të tetë gjuhët.
- 1.1.0 — 2026-10-14: sesione të ruajtura, QR/lidhje për sesionin, zbehje e konfigurueshme, kit-i "pa kufij". Teste: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** versioni dhe data e përditësimit të fundit shfaqen në aplikacion
- **1.0.3 — 11 tetor 2026:** temë e çelët automatike (`prefers-color-scheme: light`; tema e errët mbetet parazgjedhja) dhe një fletë stili për printim; verifikuar në Chromium me skema të çelëta dhe të errëta (axe 0 shkelje në 1280×800 dhe 360×740) dhe me luajtje reale (pas Play gjendja bëhet "Playing", konteksti audio nis me gjestin e përdoruesit).
- **1.0.2 — 11 tetor 2026:** ndalim automatik (gjumi) me zbehje 15 s, i përfshirë në cilësimet e eksportuara/importuara (vlerat e panjohura shpërfillen gjatë importit); etiketat e frekuencave Solfeggio tani shfaqen në gjuhën e ndërfaqes (më parë shfaqeshin në anglisht në FR/IT/ES/PT/DE); CSP me hash `sha256` për skriptin (pa `'unsafe-inline'` në `script-src`); tekstet e reja janë në 7 gjuhë; testuar me CSP aktive (0 gabime) dhe axe-core 0 shkelje në 1280×800 dhe 360×740.

- **1.0.1 — 11 tetor 2026:** eksporti audio është më i riprodhueshëm: zhurma, reverbi, gongu dhe guaska përdorin, gjatë eksportit, një gjenerator pseudorastësor të nxjerrë nga fara (më parë përdornin `Math.random`). Kufizimi që mbetet: dy eksporte me të njëjtat cilësime ende ndryshojnë me ±1 LSB në ~0,05% të mostrave (matur mbi 1 min audio), pra nuk janë identike bit për bit, për shkak të aritmetikës me pikë lundruese të motorit audio të shfletuesit.
- Një shënim në 7 gjuhë u shfaq nën frekuencat "Solfeggio": etiketat (çlirim, rigjenerim, harmoni…) janë atribuime tradicionale/ezoterike, pa dëshmi shkencore; po kështu emrat e valëve të trurit janë treguese.
- Siguria/aksesueshmëria: u shtua një meta CSP (`default-src 'none'`), pika orientuese `region` për shiritin e sipërm dhe mini lojtarin; axe-core 0 shkelje në 1280×800 dhe 360×740. Formati i skedarit të cilësimeve (JSON) mbetet `version: 1.0` për përputhshmëri importi.
