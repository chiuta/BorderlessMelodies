# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit · **Oflayn:** tam

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Brauzerde algoritmik olaraq yaratılğan, rahatlanuv içün ihtiyariy ton qatlamlarını ("Relaxation waves") teklif etken orijinal musiqi yaratıcısı.

**Canlı:** https://chiuta.github.io/BorderlessMelodies/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

Borderless Melodies, musiqini Web Audio vasıtasınen real vaqıtta sintezleyip beren bir HTML dosyesidir: ne ornek, ne de yazma yoq, sadece proseduralıy sintez bar. Bir janr, bir seed ve bir devamlılıq saylaysıñız; ilova melodiyanı, eşlikni ve basnı bestelep bere, siz olarnı tıñlap yaki ihraç ete bilesiñiz.

## İmkânlar

- Cedvelden janr saylav ve öz janrlarıñız içün bir redaktor ("Create custom genre": gamma, akkordlar sırası, ölçü 4/4, 3/4, 5/4, 7/4, tempo, esas melodiya, pad/akkordlar, bas, doku, filtr, reverb, kelişken sazlamalar); janrlar "My Genres"ge saqlana ve ihraç/ithal etilebilir (JSON).
- Bestelev: Seed ("Randomize" ile), Tempo, "Variety & arc", Devamlılıq (2, 5, 10, 20 daq yaki daimiy tekrar), "Regenerate".
- "Relaxation waves": Pure tone, Binaural yaki Isochronic rejimlerinde yardımcı qatlam; taşıyıcı çeşitlik, urğu çeşitligi ve qarışım bar. İlova olarnıñ yalıñız rahatlanuv içün teklif etilgenini, tibbiy davalanuv olmağanını bildire ve ihtarlarnı (epilepsiya, hamilelik, araba sürüv) ihtiva ete.
- "Human voice": formantlar vasıtasınen sintezlengen, sözsiz ses qatlamı; birçoq şahıs (çocuq, genç, büyük, qart, ahenkli robot).
- "Gong & conch": sintezlengen gong ve deñiz qabuq borusı; qolnen yaki başta/soñda özbaşına çalına bile.
- **Özbaşına toqtav (uyqu):** Play'den soñ 15, 30, 45, 60 yaki 90 daqiqadan soñ ses 15 saniyede aşağı tüşe ve çalmaq toqtay (pauzada sayğıç devam ete; Stop onı ilğa ete); qıymet JSON sazlamalarnıñ ihraç/ithalına kire (`sleepMin`).
- Play/Stop ile çalmaq, ses ve tam ekran fraktal körsetici (2D/3D).
- WAV yaki FLAC ses ihracı (1-20 daq), sazlamalarnıñ ihraç/ithalı (JSON), seedge bağlı yaratıcı qapaq (PNG/WebP/JPEG), körseticiniñ WebM video ihracı.
- 8 tilde arayüz: EN, RO, FR, IT, ES, PT, DE, HU.

## Yañılıqlar (v1.1.0)

- **Saqlanğan seanslar**: janr, seed, tempo, devamlılıq, sayğıç ve sönüv devamlılığı bir ad altında saqlana (en çoq 30; aynı ad, büyük/kiçik arifke baqmadan, üstüne yazıla). Cedveldeñ yüklenip silinebile; yerli saqlana ve `.fff.json` nusqasına kire. `localStorage`deki bozuq veriler hatasız boş cedvel bere.
- **QR kod / bağlantı**: ağımdaki seans QR kodğa (ve `#…` ile bağlantığa) aylana; başqa bir nusha onı resimden, yapıştırılğan metinden yaki bağlantıdan oquy ala. Açılğan bağlantı sesni **özbaşına başlatmay**. Aralıqtan çıqqan qıymetler sıñırlana, belgisiz janrlar red etile; şahsiy janrlar paylaşılmay.
- **Özbaşına toqtavda sazlanuvcı sönüv** (kelişken 15 san, 1 daq, 5 daq, 10 daq): ses sayğıçnıñ soñki saniyelerinde yavaş-yavaş aşağı tüşe, testlerde real vaqıtta tasdıqlanğan.
- **Kit**: Şeffaflıq ve `.fff.json` nusqası (`core, label, bundle, qr`).
- **Tiller ve tercimeler**: Yañı metinler ilovanıñ 8 tilindedir (RO, EN, FR, IT, ES, PT, DE, HU). FR/IT/ES/PT/DE/HU tercimeleri avtomatikdir ve **ana tilni bilgenler tarafından tekşerilmegen**; kit diyalogı 8 tillidir.

