# Borderless Melodies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełny

Języki interfejsu: **rumuński, angielski, francuski, włoski, hiszpański, portugalski (PT), niemiecki, węgierski**

Generator oryginalnej muzyki, tworzonej algorytmicznie w przeglądarce, z opcjonalnymi warstwami tonów do relaksacji („Fale relaksacyjne”).

**Na żywo:** https://chiuta.github.io/BorderlessMelodies/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Borderless Melodies to pojedynczy plik HTML, który syntetyzuje muzykę w czasie rzeczywistym za pomocą Web Audio: bez próbek i nagrań, tylko synteza proceduralna. Wybierasz gatunek, seed (wartość początkową) i czas trwania, a aplikacja komponuje melodię, akompaniament i bas, które możesz odsłuchać lub wyeksportować.

## Funkcje

- Wybór gatunku z listy i edytor własnych gatunków („Utwórz własny gatunek”: skala, progresja, metrum 4/4, 3/4, 5/4, 7/4, tempo, melodia wiodąca, pad/akordy, bas, tekstura, filtr, pogłos, opcje zaawansowane); gatunki są zapisywane w „Moje gatunki” i można je eksportować/importować (JSON).
- Kompozycja: Seed (z „Losowo”), Tempo, „Różnorodność i łuk”, Czas trwania (2, 5, 10, 20 min lub ciągła pętla), „Wygeneruj ponownie”.
- „Fale relaksacyjne”: warstwa pomocnicza w trybach Czysty ton, Binauralny lub Izochroniczny, z częstotliwością nośną, częstotliwością dudnień i miksem. Aplikacja informuje, że są oferowane wyłącznie do relaksacji, a nie jako leczenie medyczne, i zawiera ostrzeżenia (epilepsja, ciąża, prowadzenie pojazdu).
- „Głos ludzki”: warstwa wokalna bez słów, syntezowana za pomocą formantów, z kilkoma charakterami (dziecko, nastolatek, dorosły, senior, melodyjny robotyczny).
- „Gong i konch”: syntezowane gong i konch, które można uruchamiać ręcznie lub automatycznie na początku/na końcu.
- **Automatyczne zatrzymanie (sen):** po 15, 30, 45, 60 lub 90 minutach od naciśnięcia Play głośność zmniejsza się przez 15 sekund i odtwarzanie zatrzymuje się (odliczanie trwa podczas pauzy; Stop je anuluje); wartość jest uwzględniona w eksporcie/imporcie ustawień JSON (`sleepMin`).
- Odtwarzanie z Play/Stop, głośnością i fraktalnym wizualizerem pełnoekranowym (2D/3D).
- Eksport dźwięku WAV lub FLAC (1-20 min), eksport/import ustawień (JSON), generatywna okładka (PNG/WebP/JPEG) powiązana z seedem, eksport wideo wizualizera w WebM.
- Interfejs w 8 językach: EN, RO, FR, IT, ES, PT, DE, HU.

## Nowe funkcje (v1.1.0)

- **Zapisane sesje**: gatunek, seed, tempo, czas trwania, timer i czas wyciszania są przechowywane pod nazwą (maksymalnie 30; ta sama nazwa, bez względu na wielkość liter, nadpisuje). Wczytywanie i usuwanie z listy; zapisane lokalnie i uwzględnione w kopii `.fff.json`. Uszkodzone dane w `localStorage` dają pustą listę, bez błędów.
- **Kod QR / link**: bieżąca sesja staje się kodem QR (oraz linkiem z `#…`), który inna instancja może odczytać z obrazu, wklejonego tekstu lub linku. Otwarty link **nie uruchamia dźwięku** automatycznie. Wartości spoza zakresu są ograniczane, nieznane gatunki są odrzucane; własne gatunki nie są udostępniane.
- **Konfigurowalne wyciszanie przy automatycznym zatrzymaniu** (domyślnie 15 s, 1 min, 5 min, 10 min): głośność stopniowo maleje w ostatnich sekundach timera, zweryfikowane w czasie rzeczywistym w testach.
- **Kit**: Przejrzystość i kopia `.fff.json` (`core, label, bundle, qr`).
- **Języki i tłumaczenia**: Nowe teksty są w 8 językach aplikacji (RO, EN, FR, IT, ES, PT, DE, HU). Tłumaczenia FR/IT/ES/PT/DE/HU są automatyczne i **nie zostały zweryfikowane przez native speakerów**; okno dialogowe kitu ma 8 języków.

