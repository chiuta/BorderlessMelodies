# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Tarayıcıda algoritmik olarak üretilen, rahatlama için isteğe bağlı ton katmanları ("Relaxation waves") sunan özgün bir müzik üreticisi.

**Canlı:** https://chiuta.github.io/BorderlessMelodies/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Borderless Melodies, müziği Web Audio üzerinden gerçek zamanlı olarak sentezleyen tek bir HTML dosyasıdır: örnek veya kayıt yoktur, yalnızca prosedürel sentez vardır. Bir tür, bir tohum (seed) ve bir süre seçersiniz; uygulama melodiyi, eşlik ve bası besteler, siz de bunları dinleyebilir veya dışa aktarabilirsiniz.

## Özellikler

- Bir listeden tür seçimi ve kendi türleriniz için bir düzenleyici ("Create custom genre": gam, akor dizisi, ölçü 4/4, 3/4, 5/4, 7/4, tempo, ana melodi, pad/akorlar, bas, doku, filtre, yankı, gelişmiş seçenekler); türler "My Genres" içine kaydedilir ve dışa/içe aktarılabilir (JSON).
- Besteleme: Seed ("Randomize" ile), Tempo, "Variety & arc", Süre (2, 5, 10, 20 dk veya sürekli döngü), "Regenerate".
- "Relaxation waves": Saf ton, Binaural veya Isochronic kiplerinde yardımcı bir katman; taşıyıcı frekans, vuru frekansı ve karışım ayarlıdır. Uygulama, bunların yalnızca rahatlama için sunulduğunu, tıbbi tedavi olmadığını belirtir ve uyarılar içerir (epilepsi, hamilelik, araç kullanma).
- "Human voice": formantlarla sentezlenmiş, sözsüz bir ses katmanı; çeşitli karakterler (çocuk, genç, yetişkin, yaşlı, melodik robotik).
- "Gong & conch": sentezlenmiş bir gong ve deniz kabuğu borusu; elle veya başlangıçta/sonda otomatik olarak çalınabilir.
- **Otomatik durdurma (uyku):** Play'den 15, 30, 45, 60 veya 90 dakika sonra ses 15 saniyede kısılır ve çalma durur (duraklatıldığında geri sayım devam eder; Stop iptal eder); değer JSON ayarlarının dışa/içe aktarımına dahildir (`sleepMin`).
- Play/Stop ile çalma, ses düzeyi ve tam ekran fraktal görselleştirici (2D/3D).
- WAV veya FLAC ses dışa aktarımı (1-20 dk), ayarların dışa/içe aktarımı (JSON), tohuma bağlı üretken bir kapak (PNG/WebP/JPEG), görselleştiricinin WebM video dışa aktarımı.
- 8 dilde arayüz: EN, RO, FR, IT, ES, PT, DE, HU.

## Yenilikler (v1.1.0)

- **Kayıtlı oturumlar**: tür, tohum, tempo, süre, zamanlayıcı ve solma süresi bir ad altında saklanır (en fazla 30; büyük/küçük harf duyarsız aynı ad üzerine yazar). Listeden yüklenir ve silinir; yerel olarak saklanır ve `.fff.json` kopyasına dahil edilir. `localStorage` içindeki bozuk veriler hata vermeden boş bir liste sonucu verir.
- **QR kodu / bağlantı**: geçerli oturum bir QR koduna (ve `#…` içeren bir bağlantıya) dönüşür; başka bir örnek bunu bir görselden, yapıştırılmış metinden veya bağlantıdan okuyabilir. Açılan bir bağlantı sesi **otomatik olarak başlatmaz**. Aralık dışı değerler sınırlandırılır, bilinmeyen türler reddedilir; özel türler paylaşılmaz.
- **Otomatik durdurmada yapılandırılabilir solma** (varsayılan 15 sn, 1 dk, 5 dk, 10 dk): ses, zamanlayıcının son saniyelerinde kademeli olarak azalır; testlerde gerçek zamanlı olarak doğrulanmıştır.
- **Kit**: Şeffaflık ve `.fff.json` kopyası (`core, label, bundle, qr`).
- **Diller ve çeviriler**: Yeni metinler uygulamanın 8 dilindedir (RO, EN, FR, IT, ES, PT, DE, HU). FR/IT/ES/PT/DE/HU çevirileri otomatiktir ve **ana dil konuşurlarınca doğrulanmamıştır**; kit iletişim kutusu 8 dillidir.