## Qullanıcı qılavuzı

1. Tilni EN / RO / FR / IT / ES / PT / DE / HU tüymeleri ile saylañız.
2. Bir janr saylañız (yaki "Create custom genre", sazlañız ve "Save"ge basıñız).
3. Seed (yaki 🎲 Randomize), Tempo ve Devamlılıqnı qoyuñız.
4. İhtiyariy: "Relaxation waves", "Human voice" yaki gong/deñiz qabuq borusını açıñız.
5. ▶ Play'ge basıñız; Boşluq tuşı çalmaqnı başlata/toqtata (fokus bir sahada yaki tüymede olmağanda).
6. Fraktal körseticide: `+` / `=` yaqınlaştıra, `-` / `_` uzaqlaştıra, `0` sıfırlay, Esc yapa.
7. "Export" altında devamlılıqnı ve formatnı (WAV yaki FLAC) saylañız ve "Export audio"ğa basıñız.
8. Sazlamanı saqlamaq içün: "Export settings (JSON)" ve soñra "Import settings"; keyfiyetinde "Export my genres" / "Import genres".
9. "Generate cover" qapaqnı yarata, soñra "Export PNG" (yaki WebP/JPEG). "Record video" real vaqıtta yaza (20 daqiqalıq klip 20 daqiqa ala).

## Mahremiyet ve ağ

- "Borderless" kit (`fff-kit`, `core, label, bundle, qr` modülleri) `index.html`ge yapıştırılğan: hiç bir ağ talebi yapmay. "Transparency" diyalogı (versiyağa basıñız) bildirilgen ağnı (0 haricî talep), `localStorage` açarlarını, dosyeniñ SHA-256 qıymetini köstere ve `.fff.json` yedek nusqasını teklif ete (ihtiyariy olaraq parola ile şifrelengen, AES-GCM). QR kodlar yerli yaratıla ve oqula; oquv yalıñız qullanıcı saylağan resimden yapıla, kamerasız.

- İlova `localStorage`, `sessionStorage` yaki IndexedDB qullanmay: seanslar arasında hiç bir şey qalmay; yalıñız ihraç etilgen dosyelerinen saqlaysıñız.
- Hiç bir ağ talebi yapmay (`fetch`, CDN yaki haricî skript yoq); sayfada kesin CSP siyaseti bar (`default-src 'none'`, skript yalıñız `sha256` haşı ile ruhsatlı, skriptler içün `'unsafe-inline'` yoq; inline stil, resimler ve ses yalıñız `data:`/`blob:`). Yalıñız basqanda açılğan trom.tf, Buy Me a Coffee bağlantılarını ihtiva ete.

## İhtar

Malümat/tecribe mahiyetli munderice. "Relaxation waves" qatlamı (sade, binaural, isochronic tonlar) yalıñız rahatlanuv içün teklif etile, tibbiy davalanuv degil ve tibbiy tavsiyeniñ yerini tutmay; binaural/isochronic ritmlerniñ tesiri aqqında ilmiy deliller sınırlıdır. Epilepsiya, başqa nevrologik hal yaki hamilelik olğanda doktornıñ ruhsatısız tavsiye etilmey; araba sürgende tıñlamañız; rahatsızlıq his etseñiz toqtatıñız; aşağı ses qullanıñız. İhtar ilovada ("Relaxation waves" paneli) ve sayfanıñ aşağısında körüne.

## Yerli / oflayn çalıştırmaq

`index.html` dosyesini yükleñiz ve brauzerde açıñız; internetsiz tamamen çalışa.

