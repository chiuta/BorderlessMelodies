# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno

Jezici sučelja: **rumunjski, engleski, francuski, talijanski, španjolski, portugalski (PT), njemački, mađarski**

Generator izvorne glazbe, algoritamski stvorene u pregledniku, s neobveznim tonskim slojevima za opuštanje („Valovi opuštanja“).

**Uživo:** https://chiuta.github.io/BorderlessMelodies/

![Snimka zaslona](screenshot.en.png)

## Što je to

Borderless Melodies je jedna HTML datoteka koja u stvarnom vremenu sintetizira glazbu putem Web Audija: bez uzoraka i snimaka, samo proceduralna sinteza. Birate žanr, seed (početnu vrijednost) i trajanje, a aplikacija komponira melodiju, pratnju i bas, koje možete slušati ili izvesti.

## Značajke

- Odabir žanra s popisa i uređivač za vlastite žanrove („Stvori vlastiti žanr“: ljestvica, progresija, mjera 4/4, 3/4, 5/4, 7/4, tempo, vodeća melodija, pad/akordi, bas, tekstura, filtar, jeka, napredne opcije); žanrovi se spremaju u „Moji žanrovi“ i mogu se izvoziti/uvoziti (JSON).
- Skladba: Seed (s „Nasumično“), Tempo, „Raznolikost i luk“, Trajanje (2, 5, 10, 20 min ili neprekidna petlja), „Ponovno generiraj“.
- „Valovi opuštanja“: pomoćni sloj u načinima Čisti ton, Binauralni ili Izokronični, s nosivom frekvencijom, frekvencijom udara i miksom. Aplikacija navodi da se nude samo za opuštanje, a ne kao medicinski tretman, i sadrži upozorenja (epilepsija, trudnoća, vožnja).
- „Ljudski glas“: vokalni sloj bez riječi, sintetiziran putem formanata, s nekoliko karaktera (dijete, tinejdžer, odrasla osoba, starija osoba, melodičan robotski).
- „Gong i školjka“: sintetizirani gong i školjka, koji se mogu aktivirati ručno ili automatski na početku/kraju.
- **Automatsko zaustavljanje (spavanje):** nakon 15, 30, 45, 60 ili 90 minuta od pritiska na Play glasnoća se tijekom 15 sekundi smanjuje i reprodukcija se zaustavlja (odbrojavanje se nastavlja dok je pauzirano; Stop ga otkazuje); vrijednost je uključena u izvoz/uvoz postavki u JSON-u (`sleepMin`).
- Reprodukcija s Play/Stop, glasnoćom i fraktalnim vizualizatorom preko cijelog zaslona (2D/3D).
- Izvoz zvuka u WAV ili FLAC (1-20 min), izvoz/uvoz postavki (JSON), generativni omot (PNG/WebP/JPEG) vezan uz seed, izvoz videa vizualizatora u WebM.
- Sučelje na 8 jezika: EN, RO, FR, IT, ES, PT, DE, HU.

## Nove značajke (v1.1.0)

- **Spremljene sesije**: žanr, seed, tempo, trajanje, mjerač vremena i trajanje stišavanja čuvaju se pod imenom (najviše 30; isto ime, bez obzira na velika/mala slova, prepisuje se). Učitavanje i brisanje s popisa; pohranjeno lokalno i uključeno u kopiju `.fff.json`. Oštećeni podaci u `localStorage` daju prazan popis, bez pogrešaka.
- **QR kod / poveznica**: trenutna sesija postaje QR kod (i poveznica s `#…`) koju druga instanca može pročitati iz slike, zalijepljenog teksta ili poveznice. Otvorena poveznica **ne pokreće zvuk** automatski. Vrijednosti izvan raspona se ograničavaju, nepoznati žanrovi se odbacuju; vlastiti žanrovi se ne dijele.
- **Podesivo stišavanje pri automatskom zaustavljanju** (15 s prema zadanim postavkama, 1 min, 5 min, 10 min): glasnoća se postupno smanjuje u posljednjim sekundama mjerača vremena, provjereno u stvarnom vremenu u testovima.
- **Komplet (Kit)**: Transparentnost i kopija `.fff.json` (`core, label, bundle, qr`).
- **Jezici i prijevodi**: Novi tekstovi su na 8 jezika aplikacije (RO, EN, FR, IT, ES, PT, DE, HU). Prijevodi na FR/IT/ES/PT/DE/HU su automatski i **nisu ih provjerili izvorni govornici**; dijalog kompleta ima 8 jezika.

## Korisnički vodič

