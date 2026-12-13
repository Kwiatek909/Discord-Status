# Discord Rich Presence - Kwiatek

Prosty program dla systemu Windows, który pozwala ustawić i na żywo aktualizować własny status **Discord Rich Presence** w Twoim profilu.

Aplikacja jest (portable) gotowa do użycia – nie wymaga instalacji dodatkowych programów. Wystarczy pobrać i uruchomić plik `.exe`.

## Główne funkcje

* **Własny status na Discordzie** – ustaw główną aktywność (`details`) oraz dodatkowy opis (`state`).
* **Obsługa grafik** – dodaj dużą i małą grafikę (przez bezpośredni link `https://...`) wraz z własnym tekstem po najechaniu kursorem.
* **Licznik czasu aktywności** – wybierz jeden z trzech trybów:
  * **Brak** – status wyświetla się bez zegara,
  * **Czas od startu** – liczy czas od momentu kliknięcia *START* (z możliwością dodania przesunięcia w minutach, np. aby status wyglądał, jakby trwał już od jakiegoś czasu),
  * **Odliczanie do końca** – odlicza czas w dół przez podaną liczbę minut.
* **Zapisywanie domyślnego Application ID** – zapisz swoje ID raz, aby w przyszłości wstawiać je jednym kliknięciem.
* **Automatyczny zapis konfiguracji** – wszystkie wpisane teksty, linki i ustawienia zapisują się automatycznie w pliku `settings.json` obok programu.
* **Motyw ciemny i jasny** – wygodny przełącznik wyglądu w prawym górnym rogu okna.

## Jak uruchomić i używać?

1. Pobierz program i zrób dla niego folder razem z `/graphics` (tam będą tworzyć się pliki).
2. Upewnij się, że masz uruchomioną aplikację **Discord** na komputerze.
3. Uruchom plik **`Discord Rich Presence - Kwiatek.exe`**.
4. Wejdź na [Discord Developer Portal](https://discord.com/developers/applications), utwórz nową aplikację (jej nazwa będzie wyświetlana jako tytuł gry/aktywności na Discordzie) i skopiuj **Application ID**.
5. Wklej skopiowane ID w polu **Aplikacja** *(możesz kliknąć „Zapisz domyślne ID”, aby program je zapamiętał)*.
6. Wpisz treść statusu, opcjonalnie dodaj grafiki i wybierz tryb licznika czasu.
7. Kliknij **START / AKTUALIZUJ**, aby włączyć lub odświeżyć status.
8. Gdy zechcesz wyłączyć status, kliknij **STOP** lub zamknij program.

## Uwagi

* Program może być flagowany przez antywirusy, czasem może to wymagać wyłączenie ochrony antywirusowej.
* Przy pierwszym uruchomieniu lub zmianie ustawień program automatycznie utworzy w swoim folderze plik `settings.json`, w którym przechowuje Twoje dane.
* W czasie aktywności można wprowadzać wartości z kropką (np. 1.4).
* Program łączy się wyłącznie lokalnie z uruchomionym klientem Discorda na Twoim komputerze.
* Program po zwykłym zamknięciu minimalizuje się do pasku zadań, należy go wyłączyć w pełni.
