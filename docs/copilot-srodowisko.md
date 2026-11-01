# GitHub Copilot – konfiguracja środowiska i dziennik obserwacji

Ten plik służy do monitorowania, jak konfiguracja środowiska wpływa na działanie
GitHub Copilot w repozytorium `bydlakdziki/bydlak`. Jest dziennikiem, nie plikiem
konfiguracji ani dodatkową instrukcją dla agenta.

## 1. Jak prowadzić dziennik

- Po zmianie ustawień lub zauważeniu innego zachowania dodaj datowany wpis.
  Nie nadpisuj wcześniejszych obserwacji.
- Oddzielaj ustawienia zamierzone od wyniku próby. Obecność pliku nie dowodzi,
  że Copilot go wczytał ani zastosował.
- Zapisuj powierzchnię pracy (aplikacja desktopowa, IDE, CLI lub agent chmurowy),
  tryb, miejsce wykonania i wersję. Nie zakładaj, że mają wspólną konfigurację.
- Stosuj statusy: **do sprawdzenia**, **potwierdzone**, **rozbieżność**,
  **zablokowane**, **nie dotyczy**. „Potwierdzone” wymaga dowodu z konkretnej próby.
- Dowody mogą być ścieżką i numerami linii, SHA commita, linkiem do PR lub
  uruchomienia workflow, zanonimizowanym fragmentem logu albo wynikiem polecenia.
- Nie zapisuj tokenów, haseł, wartości sekretów, danych osobowych ani pełnych
  prywatnych logów. Zapisuj wyłącznie niezbędne, bezpieczne fragmenty.

## 2. Mapa ustawień i źródeł

Uzupełniaj tę tabelę po sprawdzeniu źródła. „Do sprawdzenia” oznacza brak
potwierdzenia, nie brak konfiguracji.

| Obszar | Źródło do sprawdzenia | Ustawienie zamierzone | Obserwacja / dowód | Status |
|---|---|---|---|---|
| Instrukcje repozytorium | [`AGENTS.md`](../AGENTS.md) | Zasady publikacji treści i obrazów opisane w pliku | Plik istnieje; zastosowanie przez agenta wymaga osobnej próby | do sprawdzenia |
| Instrukcje Copilot | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, ewentualne zagnieżdżone `AGENTS.md` | Do uzupełnienia | Patrz wpis początkowy | do sprawdzenia |
| Globalne instrukcje użytkownika | `~/.copilot/copilot-instructions.md` (poza repozytorium) | `chrome-devtools-axi` do testowania stron; `kunchenguid/lavish-axi` do wizualnego planowania większych zadań | Utworzenie pliku i próbę przeglądarki zgłoszono 2026-11-01; wczytanie w nowej sesji desktopowej niepotwierdzone | do sprawdzenia |
| Konfiguracja aplikacji Copilot | `.github/github-app.yml` oraz ustawienia projektu w aplikacji | Do uzupełnienia | Ustawienia aplikacji nie zostały odczytane | do sprawdzenia |
| Przygotowanie agenta chmurowego | `.github/workflows/copilot-setup-steps.yml` | Do uzupełnienia, jeśli używany | Patrz wpis początkowy | do sprawdzenia |
| Narzędzia i MCP | Konfiguracja repozytorium oraz ustawienia integracji w używanej aplikacji | Do uzupełnienia | Nie sprawdzono dostępności ani autoryzacji integracji | do sprawdzenia |
| Model i tryb pracy | Ustawienia konkretnej sesji | Do uzupełnienia | Zapisuj wybór i faktycznie raportowany model osobno; dla Auto nie zgaduj modelu | do sprawdzenia |
| Miejsce wykonania i uprawnienia | Sesja, worktree / checkout, host, ustawienia zatwierdzania działań | Do uzupełnienia | Do uzupełnienia dla każdej próby | do sprawdzenia |
| Narzędzia projektu | [`web/README.md`](../web/README.md), manifesty zależności i log przygotowania środowiska | Do uzupełnienia | Polecenia opisane w README nie dowodzą instalacji zależności | do sprawdzenia |
| CI i wdrożenie | `.github/workflows/deploy.yml`, `.github/workflows/ftp-check.yml` | Do uzupełnienia | Istnienie workflow nie potwierdza działania środowiska Copilot | do sprawdzenia |

## 3. Dziennik

### 2026-11-01 – punkt wyjścia

**Zakres:** inspekcja dokumentacji i plików śledzonych przez Git, bez zmiany
konfiguracji i bez testowania działania agenta.

**Kontekst:** repozytorium `bydlakdziki/bydlak`, izolowany worktree.
Stan bazowy przed dodaniem tego dziennika:
`3c5e4f9837cf54496f402e6d5b760efffaafd81d`.

**Potwierdzone fakty o repozytorium:**

- Dokumentacja pomocnicza znajduje się w `docs/` i jest pisana po polsku.
- Główny `AGENTS.md` zawiera zasady publikacji treści strony.
- W śledzonym katalogu `.github/` są workflow `deploy.yml` i `ftp-check.yml`.
  W tej inspekcji katalog zawierał wyłącznie podkatalog `workflows/`.
- W zestawie sprawdzonych plików śledzonych nie znaleziono `.mcp.json`,
  zagnieżdżonych `AGENTS.md`, `copilot-instructions.md` ani `*.instructions.md`.
  Nie jest to audyt ustawień globalnych, lokalnych lub chmurowych.