## Litsenziya

MIT — LICENSE dosyesine baqıñız

İhraç etilgen parçalar (ses, MIDI) CC0 1.0 altında yayınlanğan: olarnı serbestçe, ticaret içün de, atıfsız qullanıñız. MIT litsenziyası yalıñız ilova kodunı qapsay.

## Tekşerüv

2026-10-10: kodda `fetch`, XHR, WebSocket yaki haricî resurslar yoqluğı (brauzerde 0 ağ talebi) ve yerli saqlav qullanılmağanı tekşerildi. Sayfada CSP siyaseti (meta) yoq. Tüzetilgenler: aç-qapa/saylağıçlar içün erişilir adlar, kontrast, aşağıda ihtar notası.

## Muellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

## Qol ile saylanğan açar ve tekrarlanuvcı paylaşuv (2.1.0)

**Açar (tonika):** "Composition" panelinde saylağıç: "Automatic (from the seed)" (kelişken, evelkisi kibi) yaki 12 tonikadan biri (C … B). Aynı parça (seed, janr, tempo) saylanğan açarğa **köçürile**; ritm, melodiya ve bestelevniñ qalğanı aynı qala. **Style** idaresi janrnıñ saylavı/redaktesi olaraq qala (gamma, akkordlar sırası, ölçü, tempo, dokular). **Tekrarlanuvcı paylaşuv:** seed ve `BM1-…` qısqa kodu (aynı parça her yerde) evelden bar edi; qol ile saylanğan açar `#bm1;…;k=…` bağlantığa, QR'ge, saqlanğan seanslarğa ve JSON sazlamalarğa (`rootPc`) kire, amma BM1 qısqa koduna **kirmey** (açar "Automatic" olmağan müddette ol boş qala). Ses (WAV/FLAC) ve MIDI ihracı evelden bar edi ve saylanğan açarnı qullana.

## Baqıñız da: alâqalı ilovalar (birleştirilmegen)

