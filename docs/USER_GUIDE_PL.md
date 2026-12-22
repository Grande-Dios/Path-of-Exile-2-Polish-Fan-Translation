# Polish Studio — instrukcja

Program instaluje **polskie tłumaczenia gier**. Obsługuje **Path of Exile 2**.

W Path of Exile 2 przetłumaczone są dialogi, zadania, interfejs,
opisy umiejętności (także pasywnych) i statystyk (ok. 140 tys. tekstów).
Nie trzeba instalować Pythona, Node.js ani .NET.

Celowo **zostają po angielsku**: nazwy przedmiotów, afiksy (prefiksy i sufiksy), unikaty
i klasy przedmiotów. Dzięki temu działają angielskie filtry łupów i wyszukiwarka handlu.

---

## 1. Uruchomienie

Cały program to jeden plik. Niczego nie trzeba rozpakowywać ani instalować.

1. Zapisz `PolishStudio_….exe` w dowolnym miejscu **poza** folderem gry (np. na pulpicie).
2. Uruchom go. Język zmienisz przełącznikiem **PL / EN** w prawym górnym rogu.

Ustawienia, kopię zapasową gry i narzędzia program trzyma w folderze `%LOCALAPPDATA%\PolishStudio`
(razem kilkaset MB). Sam plik EXE możesz więc przenieść lub zmienić jego nazwę.

> **Masz już wersję z ZIP-a?** Podmień plik `PolishStudio.exe` w jej folderze.
> Program będzie dalej używał danych, które tam leżą.

> **Windows pokazał „System Windows ochronił komputer”?**
> Program nie ma płatnego certyfikatu wydawcy. Kliknij **Więcej informacji → Uruchom mimo to**.

## 2. Wybór gry i zakresu

- **Wybierz grę:** spolszczenia gier oznaczonych „w planach” nie są jeszcze dostępne.
- **Wybierz platformę:** Steam, Epic Games albo inny folder. Program sam wyszuka grę. Jeśli jej nie znajdzie,
  kliknij **Zmień folder**.
- **Wybierz zakres tłumaczenia:**
  - **Całość** — dialogi, zadania, interfejs, umiejętności i statystyki.
  - **Tylko fabuła** — dialogi, zadania i opowieści; interfejs i statystyki zostają po angielsku.
  - **Bez statystyk** — opisy umiejętności i statystyk zostają po angielsku, co ułatwia korzystanie z poradników.

Zakres możesz zmienić w każdej chwili: wybierz inny i zainstaluj ponownie.

## 3. Instalacja spolszczenia

1. **Zamknij grę.**
2. W programie kliknij **Zainstaluj spolszczenie**.
   Program przygotuje pliki z tłumaczeniem i doda je do gry. Potrwa to kilka minut.
   Wszystko, czego potrzebuje, ma w sobie, więc nie musi niczego pobierać.
3. W grze ustaw język **English** (Options → Language). Teksty będą po polsku.

> Muzykę w oknie programu włączasz i wyłączasz napisem **Muzyka** u góry.

## 4. Po aktualizacji gry

Aktualizacja gry zwykle usuwa spolszczenie. Otwórz program i zainstaluj je ponownie.
Nowe teksty, których jeszcze nie ma w tłumaczeniu, będą po angielsku.

Poprawki samego tłumaczenia pobierzesz przyciskiem **Sprawdź aktualizacje** (kilka MB), bez ściągania
całego programu. Program sam sprawdza przy starcie, czy na GitHubie jest nowsze tłumaczenie.

## 5. Powrót do angielskiego

Przed instalacją program zapisuje kopię oryginalnego pliku gry — w folderze swoich danych i w folderze gry
(`Bundles2\LibGGPK3`). Przywracanie wstawia oryginał z powrotem i usuwa wszystko, co program dodał,
nawet jeśli dane programu zostały usunięte.

- W programie: **Przywróć wersję angielską**, albo
- w Steam: kliknij grę prawym przyciskiem myszy → **Właściwości → Zainstalowane pliki → Sprawdź spójność plików gry**, albo
- w Epic Games: kliknij trzy kropki przy grze → **Zarządzaj → Zweryfikuj**.

## 6. Problemy

| Objaw | Co zrobić |
|---|---|
| Gra nie uruchamia się albo nagle się wyłącza | Przywróć wersję angielską, a potem zainstaluj spolszczenie ponownie. |
| „Gra wciąż używa plików spolszczenia…” | Spolszczenie zainstalowała inna kopia programu. Napraw pliki gry w Steam lub Epic Games (punkt 5) i spróbuj ponownie. Program sam usunie stare pliki. |
| „Brak pliku …” | Sprawdź, czy antywirus nie usunął pliku, i uruchom program ponownie. Brakujący plik wróci sam. |
| „Zamknij grę” | Gra lub jej launcher wciąż działa — zamknij je. |
| Puste kwadraty zamiast liter | Zgłoś to na stronie projektu: czcionka gry nie ma jakiegoś znaku. Wielkie „Ł” program celowo zamienia na „ł”. |

## 7. Usunięcie programu

Najpierw w programie kliknij **Przywróć wersję angielską**, potem usuń plik EXE i folder `%LOCALAPPDATA%\PolishStudio`
(wklej tę ścieżkę w pasek adresu Eksploratora plików).
Licencje i źródła użytych programów są w tym folderze, w `tools`.

## Ważne

Modyfikowanie plików gry jest niezgodne z regulaminem jej wydawcy
(w Path of Exile 2: Grinding Gear Games).
Używasz programu na własną odpowiedzialność. To nieoficjalny projekt fanowski.

*Dedykowane Grzegorzowi L., który nie zna angielskiego.*