## Instrukcja użytkownika

1. Wybierz język przyciskami EN / RO / FR / IT / ES / PT / DE / HU.
2. Wybierz gatunek (lub „Utwórz własny gatunek”, skonfiguruj go i naciśnij „Zapisz”).
3. Ustaw Seed (lub 🎲 Losowo), Tempo i Czas trwania.
4. Opcjonalnie: włącz „Fale relaksacyjne”, „Głos ludzki” lub gong/konch.
5. Naciśnij ▶ Play; spacja uruchamia/zatrzymuje odtwarzanie (gdy fokus nie znajduje się na polu ani przycisku).
6. W wizualizerze fraktalnym: `+` / `=` przybliża, `-` / `_` oddala, `0` resetuje, Esc zamyka.
7. W sekcji „Eksport” wybierz czas trwania i format (WAV lub FLAC) i naciśnij „Eksportuj dźwięk”.
8. Aby zachować konfigurację: „Eksportuj ustawienia (JSON)” i później „Importuj ustawienia”; podobnie „Eksportuj moje gatunki” / „Importuj gatunki”.
9. „Wygeneruj okładkę” tworzy okładkę, następnie „Eksportuj PNG” (lub WebP/JPEG). „Nagraj wideo” nagrywa w czasie rzeczywistym (20-minutowy klip trwa 20 minut).

## Prywatność i sieć

- Zestaw „bez granic” (borderless) (`fff-kit`, moduły `core, label, bundle, qr`) jest wklejony do `index.html`: nie wykonuje żadnych żądań sieciowych. Okno „Przejrzystość” (kliknięcie wersji) pokazuje zadeklarowaną sieć (0 żądań zewnętrznych), klucze `localStorage`, SHA-256 pliku i oferuje kopię zapasową `.fff.json` (opcjonalnie szyfrowaną hasłem, AES-GCM). Kody QR są generowane i odczytywane lokalnie; odczyt odbywa się wyłącznie z obrazu wybranego przez użytkownika, bez kamery.

- Aplikacja nie używa `localStorage`, `sessionStorage` ani IndexedDB: nic nie jest zachowywane między sesjami; zapisujesz tylko za pomocą wyeksportowanych plików.
- Nie wykonuje żądań sieciowych (nie ma `fetch`, CDN ani zewnętrznych skryptów); strona ma restrykcyjną politykę CSP (`default-src 'none'`, skrypt dozwolony tylko przez skrót `sha256`, bez `'unsafe-inline'` dla skryptów; styl wbudowany, obrazy i dźwięk tylko `data:`/`blob:`). Zawiera wyłącznie linki, otwierane po kliknięciu, do trom.tf, Buy Me a Coffee.

## Ostrzeżenie

Treść informacyjna/doświadczalna. Warstwa „Fale relaksacyjne” (tony czyste, binauralne, izochroniczne) jest oferowana wyłącznie do relaksacji, nie jest leczeniem medycznym i nie zastępuje porady lekarskiej; dowody naukowe dotyczące działania rytmów binauralnych/izochronicznych są ograniczone. Niezalecane w przypadku epilepsji, innej choroby neurologicznej lub ciąży bez zgody lekarza; nie słuchaj podczas prowadzenia pojazdu; przerwij, jeśli poczujesz dyskomfort; używaj niskiej głośności. Ostrzeżenie pojawia się w aplikacji (panel „Fale relaksacyjne”) i w stopce strony.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; działa całkowicie bez internetu.