Bu ilovalarnıñ maqsadı bir-birine beñzey (rahatlanuv ve uyqu içün sakin ses), amma başqa türlü çalışalar ve **birleştirilmegen**. **BorderlessMelodies** janr ve seed boyunca orijinal musiqi bestecisidir (WAV/FLAC/MIDI ihracı ve paylaşıla bilgen kodlar ile), ihtiyariy rahatlanuv qatlamları ile. Baqıñız da: [ASMR](https://chiuta.github.io/ASMR/) — ses manzaraları ve tutunuv tetikleyicileri (ASMR) qarıştırıcısı, vaqıtlı sahnalar ve uyqu sayğıçı ile; [CalmWaves](https://chiuta.github.io/CalmWaves/) — variant kodu, sintezlengen ses ve körsetüvler ile yaratıcı ambient bestelev (niyet, ton paleti, yoğunluq); [Aurora](https://chiuta.github.io/Aurora/) — meditatsiya içün çakra tonları, binaural urğular ve nefes qılavuzı. İhtiyaçqa köre saylañız: ses manzaraları ve tetikleyiciler = ASMR; yaratılğan ambient parça = CalmWaves; janr/seed boyunca musiqi = BorderlessMelodies; çakra meditatsiyası = Aurora.

## Tarih / Deñişiklikler jurnalı
- **2.1.0 — 2026-10-27:** qol ile açar (tonika) saylağıçı, bağlantı/QR/seanslar/JSON sazlamalarında taşıla; "baqıñız da" notası (ASMR, CalmWaves, Aurora), birleştirmesiz; Vaziyet/Oflayn satırları; CHANGELOG.md (evelki: v2.0.0).

- 1.2.8 — 2026-10-23: Saqlav açarları endi ilova ön ekini taşıy (`borderlessmelodies.sessions`); bar olğan veriler (saqlanğan seanslar) başlanğıçta özbaşına köçüriley, eski `.fff.json` nusqaları ise yine de ithal etile bile. fff-kit 1.2.0: ön eksiz saqlav tüzetildi
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: tutunuv maqsatları ve eñ kiçik metin ölçüsi
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 tekrar, clickjacking'ge qarşı qorçalav
- 1.2.4 — 2026-10-22: blokirleyici `alert()`/`confirm()` diyaloglar (janr silüvi, sazlama ve janr paketi ithal hataları, devam etken video ihtarı) tercime etilgen inline bildirimler ve inline tasdıq ile deñiştirildi; mobilde eñ kiçik metin ölçüsi 12 px ve tutunuv maqsatları ≥ 24 px.
- 1.2.3 — 2026-10-22: Janr redaktorındaki ve ihraçtaki variant etiketleri (dalğa şekilleri, bas ve arpedjio nümuneleri, dokular, gammalar, akkordlar sıraları, ses formatı) endi 8 tilniñ barısına tercime etildi ve til deñişkende yañarta.
- 1.2.2 — 2026-10-22: Ekran oquvcı etiketleri (yap, çıq, çal/pauza, mini oynatıcı, yaqınlaştırma, saqlanğan seanslar, qapaq ve video formatı, toqta, destek, 2D/3D) endi tercime etildi ve til deñişkende yañarta.
- 1.2.1 — 2026-10-22: **tüzetüv**: tibbiy ihtar, tam ekran körsetici ipucı ve üst çubuq ARIA etiketi endi sekiz tilniñ barısına tercime etildi.
- 1.1.0 — 2026-10-14: saqlanğan seanslar, seans içün QR/bağlantı, sazlanuvcı sönüv, "borderless" kit. Testler: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** versiya ve soñki yañartma tarihi ilovada körsetile
- **1.0.3 — 2026 senesi oktyabrniñ 11-i:** özbaşına açıq tema (`prefers-color-scheme: light`; qara tema kelişken olaraq qala) ve basma stil cedveli; Chromium'da açıq ve qara şemalar ile (1280×800 ve 360×740'ta axe 0 ihlal) ve aqiqiy çalmaq ile tekşerildi (Play'den soñ vaziyet "Playing" ola, ses bağlamı qullanıcı jestinde başlay).
- **1.0.2 — 2026 senesi oktyabrniñ 11-i:** 15 san sönüvli özbaşına toqtav (uyqu), ihraç/ithal etilgen sazlamalarğa kire (ithalda belgisiz qıymetler terk etile); Solfeggio çeşitlik etiketleri endi arayüz tilinde kösterile (evelden FR/IT/ES/PT/DE'de İngilizce körüne edi); skript içün `sha256` haşlı CSP (`script-src`te `'unsafe-inline'` yoq); yañı metinler 7 tilde; CSP açıq ikende (0 hata) ve axe-core ile 1280×800 ve 360×740'ta 0 ihlal ile sınalğan.

- **1.0.1 — 2026 senesi oktyabrniñ 11-i:** ses ihracı daha tekrarlanuvcı: gürültü, reverb, gong ve deñiz qabuq borusı ihraçta seedden çıqarılğan psevdo-tesadüfiy yaratıcını qullana (evel `Math.random` qullana edi). Qalğan sıñır: aynı sazlamalar ile eki ihraç nümunelerniñ ~%0,05'inde ±1 LSB ayırıla (1 daq ses üzerinde ölçülgen), yani brauzerniñ ses motorınıñ kesirli sayı aritmetikası sebebinden bit-bit aynı degil.
- "Solfeggio" çeşitlikleriniñ altında 7 tilde not peyda oldı: etiketler (bırakuv, yañılanuv, ahenk…) añanevi/ezoterik atfetmelerdir, ilmiy delili yoq; beyin dalğalarınıñ adları da körsetici mahiyettedir.
- Emniyet/erişilirlik: CSP meta ilâve etildi (`default-src 'none'`), üst çubuq ve mini oynatıcı içün `region` işaretleri; axe-core 1280×800 ve 360×740'ta 0 ihlal. Sazlama dosyesiniñ formatı (JSON) ithal uyğunlığı içün `version: 1.0` olaraq qala.
