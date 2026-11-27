# Licznik Żabka – poprawka ikony PWA

Wgraj zawartość tego folderu do głównego katalogu repozytorium GitHub `Kalkulator`, zastępując istniejący `index.html` oraz pliki PWA.

Wymagana struktura:
- index.html
- manifest.json
- service-worker.js
- icons/icon-192.png
- icons/icon-512.png
- icons/icon-512-maskable.png
- icons/apple-touch-icon.png

GitHub Pages powinno być ustawione na branch `main`, folder `/(root)`.

Po opublikowaniu:
1. Otwórz stronę aplikacji w Chrome (Android) lub Safari (iPhone).
2. Jeśli aplikacja była już zainstalowana, usuń jej starą ikonę/aplikację z ekranu telefonu.
3. Zamknij kartę, otwórz ponownie stronę i zainstaluj aplikację ponownie.
4. Jeśli ikona nadal jest stara, wyczyść dane witryny dla tej strony i spróbuj ponownie.

Kod kalkulatora i jego logika zostały zachowane; dodano metadane PWA, manifest, lokalne ikony i rejestrację Service Workera.