## Kullanım kılavuzu

1. Dili EN / RO / FR / IT / ES / PT / DE / HU düğmeleriyle seçin.
2. Bir tür seçin (veya "Create custom genre" ile yapılandırıp "Save"e basın).
3. Seed (veya 🎲 Randomize), Tempo ve Süreyi ayarlayın.
4. İsteğe bağlı: "Relaxation waves", "Human voice" veya gong/deniz kabuğu borusunu etkinleştirin.
5. ▶ Play'e basın; Boşluk tuşu çalmayı başlatır/durdurur (odak bir alanda veya düğmede değilken).
6. Fraktal görselleştiricide: `+` / `=` yakınlaştırır, `-` / `_` uzaklaştırır, `0` sıfırlar, Esc kapatır.
7. "Export" altında süreyi ve biçimi (WAV veya FLAC) seçip "Export audio"ya basın.
8. Yapılandırmayı saklamak için: "Export settings (JSON)" ve daha sonra "Import settings"; aynı şekilde "Export my genres" / "Import genres".
9. "Generate cover" kapağı oluşturur, ardından "Export PNG" (veya WebP/JPEG). "Record video" gerçek zamanlı kayıt yapar (20 dakikalık bir klip 20 dakika sürer).

## Gizlilik ve ağ

- "Borderless" kiti (`fff-kit`, `core, label, bundle, qr` modülleri) `index.html` içine yapıştırılmıştır: hiçbir ağ isteği yapmaz. "Transparency" iletişim kutusu (sürüme tıklayın) bildirilen ağı (0 harici istek), `localStorage` anahtarlarını, dosyanın SHA-256 değerini gösterir ve bir `.fff.json` yedek kopyası sunar (isteğe bağlı olarak bir parolayla şifrelenir, AES-GCM). QR kodları yerel olarak üretilir ve okunur; okuma yalnızca kullanıcının seçtiği bir görselden yapılır, kamera kullanılmaz.

- Uygulama `localStorage`, `sessionStorage` veya IndexedDB kullanmaz: oturumlar arasında hiçbir şey tutulmaz; yalnızca dışa aktarılan dosyalarla kaydedersiniz.
- Hiçbir ağ isteği yapmaz (`fetch`, CDN veya harici betik yoktur); sayfada kısıtlayıcı bir CSP ilkesi vardır (`default-src 'none'`, betik yalnızca bir `sha256` özetiyle izinlidir, betikler için `'unsafe-inline'` yoktur; satır içi stil, görseller ve ses yalnızca `data:`/`blob:`). Yalnızca tıklamayla açılan trom.tf, Buy Me a Coffee bağlantılarını içerir.

## Uyarı

Bilgilendirme/deneyim amaçlı içerik. "Relaxation waves" katmanı (saf, binaural, isochronic tonlar) yalnızca rahatlama için sunulur, tıbbi tedavi değildir ve tıbbi tavsiyenin yerini tutmaz; binaural/isochronic ritimlerin etkilerine dair bilimsel kanıtlar sınırlıdır. Epilepsi, başka bir nörolojik durum veya hamilelik halinde doktor onayı olmadan önerilmez; araç kullanırken dinlemeyin; rahatsızlık hissederseniz durdurun; düşük ses düzeyi kullanın. Uyarı uygulamada ("Relaxation waves" paneli) ve sayfa altbilgisinde görünür.

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirip tarayıcıda açın; internet olmadan tamamen çalışır.

