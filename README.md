# Assembly IDE — strona pobierania

W katalogu znajdują się `index.html` oraz odpowiadający mu plik `AssemblyIDE.exe`. Strona pobiera plik z tej samej lokalizacji, więc nie zawiera fikcyjnego ani tymczasowego adresu.

## Publikacja w GitHub Pages

Najprostszy wariant dla tego statycznego projektu to publiczne repozytorium GitHub z plikami `index.html` i `AssemblyIDE.exe` w katalogu publikacji:

1. Utwórz repozytorium i dodaj oba pliki z tego katalogu.
2. W ustawieniach repozytorium otwórz **Pages** i wybierz publikowanie z gałęzi `main` oraz katalogu głównego.
3. Po opublikowaniu otwórz wygenerowany adres `https://…github.io/…` i sprawdź, czy strona oraz pobieranie działają.
4. W ustawieniach Pages włącz wymuszanie HTTPS.

GitHub Pages obsługuje HTTPS. Limit opublikowanej strony wynosi 1 GB; ten zestaw ma około 12 MB. Jeśli później plik będzie częściej aktualizowany, można przechowywać plik `.exe` jako asset wydania GitHub Release i zmienić `href` przycisku na dokładny adres pobierania z tego wydania.

## Weryfikacja pliku

- Produkt: Assembler IDE 1.1.0
- Rozmiar: 12 402 916 B
- SHA-256: `FCB780804386E69D0D8D10E62B860397969FB9CD4776C4B50D6AE0F9E065D07B`
- Podpis Authenticode: brak

Suma kontrolna jest wyświetlana również na stronie, aby odbiorcy mogli porównać pobrany plik. Brak podpisu cyfrowego oznacza, że system Windows może ostrzec o nieznanym wydawcy.