**Dowód:** odczyt `AGENTS.md`, `docs/instagram-profil-i-kalendarz.md` i
`web/README.md`; wyniki `git rev-parse HEAD`, `git ls-files AGENTS.md .github
.mcp.json '**/AGENTS.md' '**/copilot-instructions.md' '**/*.instructions.md'`
oraz `ls -la .github docs`.

**Oczekiwane zachowanie:** do ustalenia dla konkretnej konfiguracji.
**Zaobserwowane zachowanie Copilot:** nie testowano.
**Status działania konfiguracji:** do sprawdzenia.
**Następna próba:** wybrać jedną istniejącą instrukcję, zapisać oczekiwany wynik
i wykonać bezpieczne zadanie sprawdzające jej zastosowanie, bez publikowania treści.

### 2026-11-01 20:06 +01:00 – globalne preferencje testowania i planowania

**Zakres:** zapis aktualizacji przekazanej przez sesję koordynującą. Data i godzina
oznaczają otrzymanie raportu, nie dokładny czas utworzenia konfiguracji ani próby.
Nie zmieniano tutaj ustawień globalnych i nie powtarzano testu.

**Źródło i zakres ustawienia:** `~/.copilot/copilot-instructions.md`, plik globalny
użytkownika poza repozytorium. Według raportu został utworzony po wyborze
`chrome-devtools-axi` do testowania stron i prośbie o używanie
`kunchenguid/lavish-axi` do planowania większych zadań.

**Ustawienia zamierzone:**

- Używanie `chrome-devtools-axi` do testowania stron internetowych.
- Używanie `kunchenguid/lavish-axi` do wizualnego planowania większych zadań.

**Oczekiwany wynik:** nowa sesja korzysta z tych preferencji przy odpowiednim
zadaniu. Sam zapis instrukcji nie instaluje narzędzi ani nie potwierdza ich użycia.

**Obserwacje i dowody:**

| Obserwacja | Źródło dowodu | Status i ograniczenie |
|---|---|---|
| Utworzono globalny plik instrukcji | Raport sesji koordynującej z 2026-11-01 | Zgłoszone przez koordynatora; treści pliku nie odczytano w tej sesji |
| Globalna ścieżka instrukcji jest obsługiwana przez Copilot CLI | Koordynator zweryfikował [oficjalną dokumentację Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions) | Dotyczy CLI; nie dowodzi wczytania przez aplikację desktopową |
| `chrome-devtools-axi` pomyślnie otworzył `https://hotcast.pl` | Raport koordynatora: otwarcie w trybie headless, niezależnie od Browser canvas | Potwierdzone w raportowanej próbie; brak surowego logu w tym dzienniku. Nie dowodzi pełnego testu strony ani automatycznego zastosowania instrukcji |
| Przeczytano dokumentację `kunchenguid/lavish-axi` | Raport sesji koordynującej | CLI / edytor nie został uruchomiony ani zainstalowany w ramach tej zmiany; działanie niepotwierdzone |
| Wczytanie globalnych preferencji w świeżej sesji desktopowej | Brak próby | do sprawdzenia |

**Wniosek:** zadeklarowano globalne preferencje i zgłoszono udane otwarcie strony
narzędziem przeglądarkowym. Nie potwierdzono jeszcze automatycznego wczytywania
preferencji w nowych sesjach desktopowych ani działania Lavish.

**Dalsze działanie:** w nowej sesji desktopowej sprawdzić zastosowanie instrukcji
do bezpiecznego zadania testowania strony; osobno zweryfikować dostępność
i działanie Lavish przy planowaniu większego zadania. Zapisać wersję używanej
powierzchni, przebieg i wynik narzędzia w kolejnym wpisie.

### RRRR-MM-DD GG:MM ±HH:MM – [temat próby lub zmiany]

**Kontekst**

| Pole | Wartość |
|---|---|
| Powierzchnia i wersja Copilot | Do uzupełnienia; odróżnij wersję aplikacji od CLI / SDK |
| Miejsce wykonania | Lokalne / zdalne / chmurowe; do uzupełnienia |
| Tryb i wybór modelu | Do uzupełnienia; nieznane wartości oznacz jako nieustalone |
| Branch i SHA przed próbą | Do uzupełnienia |
| Źródło ustawienia i jego zakres | Plik z liniami / ustawienie UI; repozytorium / projekt / globalne / sesja |
| Zmiana względem poprzedniej próby | Stara i nowa wartość lub „bez zmiany” |

**Ustawienie zamierzone:** [co zostało skonfigurowane, bez sekretów].
**Oczekiwany wynik:** [konkretne, sprawdzalne zachowanie].
**Przebieg próby:** [prompt, kroki i bezpieczne polecenia pozwalające ją powtórzyć].
**Wynik zaobserwowany:** [co rzeczywiście się stało; osobno komunikat agenta i wynik narzędzia].
**Dowody:** [SHA, ścieżka:linie, link lub zanonimizowany fragment wyniku].
**Status:** [do sprawdzenia / potwierdzone / rozbieżność / zablokowane / nie dotyczy].
**Wniosek:** [co dowód potwierdza, czego nie potwierdza; hipotezy oznacz wyraźnie].
**Dalsze działanie:** [kolejna próba lub „brak”; sposób wycofania zmiany, jeśli dotyczy].