## Lisans

MIT — LICENSE dosyasına bakın

Dışa aktarılan parçalar (ses, MIDI) CC0 1.0 altında yayımlanmıştır: ticari amaçlar dahil özgürce, atıf yapmadan kullanın. MIT lisansı yalnızca uygulama kodunu kapsar.

## Denetim

2026-10-10: kodda `fetch`, XHR, WebSocket veya harici kaynak bulunmadığı (tarayıcıda 0 ağ isteği) ve yerel depolama kullanılmadığı doğrulandı. Sayfada CSP ilkesi (meta) yok. Düzeltilenler: anahtarlar/seçiciler için erişilebilir adlar, kontrast, altbilgide uyarı notu.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Elle seçilen anahtar ve yeniden üretilebilir paylaşım (2.1.0)

**Anahtar (tonik):** "Composition" panelinde bir seçici: "Automatic (from the seed)" (varsayılan, eskisi gibi) veya 12 tonikten biri (C … B). Aynı parça (seed, tür, tempo) seçilen anahtara **aktarılır**; ritim, melodi ve bestenin geri kalanı aynı kalır. **Style** denetimi türün seçimi/düzenlenmesi olarak kalır (gam, akor dizisi, ölçü, tempo, dokular). **Yeniden üretilebilir paylaşım:** seed ve `BM1-…` kısa kodu (aynı parça her yerde) zaten vardı; elle seçilen anahtar `#bm1;…;k=…` bağlantısına, QR'ye, kayıtlı oturumlara ve JSON ayarlarına (`rootPc`) girer, ancak BM1 kısa koduna **girmez** (anahtar "Automatic" olmadığı sürece kod boş kalır). Ses (WAV/FLAC) ve MIDI dışa aktarımı zaten vardı ve seçilen anahtarı kullanır.

## Ayrıca bkz.: ilgili uygulamalar (birleştirilmemiş)

Bu uygulamaların amacı örtüşür (rahatlama ve uyku için sakin ses) ancak farklı çalışırlar ve **birleştirilmemiştir**. **BorderlessMelodies**, tür ve seed'e göre özgün müzik bestecisidir (WAV/FLAC/MIDI dışa aktarımı ve paylaşılabilir kodlarla), isteğe bağlı rahatlama katmanları vardır. Ayrıca bkz.: [ASMR](https://chiuta.github.io/ASMR/) — ses manzaraları ve dokunma tetikleyicileri (ASMR) karıştırıcısı, zamanlı sahneler ve uyku zamanlayıcısıyla; [CalmWaves](https://chiuta.github.io/CalmWaves/) — bir varyant kodu, sentezlenmiş ses ve görselleştirmelerle üretken ambiyans bestesi (niyet, tonal palet, yoğunluk); [Aurora](https://chiuta.github.io/Aurora/) — meditasyon için çakra tonları, binaural vuruşlar ve nefes rehberi. İhtiyaca göre seçin: ses manzaraları ve tetikleyiciler = ASMR; üretilmiş bir ambiyans parçası = CalmWaves; tür/seed'e göre müzik = BorderlessMelodies; çakra meditasyonu = Aurora.

## Geçmiş / Değişiklik günlüğü
- **2.1.0 — 2026-10-27:** elle anahtar (tonik) seçici, bağlantı/QR/oturumlar/JSON ayarlarında taşınır; "ayrıca bkz." notu (ASMR, CalmWaves, Aurora), birleştirme yok; Durum/Çevrimdışı satırları; CHANGELOG.md (önceki: v2.0.0).

