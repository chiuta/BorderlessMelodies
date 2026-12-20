# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Editio:** 2.2.3 · **Novissime renovatum:** 2026-11-22

**Status:** stabilis · **Sine rete:** plene

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Generator musicae originalis, algorithmice in navigatro creatae, cum stratis tonorum optativis ad relaxationem ("Undae relaxationis").

**In vivo:** https://chiuta.github.io/BorderlessMelodies/

![Imago pantheae](screenshot.en.png)

## Quid sit

Borderless Melodies est unum fasciculum HTML, qui musicam tempore reali per Web Audio synthetice componit: nulla exempla neque recordationes, sed sola synthesis procedurae ratione facta. Genus, semen (seed) et durationem eligis, et applicatio melodiam, comitationem et bassum componit, quae audire vel exportare potes.

## Facultates

- Electio generis ex indice et editor propriorum generum ("Creare genus proprium": scala, progressio, metrum 4/4, 3/4, 5/4, 7/4, tempo, melodia ducens, pad/chordae, bassus, textura, filtrum, reverberatio, optiones provectae); genera in "Mea genera" servantur et exportari/importari possunt (JSON).
- Compositio: Semen (seed) (cum "Fortuito"), Tempo, "Varietas et arcus", Duratio (2, 5, 10, 20 min vel orbis continuus), "Regenerare".
- "Undae relaxationis": stratum auxiliare in modis Tonus purus, Binauralis vel Isochronus, cum frequentia portante, frequentia pulsuum et mixtione. Applicatio declarat eas ad relaxationem tantum offerri, non ut curationem medicam, et monita continet (epilepsia, graviditas, gubernatio vehiculi).
- "Vox humana": stratum vocale sine verbis, per formantes synthetice factum, cum pluribus ingeniis (puer, adulescens, adultus, senex, robotica canora).
- "Tamtam et concha": tamtam et concha synthetice factae, quae manu vel automatice in initio/fine excitari possunt.
- **Cessatio automatica (somnus):** post 15, 30, 45, 60 vel 90 minuta a Play, volumen intra 15 secunda decrescit et lusio cessat (computatio retro perseverat dum pausa est; Stop eam abolet); valor in exportatione/importatione JSON occasuum comprehenditur (`sleepMin`).
- Lusio per Play/Stop, volumen et visualizator fractalis plena pantheae (2D/3D).
- Exportatio soni WAV vel FLAC (1-20 min), exportatio/importatio occasuum (JSON), tegumentum generativum (PNG/WebP/JPEG) cum semine coniunctum, exportatio video WebM visualizatoris.
- Interfacies in 8 linguis: EN, RO, FR, IT, ES, PT, DE, HU.

## Novae facultates (v1.1.0)

- **Sessiones servatae**: genus, semen, tempo, duratio, horologium et duratio evanescentiae sub nomine servantur (maximum 30; idem nomen, sine discrimine litterarum maiorum et minorum, superscribit). Ex indice onerantur et delentur; localiter servantur et in exemplari `.fff.json` comprehenduntur. Data corrupta in `localStorage` indicem vacuum praebent, sine erroribus.
- **Codex QR / nexus**: sessio praesens fit codex QR (et nexus cum `#…`), quem alia instantia ex imagine, textu inserto vel nexu legere potest. Nexus apertus sonum **non sponte incipit**. Valores extra limites coercentur, genera ignota repudiantur; genera propria non communicantur.
- **Evanescentia configurabilis in cessatione automatica** (15 s ex defectu, 1 min, 5 min, 10 min): volumen gradatim minuitur in ultimis horologii secundis, tempore reali in probationibus verificatum.
- **Kit**: Perspicuitas et exemplar `.fff.json` (`core, label, bundle, qr`).
- **Linguae et translationes**: Novi textus in 8 linguis applicationis sunt (RO, EN, FR, IT, ES, PT, DE, HU). Translationes FR/IT/ES/PT/DE/HU automaticae sunt et **a locutoribus nativis non verificatae**; dialogus kit in 8 linguis est.

## Manuale usoris