## Licencja

MIT — zobacz plik LICENSE

Wyeksportowane utwory (audio, MIDI) są udostępnione na licencji CC0 1.0: używaj ich swobodnie, także komercyjnie, bez podawania autorstwa. Licencja MIT obejmuje tylko kod aplikacji.

## Audyt

2026-10-10: zweryfikowano, że kod nie zawiera `fetch`, XHR, WebSocket ani zasobów zewnętrznych (0 żądań sieciowych w przeglądarce) oraz że nie jest używana pamięć lokalna. Strona nie ma polityki CSP (meta). Poprawiono: dostępne nazwy przełączników/selektorów, kontrast, uwaga ostrzegawcza w stopce.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Ręcznie wybrana tonacja i powtarzalne udostępnianie (2.1.0)

**Tonacja (tonika):** selektor w panelu „Kompozycja”: „Automatycznie (z seedu)” (domyślnie, jak wcześniej) lub jedna z 12 tonik (C … B). Ten sam utwór (seed, gatunek, tempo) jest **transponowany** do wybranej tonacji; rytm, melodia i reszta kompozycji pozostają identyczne. Kontrolka **Styl** pozostaje wyborem/edycją gatunku (skala, progresja, metrum, tempo, tekstury). **Powtarzalne udostępnianie:** seed i krótki kod `BM1-…` (ten sam utwór w dowolnym miejscu) istniały już wcześniej; ręcznie wybrana tonacja trafia do linku `#bm1;…;k=…`, kodu QR, zapisanych sesji i ustawień JSON (`rootPc`), ale **nie** do krótkiego kodu BM1 (który pozostaje pusty, dopóki tonacja nie jest „Automatycznie”). Eksport dźwięku (WAV/FLAC) i MIDI istniał już wcześniej i używa wybranej tonacji.

## Zobacz też: powiązane aplikacje (niepołączone)