1. Odaberite jezik gumbima EN / RO / FR / IT / ES / PT / DE / HU.
2. Odaberite žanr (ili „Stvori vlastiti žanr“, podesite ga i pritisnite „Spremi“).
3. Postavite Seed (ili 🎲 Nasumično), Tempo i Trajanje.
4. Po želji: uključite „Valove opuštanja“, „Ljudski glas“ ili gong/školjku.
5. Pritisnite ▶ Play; razmaknica pokreće/zaustavlja reprodukciju (kada fokus nije na polju ili gumbu).
6. U fraktalnom vizualizatoru: `+` / `=` povećava, `-` / `_` smanjuje, `0` vraća na početno, Esc zatvara.
7. Pod „Izvoz“ odaberite trajanje i format (WAV ili FLAC) i pritisnite „Izvezi zvuk“.
8. Za čuvanje konfiguracije: „Izvezi postavke (JSON)“ i kasnije „Uvezi postavke“; jednako tako „Izvezi moje žanrove“ / „Uvezi žanrove“.
9. „Generiraj omot“ stvara omot, zatim „Izvezi PNG“ (ili WebP/JPEG). „Snimi video“ snima u stvarnom vremenu (isječak od 20 minuta traje 20 minuta).

## Privatnost i mreža

- Komplet „bez granica“ (borderless) (`fff-kit`, moduli `core, label, bundle, qr`) zalijepljen je u `index.html`: ne šalje nikakve mrežne zahtjeve. Dijalog „Transparentnost“ (klik na verziju) prikazuje deklariranu mrežu (0 vanjskih zahtjeva), ključeve `localStorage`, SHA-256 datoteke i nudi sigurnosnu kopiju `.fff.json` (neobvezno šifriranu lozinkom, AES-GCM). QR kodovi se generiraju i čitaju lokalno; čitanje se obavlja samo iz slike koju odabere korisnik, bez kamere.

- Aplikacija ne koristi `localStorage`, `sessionStorage` ni IndexedDB: ništa se ne zadržava između sesija; spremate samo putem izvezenih datoteka.
- Ne šalje mrežne zahtjeve (nema `fetch`, CDN-ova ni vanjskih skripti); stranica ima restriktivnu CSP politiku (`default-src 'none'`, skripta dopuštena samo putem `sha256` sažetka, bez `'unsafe-inline'` za skripte; ugrađeni stil, slike i zvuk samo `data:`/`blob:`). Sadrži samo poveznice, koje se otvaraju klikom, na trom.tf, Buy Me a Coffee.

## Upozorenje

Informativni/iskustveni sadržaj. Sloj „Valovi opuštanja“ (čisti, binauralni, izokronični tonovi) nudi se samo za opuštanje, nije medicinski tretman i ne zamjenjuje liječnički savjet; znanstveni dokazi o učincima binauralnih/izokroničnih ritmova su ograničeni. Ne preporučuje se kod epilepsije, drugog neurološkog stanja ili trudnoće bez odobrenja liječnika; ne slušajte tijekom vožnje; prekinite ako osjetite nelagodu; koristite nisku glasnoću. Upozorenje se pojavljuje u aplikaciji (ploča „Valovi opuštanja“) i u podnožju stranice.

## Lokalno pokretanje / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; radi potpuno bez interneta.

## Licenca

MIT — pogledajte datoteku LICENSE

Izvezeni radovi (zvuk, MIDI) objavljeni su pod CC0 1.0: koristite ih slobodno, uključujući komercijalno, bez navođenja autora. Licenca MIT obuhvaća samo kod aplikacije.

## Revizija

2026-10-10: provjereno je da kod ne sadrži `fetch`, XHR, WebSocket ni vanjske resurse (0 mrežnih zahtjeva u pregledniku) i da se ne koristi lokalna pohrana. Stranica nema CSP politiku (meta). Ispravljeno: pristupačni nazivi za prekidače/birače, kontrast, napomena s upozorenjem u podnožju.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Ručno odabrani tonalitet i ponovljivo dijeljenje (2.1.0)

**Tonalitet (tonika):** birač u ploči „Skladba“: „Automatski (iz seeda)“ (zadano, kao prije) ili jedna od 12 tonika (C … B). Ista skladba (seed, žanr, tempo) **transponira se** u odabrani tonalitet; ritam, melodija i ostatak skladbe ostaju identični. Kontrola **Stil** i dalje je odabir/uređivanje žanra (ljestvica, progresija, mjera, tempo, teksture). **Ponovljivo dijeljenje:** seed i kratki kod `BM1-…` (ista skladba bilo gdje) već su postojali; ručno odabrani tonalitet ulazi u poveznicu `#bm1;…;k=…`, QR, spremljene sesije i JSON postavke (`rootPc`), ali **ne** u kratki kod BM1 (koji ostaje prazan dok tonalitet nije „Automatski“). Izvoz zvuka (WAV/FLAC) i MIDI-ja već je postojao i koristi odabrani tonalitet.

## Vidi također: srodne aplikacije (nisu spojene)