1. Linguam elige per bullas EN / RO / FR / IT / ES / PT / DE / HU.
2. Genus elige (vel "Creare genus proprium", configura et preme "Servare").
3. Constitue Semen (seed) (vel 🎲 Fortuito), Tempo et Durationem.
4. Si vis: "Undas relaxationis", "Vocem humanam" vel tamtam/conchas activa.
5. Preme ▶ Play; Spatium lusionem incipit/sistit (cum focus non est in campo vel bulla).
6. In visualizatore fractali: `+` / `=` magnificat, `-` / `_` minuit, `0` restituit, Esc claudit.
7. Sub "Exportatio" durationem et formam (WAV vel FLAC) elige et preme "Exportare sonum".
8. Ut configuratio servetur: "Exportare occasus (JSON)" et, postea, "Importare occasus"; item "Exportare mea genera" / "Importare genera".
9. "Generare tegumentum" tegumentum creat, deinde "Exportare PNG" (vel WebP/JPEG). "Recordari video" tempore reali recordatur (clip viginti minutorum viginti minuta durat).

## Secretum et rete

- Kit "sine finibus" (`fff-kit`, moduli `core, label, bundle, qr`) in `index.html` insertum est: nullas petitiones retis facit. Dialogus "Perspicuitas" (clicca in editionem) rete declaratum ostendit (0 petitiones externae), claves `localStorage`, SHA-256 fasciculi et exemplar subsidiarium `.fff.json` offert (optative cum tessera cryptatum, AES-GCM). Codices QR localiter generantur et leguntur; lectio fit tantum ex imagine ab usore electa, sine camera.

- Applicatio `localStorage`, `sessionStorage` vel IndexedDB non utitur: nihil inter sessiones retinetur; per fasciculos exportatos tantum servas.
- Nullas petitiones retis facit (`fetch`, CDN vel scripta externa non habet); pagina severam rationem CSP habet (`default-src 'none'`, scriptum per hash `sha256` tantum permissum, sine `'unsafe-inline'` pro scriptis; stilus inline, imagines et sonus tantum `data:`/`blob:`). Nexus tantum continet, in click apertos, ad trom.tf, Buy Me a Coffee.

## Monitum

Contentum informativum/experientiale. Stratum "Undae relaxationis" (toni puri, binaurales, isochroni) ad relaxationem tantum offertur, curatio medica non est et consilium medicum non substituit; testimonia scientifica de effectibus rhythmorum binauralium/isochronorum limitata sunt. Non commendatur in epilepsia, alio morbo neurologico vel graviditate sine approbatione medici; ne audias dum vehiculum gubernas; desine si molestiam sentis; volumine humili utere. Monitum in applicatione (tabula "Undae relaxationis") et in pede paginae apparet.

## Usus localis / sine rete

Fasciculum `index.html` depone et in navigatro aperi; sine interrete plene operatur.

## Licentia

MIT — vide fasciculum LICENSE

Opera exportata (sonus, MIDI) sub CC0 1.0 emittuntur: libere utere, etiam commercialiter, sine attributione. Licentia MIT tantum codicem applicationis tegit.

## Recognitio

2026-10-10: verificatum est codicem nec `fetch`, nec XHR, nec WebSocket, nec res externas continere (0 petitiones retis in navigatro) et nullam repositionem localem adhiberi. Pagina rationem CSP (meta) non habet. Correcta: nomina accessibilia pro commutatoribus/selectoribus, contrastus, nota monitoria in pede.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Clavis manu electa et communicatio reproducibilis (2.1.0)

**Clavis (tonica):** selector in tabula "Compositio": "Automatica (ex semine)" (ex defectu, ut antea) vel una ex 12 tonicis (C … B). Idem opus (semen, genus, tempo) in clavem electam **transponitur**; rhythmus, melodia et reliqua compositio eadem manent. Moderamen **Stilus** manet electio/editio generis (scala, progressio, metrum, tempo, texturae). **Communicatio reproducibilis:** semen et codex brevis `BM1-…` (idem opus ubique) iam exstabant; clavis manualis in nexum `#bm1;…;k=…`, QR, sessiones servatas et occasus JSON (`rootPc`) intrat, sed **non** in codicem brevem BM1 (qui vacuus manet dum clavis non est "Automatica"). Exportatio soni (WAV/FLAC) et MIDI iam exstabat et clavem electam adhibet.

## Vide etiam: applicationes cognatae (non coniunctae)