Te aplikacje pokrywają się przeznaczeniem (spokojny dźwięk do relaksu i snu), ale działają inaczej i **nie zostały połączone**. **BorderlessMelodies** to kompozytor oryginalnej muzyki według gatunku i seedu (z eksportem WAV/FLAC/MIDI i kodami do udostępniania), z opcjonalnymi warstwami relaksacyjnymi. Zobacz też: [ASMR](https://chiuta.github.io/ASMR/) — mikser pejzaży dźwiękowych i wyzwalaczy dotykowych (ASMR), ze scenami czasowymi i timerem snu; [CalmWaves](https://chiuta.github.io/CalmWaves/) — generatywna kompozycja ambientowa (intencja, paleta tonalna, gęstość) z kodem wariantu, syntezowanym głosem i wizualizacjami; [Aurora](https://chiuta.github.io/Aurora/) — tony czakr, rytmy binauralne i przewodnik oddechowy do medytacji. Wybierz według potrzeby: pejzaże dźwiękowe i wyzwalacze = ASMR; wygenerowany utwór ambientowy = CalmWaves; muzyka według gatunku/seedu = BorderlessMelodies; medytacja czakr = Aurora.

## Historia / Dziennik zmian
- **2.1.0 — 2026-10-27:** selektor ręcznie wybranej tonacji (toniki), przenoszonej w linku/QR/sesjach/ustawieniach JSON; uwaga „zobacz też” (ASMR, CalmWaves, Aurora), bez łączenia; wiersze Status/Offline; CHANGELOG.md (poprzednia: v2.0.0).

- 1.2.8 — 2026-10-23: Klucze magazynu mają teraz prefiks aplikacji (`borderlessmelodies.sessions`); istniejące dane (zapisane sesje) są automatycznie migrowane przy uruchomieniu, a stare kopie `.fff.json` nadal można importować. fff-kit 1.2.0: naprawiono magazyn bez prefiksu
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem
- 1.2.4 — 2026-10-22: blokujące okna dialogowe `alert()`/`confirm()` (usuwanie gatunku, błędy importu ustawień i paczek gatunków, ostrzeżenie o trwającym nagrywaniu wideo) zastąpiono przetłumaczonymi komunikatami wbudowanymi i wbudowanym potwierdzeniem; minimalny rozmiar tekstu 12 px i cele dotykowe ≥ 24 px na urządzeniach mobilnych.
- 1.2.3 — 2026-10-22: Etykiety opcji w edytorze gatunków i w eksporcie (kształty fal, wzorce basu i arpeggia, tekstury, skale, progresje, format audio) są teraz przetłumaczone na wszystkie 8 języków i aktualizują się po zmianie języka.
- 1.2.2 — 2026-10-22: Etykiety dla czytników ekranu (zamknij, wyjdź, odtwarzaj/pauza, mini odtwarzacz, powiększenie, zapisane sesje, format okładki i wideo, stop, wsparcie, 2D/3D) są teraz przetłumaczone i aktualizują się po zmianie języka.
- 1.2.1 — 2026-10-22: **poprawka**: zastrzeżenie medyczne, podpowiedź wizualizera pełnoekranowego i etykieta ARIA górnego paska są teraz przetłumaczone na wszystkie osiem języków.
- 1.1.0 — 2026-10-14: zapisane sesje, QR/link dla sesji, konfigurowalne wyciszanie, zestaw „bez granic” (borderless). Testy: `tests/fff-r8.test.mjs`.
- **1.0.4 — 2026-10-12:** wersja i data ostatniej aktualizacji są wyświetlane w aplikacji
- **1.0.3 — 11 października 2026:** automatyczny jasny motyw (`prefers-color-scheme: light`; ciemny motyw pozostaje domyślny) i arkusz stylów do druku; zweryfikowano w Chromium z jasnym i ciemnym schematem (axe 0 naruszeń przy 1280×800 i 360×740) oraz z rzeczywistym odtwarzaniem (po Play stan zmienia się na „Playing”, kontekst audio uruchamia się na gest użytkownika).
- **1.0.2 — 11 października 2026:** automatyczne zatrzymanie (sen) z wyciszaniem 15 s, uwzględnione w wyeksportowanych/zaimportowanych ustawieniach (nieznane wartości są ignorowane przy imporcie); etykiety częstotliwości Solfeggio są teraz wyświetlane w języku interfejsu (wcześniej w FR/IT/ES/PT/DE pojawiały się po angielsku); CSP ze skrótem `sha256` dla skryptu (bez `'unsafe-inline'` w `script-src`); nowe teksty są w 7 językach; przetestowano z aktywnym CSP (0 błędów) i axe-core 0 naruszeń przy 1280×800 i 360×740.

- **1.0.1 — 11 października 2026:** eksport dźwięku jest bardziej powtarzalny: szum, pogłos, gong i konch używają przy eksporcie generatora pseudolosowego wyprowadzonego z seedu (wcześniej używały `Math.random`). Pozostałe ograniczenie: dwa eksporty z tymi samymi ustawieniami nadal różnią się o ±1 LSB w ~0,05% próbek (zmierzone na 1 min dźwięku), więc nie są identyczne bit po bicie, z powodu arytmetyki zmiennoprzecinkowej silnika audio przeglądarki.
- Pod częstotliwościami „Solfeggio” pojawiła się uwaga w 7 językach: etykiety (uwolnienie, regeneracja, harmonia…) to tradycyjne/ezoteryczne przypisania, bez dowodów naukowych; podobnie nazwy fal mózgowych są orientacyjne.
- Bezpieczeństwo/dostępność: dodano meta CSP (`default-src 'none'`), punkty orientacyjne `region` dla górnego paska i mini odtwarzacza; axe-core 0 naruszeń przy 1280×800 i 360×740. Format pliku ustawień (JSON) pozostaje `version: 1.0` dla zgodności importu.
