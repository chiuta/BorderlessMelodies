# Jurnal de modificări — BorderlessMelodies

Format: [SemVer](https://semver.org/lang/ro/) MAJOR.MINOR.PATCH.

## 2.3.2 — 2026-12-27

- Genurile proprii se păstrează după reîncărcare (borderlessmelodies.genres)
- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.3.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.3.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## 2.2.5 — 2026-12-13

Audit adversarial din 13 decembrie 2026.

- Reparație: scriptul principal al aplicației era blocat de propria politică CSP (hash-ul `sha256-…` rămăsese în urmă după relicențiere), deci pagina se încărca fără funcționalitate. Hash-urile au fost recalculate; verificat în Chrome la 320×640 și 1280×800, fără încălcări CSP și fără erori în consolă.
- SEO: `<link rel="canonical">`, Open Graph și Twitter Card completate (adresă, imagine, limbă), JSON-LD cu autor, licență și limbile interfeței, `<meta name="referrer">` unde lipsea, `robots.txt` și `sitemap.xml`. Blocul stă imediat după `<meta charset>`.

## 2.2.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.2.3 — 2026-11-19

- La 320 px, în limbile cu texte mai lungi (italiană, spaniolă, portugheză, maghiară): lista „format audio” nu mai provoacă derulare orizontală, iar butoanele „Ton pur / Binaural / Izocronic” trec pe un rând nou în loc să fie tăiate, în toate limbile în afară de română (constatat de bateria adversarială din 19 noiembrie 2026, verificat înainte/după)

## 2.2.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.2.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.2.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.1.11 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.1.6 — 2026-11-08

Licența pieselor exportate (audio, MIDI) este spusă clar: CC0 1.0 (licența MIT rămâne pentru codul aplicației) — în panoul Export, în 8 limbi, și în README-uri. Alegerea CC0 aparține autorului și se poate schimba.

## 2.1.3 — 2026-11-03

Peisaj sonor comun (FFF): mixer Web Audio cu straturi de zgomot/ploaie/valuri/vânt/drone/ton, profile dormit/studiu/preparat (presetări, fără afirmații de efect), oprire automată, export/import sound/profile și randare WAV; local, fără server.

## 2.1.1 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.1.1 — 2026-10-31

Doar interfață (accesibilitate pe telefon, 360×740): câmpul „shortCode” (21 px) → minim 24 px. Fără alte schimbări de comportament.

## 2.1.0 — 2026-10-27 (anterior: v2.0.0)

Stare: stabil · Offline: complet

Aplicat după mini-recenzia din 2026-10-27.

### Adăugat / modificat
- **Selector de tonalitate (tonică)** în panoul „Compoziție”: „Automată (din seed)” (implicit; piesa rămâne exact cea de până acum) sau 12 tonici. Aceeași piesă se transpune; ritmul și melodia rămân identice (verificat prin parsarea MIDI în test). Tonalitatea intră în link `#bm1;…;k=…` (doar dacă e manuală, deci linkurile vechi rămân identice), QR, sesiuni salvate, setări JSON (`rootPc`) și în exportul audio/MIDI. Textele în 8 limbi.
- **Codul scurt BM1 nu transportă tonalitatea** (formatul BM1 e înghețat): când tonalitatea e manuală, câmpul rămâne gol și apare o explicație; „Aplică codul” revine pe „Automată”.
- Notă „vezi și” în README (8 limbi): BorderlessMelodies vs ASMR / CalmWaves / Aurora; NU s-au fuzionat.
- README (8 limbi): „Stare: stabil”, „Offline: complet”; secțiune nouă; istoric.
- Test nou `tests/key-v21.test.mjs` (24 verificări); `createCompositionState` consumă acum mereu extragerea aleatoare pentru tonică, deci piesele cu tonalitate automată sunt neschimbate (verificat cu testele BM1/MIDI existente).

### Neimplementat
- Fuziunea cu ASMR/CalmWaves/Aurora (recenzia o sugera): omisă intenționat; doar notă „vezi și”.
- „Export audio” și „seed reproductibil pentru partajare” exista deja în 2.0.0 (WAV/FLAC/MIDI; seed + cod scurt BM1 + link/QR): nemodificate, doar documentate.
- Includerea tonalității în codul scurt BM1: nu (format înghețat); se folosește linkul/QR/JSON.

## 2.0.0
- Versiunea anterioară (vezi istoricul din README).
