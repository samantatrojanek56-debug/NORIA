# NORIA — pierwsza wersja PWA

## Uruchomienie
1. Rozpakuj archiwum.
2. Umieść zawartość folderu na hostingu obsługującym statyczne strony i HTTPS (np. GitHub Pages).
3. Otwórz adres w Chrome na Androidzie lub Safari na iPhonie.
4. Wybierz „Dodaj do ekranu głównego” / „Zainstaluj aplikację”.

Możesz też testować lokalnie przez serwer deweloperski, np. `python -m http.server 8000`, a następnie wejść na `http://localhost:8000`. PWA i service worker wymagają HTTPS albo localhost.

## Dane i prywatność
Dane są przechowywane lokalnie w IndexedDB przeglądarki. Nie ma logowania, zewnętrznej bazy ani wysyłania wpisów na serwer. Przycisk strzałki w górę eksportuje kopię JSON; strzałka w dół pozwala importować kopię. Import zastępuje aktualne dane.

## Zakres
Dziś, Cele (z lokalnymi regułami proponowania etapów), Nawyki, Postępy, Dziennik, plan roczny, eksport/import JSON.
