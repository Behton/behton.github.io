# Behton

Osobista strona i blog w Astro.

- Zmień wstęp w `src/pages/index.astro` i biogram w `src/pages/about.astro`.
- Skopiuj wpis z `src/content/blog` do nowego pliku Markdown w tym samym katalogu. Nazwa pliku bez rozszerzenia będzie częścią adresu. Uzupełnij tytuł, opis, kategorię, datę w formacie RRRR-MM-DD i treść. Wszystkie wpisy są publiczne po wdrożeniu, również te z przyszłą datą.
- Przed pierwszą publikacją zastąp przykładowe wpisy własnymi lub usuń je.

## Lokalnie

Użyj Node.js 26 i `npm ci`. Podgląd uruchom poleceniem `npm run dev -- --background` i zatrzymaj przez `npm run dev -- stop`. Polecenie `npm run build` generuje katalog `dist`.

## GitHub Pages

W repozytorium Behton/behton.github.io wybierz **Settings → Pages → Build and deployment → Source → GitHub Actions**. Po wysłaniu zmian na gałąź main workflow z pliku `.github/workflows/pages.yml` zbuduje i opublikuje stronę pod adresem https://behton.github.io/. Stan wdrożenia sprawdzisz w zakładce Actions.