Ove se aplikacije preklapaju u svrsi (miran zvuk za opuštanje i spavanje), ali rade drukčije i **nisu spojene**. **BorderlessMelodies** je skladatelj izvorne glazbe po žanru i seedu (s izvozom WAV/FLAC/MIDI i kodovima za dijeljenje), s neobveznim slojevima za opuštanje. Vidi također: [ASMR](https://chiuta.github.io/ASMR/) — miks zvučnih pejzaža i taktilnih okidača (ASMR), s vremenski određenim scenama i mjeračem vremena za spavanje; [CalmWaves](https://chiuta.github.io/CalmWaves/) — generativna ambijentalna skladba (namjera, tonska paleta, gustoća) s kodom varijante, sintetiziranim glasom i vizualizacijama; [Aurora](https://chiuta.github.io/Aurora/) — tonovi čakri, binauralni ritmovi i vodič za disanje za meditaciju. Birajte prema potrebi: zvučni pejzaži i okidači = ASMR; generirana ambijentalna skladba = CalmWaves; glazba po žanru/seedu = BorderlessMelodies; meditacija čakri = Aurora.

## Povijest / Popis promjena
- **2.1.0 — 2026-10-27:** birač ručno odabranog tonaliteta (tonike), prenosi se u poveznici/QR-u/sesijama/JSON postavkama; napomena „vidi također“ (ASMR, CalmWaves, Aurora), bez spajanja; retci Status/Izvan mreže; CHANGELOG.md (prethodna: v2.0.0).

- 1.2.8 — 2026-10-23: Ključevi pohrane sada nose prefiks aplikacije (`borderlessmelodies.sessions`); postojeći podaci (spremljene sesije) automatski se migriraju pri pokretanju, a stare kopije `.fff.json` i dalje se mogu uvesti. fff-kit 1.2.0: ispravljena pohrana bez prefiksa
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dodirne površine i najmanja veličina teksta
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga
- 1.2.4 — 2026-10-22: blokirajući dijalozi `alert()`/`confirm()` (brisanje žanra, pogreške pri uvozu postavki i paketa žanrova, upozorenje o videu u tijeku) zamijenjeni su prevedenim ugrađenim obavijestima i ugrađenom potvrdom; najmanja veličina teksta 12 px i dodirne površine ≥ 24 px na mobilnim uređajima.
- 1.2.3 — 2026-10-22: Oznake opcija u uređivaču žanrova i u izvozu (valni oblici, uzorci basa i arpeggia, teksture, ljestvice, progresije, format zvuka) sada su prevedene na svih 8 jezika i ažuriraju se pri promjeni jezika.
- 1.2.2 — 2026-10-22: Oznake za čitače zaslona (zatvori, izlaz, reprodukcija/pauza, mini player, zumiranje, spremljene sesije, format omota i videa, stop, podrška, 2D/3D) sada su prevedene i ažuriraju se pri promjeni jezika.
- 1.2.1 — 2026-10-22: **ispravak**: medicinska izjava o odricanju, opis alata vizualizatora preko cijelog zaslona i ARIA oznaka gornje trake sada su prevedeni na svih osam jezika.
- 1.1.0 — 2026-10-14: spremljene sesije, QR/poveznica za sesiju, podesivo stišavanje, komplet „bez granica“ (borderless). Testovi: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji
- **1.0.3 — 11. listopada 2026.:** automatska svijetla tema (`prefers-color-scheme: light`; tamna tema ostaje zadana) i stilska tablica za ispis; provjereno u Chromiumu sa svijetlom i tamnom shemom (axe 0 povreda pri 1280×800 i 360×740) i sa stvarnom reprodukcijom (nakon Play stanje postaje „Playing“, audio kontekst se pokreće na korisnikovu gestu).
- **1.0.2 — 11. listopada 2026.:** automatsko zaustavljanje (spavanje) sa stišavanjem od 15 s, uključeno u izvezene/uvezene postavke (nepoznate vrijednosti se pri uvozu zanemaruju); oznake Solfeggio frekvencija sada se prikazuju na jeziku sučelja (prije su se u FR/IT/ES/PT/DE pojavljivale na engleskom); CSP sa `sha256` sažetkom za skriptu (bez `'unsafe-inline'` u `script-src`); novi tekstovi su na 7 jezika; testirano s aktivnim CSP-om (0 pogrešaka) i axe-core 0 povreda pri 1280×800 i 360×740.

- **1.0.1 — 11. listopada 2026.:** izvoz zvuka je ponovljiviji: šum, jeka, gong i školjka pri izvozu koriste pseudoslučajni generator izveden iz seeda (prije su koristili `Math.random`). Preostalo ograničenje: dva izvoza s istim postavkama i dalje se razlikuju za ±1 LSB u ~0,05% uzoraka (izmjereno na 1 min zvuka), pa nisu identični bit po bit, zbog aritmetike s pomičnim zarezom audio mehanizma preglednika.
- Ispod „Solfeggio“ frekvencija pojavila se napomena na 7 jezika: oznake (oslobađanje, regeneracija, harmonija…) tradicionalne su/ezoterične pripisane vrijednosti, bez znanstvenih dokaza; jednako tako nazivi moždanih valova su okvirni.
- Sigurnost/pristupačnost: dodan je CSP meta (`default-src 'none'`), orijentiri `region` za gornju traku i mini player; axe-core 0 povreda pri 1280×800 i 360×740. Format datoteke postavki (JSON) ostaje `version: 1.0` radi kompatibilnosti pri uvozu.