Hae applicationes fine inter se congruunt (sonus quietus ad relaxationem et somnum) sed aliter operantur et **non coniunctae sunt**. **BorderlessMelodies** est compositor musicae originalis secundum genus et semen (cum exportatione WAV/FLAC/MIDI et codicibus communicabilibus), cum stratis relaxationis optativis. Vide etiam: [ASMR](https://chiuta.github.io/ASMR/) — mixtor paesagiorum sonorum et excitatorum tactus (ASMR), cum scaenis temporatis et horologio somni; [CalmWaves](https://chiuta.github.io/CalmWaves/) — compositio ambiens generativa (propositum, palette tonalis, densitas) cum codice variantis, voce synthetica et visualizationibus; [Aurora](https://chiuta.github.io/Aurora/) — toni chakrarum, pulsus binaurales et dux respirationis ad meditationem. Elige secundum necessitatem: paesagia sonora et excitatores = ASMR; opus ambiens generatum = CalmWaves; musica secundum genus/semen = BorderlessMelodies; meditatio chakrarum = Aurora.

## Historia / Acta mutationum
- **2.1.0 — 2026-10-27:** selector manualis clavis (tonicae), in nexum/QR/sessiones/occasus JSON translatus; nota "vide etiam" (ASMR, CalmWaves, Aurora), sine coniunctione; lineae Status/Sine rete; CHANGELOG.md (prior: v2.0.0).

- 1.2.8 — 2026-10-23: Claves repositionis nunc praefixum applicationis gerunt (`borderlessmelodies.sessions`); data exstantia (sessiones servatae) in initio sponte migrantur, et exemplaria vetera `.fff.json` adhuc importari possunt. fff-kit 1.2.0: repositio sine praefixo correcta
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: scopi tactus et magnitudo textus minima
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, protectio contra clickjacking
- 1.2.4 — 2026-10-22: dialogi obstruentes `alert()`/`confirm()` (deletio generis, errores importationis occasuum et fasciculi generum, monitum de video in progressu) per notificationes inline translatas et confirmationem inline substituuntur; magnitudo textus minima 12 px et scopi tactus ≥ 24 px in telephono mobili.
- 1.2.3 — 2026-10-22: Tituli optionum in editore generis et in exportatione (formae undarum, exempla bassi et arpeggii, texturae, scalae, progressiones, forma soni) nunc in omnes 8 linguas translati sunt et, cum lingua mutatur, renovantur.
- 1.2.2 — 2026-10-22: Tituli pro lectoribus pantheae (claudere, exire, play/pause, mini lusor, magnificatio, sessiones servatae, forma tegumenti et video, stop, auxilium, 2D/3D) nunc translati sunt et, cum lingua mutatur, renovantur.
- 1.2.1 — 2026-10-22: **correctio**: renuntiatio medica, monitum visualizatoris plenae pantheae et titulus ARIA vittae superioris nunc in omnes octo linguas translata sunt.
- 1.1.0 — 2026-10-14: sessiones servatae, QR/nexus pro sessione, evanescentia configurabilis, kit "sine finibus". Probationes: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** editio et dies novissimae renovationis in applicatione ostenduntur
- **1.0.3 — 11 Octobris 2026:** thema clarum automaticum (`prefers-color-scheme: light`; thema obscurum ex defectu manet) et pagina stili pro impressione; in Chromium cum schematibus claris et obscuris verificatum (axe 0 violationes ad 1280×800 et 360×740) et cum lusione vera (post Play status fit "Playing", contextus soni ad gestum usoris incipit).
- **1.0.2 — 11 Octobris 2026:** cessatio automatica (somnus) cum evanescentia 15 s, in occasibus exportatis/importatis comprehensa (valores ignoti in importatione neglegentur); tituli frequentiarum Solfeggio nunc in lingua interfaciei ostenduntur (antea Anglice apparebant in FR/IT/ES/PT/DE); CSP cum hash `sha256` pro scripto (sine `'unsafe-inline'` in `script-src`); novi textus in 7 linguis sunt; probatum cum CSP activa (0 errores) et axe-core 0 violationes ad 1280×800 et 360×740.

- **1.0.1 — 11 Octobris 2026:** exportatio soni magis reproducibilis est: strepitus, reverberatio, tamtam et concha in exportatione generatore pseudofortuito ex semine derivato utuntur (antea `Math.random` adhibebant). Limitatio residua: duae exportationes cum eisdem occasibus adhuc differunt ±1 LSB in ~0,05% exemplorum (mensum in 1 min soni), itaque non sunt bit pro bit identicae, propter arithmeticam cum puncto mobili motoris sonori navigatri.
- Nota in 7 linguis sub frequentiis "Solfeggio" apparuit: tituli (liberatio, regeneratio, harmonia…) attributiones traditionales/esotericae sunt, sine testimonio scientifico; item nomina undarum cerebri indicativa sunt.
- Securitas/accessibilitas: meta CSP addita est (`default-src 'none'`), signa `region` pro vitta superiore et mini lusore; axe-core 0 violationes ad 1280×800 et 360×740. Forma fasciculi occasuum (JSON) manet `version: 1.0` ad compatibilitatem importationis.