- 1.2.8 — 2026-10-23: Depolama anahtarları artık uygulama önekini taşır (`borderlessmelodies.sessions`); mevcut veriler (kayıtlı oturumlar) başlangıçta otomatik olarak taşınır ve eski `.fff.json` kopyaları hâlâ içe aktarılabilir. fff-kit 1.2.0: önek olmayan depolama düzeltildi
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama hırsızlığı (clickjacking) koruması
- 1.2.4 — 2026-10-22: engelleyici `alert()`/`confirm()` iletişim kutuları (tür silme, ayar ve tür paketi içe aktarma hataları, devam eden video uyarısı) çevrilmiş satır içi bildirimler ve satır içi bir onayla değiştirildi; mobilde asgari metin boyutu 12 px ve dokunma hedefleri ≥ 24 px.
- 1.2.3 — 2026-10-22: Tür düzenleyicisindeki ve dışa aktarımdaki seçenek etiketleri (dalga biçimleri, bas ve arpej kalıpları, dokular, gamlar, akor dizileri, ses biçimi) artık 8 dilin tamamına çevrilmiştir ve dil değiştiğinde güncellenir.
- 1.2.2 — 2026-10-22: Ekran okuyucu etiketleri (kapat, çık, oynat/duraklat, mini oynatıcı, yakınlaştırma, kayıtlı oturumlar, kapak ve video biçimi, durdur, destek, 2D/3D) artık çevrilmiştir ve dil değiştiğinde güncellenir.
- 1.2.1 — 2026-10-22: **düzeltme**: tıbbi uyarı, tam ekran görselleştirici ipucu ve üst çubuk ARIA etiketi artık sekiz dilin tamamına çevrilmiştir.
- 1.1.0 — 2026-10-14: kayıtlı oturumlar, oturum için QR/bağlantı, yapılandırılabilir solma, "borderless" kiti. Testler: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** sürüm ve son güncelleme tarihi uygulamada gösterilir
- **1.0.3 — 11 Ekim 2026:** otomatik açık tema (`prefers-color-scheme: light`; koyu tema varsayılan olarak kalır) ve bir yazdırma stil sayfası; Chromium'da açık ve koyu şemalarla (1280×800 ve 360×740'ta axe 0 ihlal) ve gerçek çalmayla doğrulandı (Play'den sonra durum "Playing" olur, ses bağlamı kullanıcı hareketiyle başlar).
- **1.0.2 — 11 Ekim 2026:** 15 sn solmalı otomatik durdurma (uyku), dışa/içe aktarılan ayarlara dahildir (içe aktarmada bilinmeyen değerler yok sayılır); Solfeggio frekans etiketleri artık arayüz dilinde gösterilir (önceden FR/IT/ES/PT/DE'de İngilizce görünüyordu); betik için `sha256` özetli CSP (`script-src` içinde `'unsafe-inline'` yok); yeni metinler 7 dildedir; CSP etkinken test edildi (0 hata) ve axe-core 1280×800 ve 360×740'ta 0 ihlal.

- **1.0.1 — 11 Ekim 2026:** ses dışa aktarımı daha yeniden üretilebilir: gürültü, yankı, gong ve deniz kabuğu borusu dışa aktarımda tohumdan türetilmiş bir sahte rastgele üreteç kullanır (önceden `Math.random` kullanıyordu). Kalan sınır: aynı ayarlarla yapılan iki dışa aktarım örneklerin ~%0,05'inde ±1 LSB farklılık gösterir (1 dk ses üzerinde ölçüldü), dolayısıyla tarayıcının ses motorunun kayan nokta aritmetiği nedeniyle bit bit aynı değildir.
- "Solfeggio" frekanslarının altında 7 dilde bir not göründü: etiketler (serbest bırakma, yenilenme, uyum…) geleneksel/ezoterik atıflardır, bilimsel kanıtı yoktur; beyin dalgalarının adları da gösterge niteliğindedir.
- Güvenlik/erişilebilirlik: bir CSP meta eklendi (`default-src 'none'`), üst çubuk ve mini oynatıcı için `region` işaretleri; axe-core 1280×800 ve 360×740'ta 0 ihlal. Ayar dosyasının biçimi (JSON), içe aktarma uyumluluğu için `version: 1.0` olarak kalır.
