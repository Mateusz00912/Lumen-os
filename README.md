Lumen OS

Własny system w stylu Meta Horizon OS dla telefonu włożonego w gogle VR Box. Działa w całości w przeglądarce, w jednym pliku HTML. Bez instalacji, bez aplikacji z Google Play.

Uruchom: https://mateusz00912.github.io/Lumen-os/vr_os.html

Co potrafi

• Dwa obrazy obok siebie (widok stereo) z korekcją zniekształcenia soczewek, regulacją rozstawu oczu (IPD) i jakością obrazu.
• Sterowanie dłońmi przez kamerę telefonu (MediaPipe Hand Landmarker): wskazywanie, klikanie szczypnięciem, chwytanie i przesuwanie okien, ikon i docka, skalowanie okna dwiema rękami.
• Menu główne w stylu Horizon: dock z aplikacjami, biblioteka aplikacji, okna szklane z możliwością przesuwania, zmiany rozmiaru i przybliżania/oddalania.
• Rozruch z samouczkiem: krótki, interaktywny poradnik, jak używać rąk.
• Aplikacje wewnątrz systemu (otwierają się w nim, nie w telefonie):
Ustawienia, Aparat, Galeria, Notatki (z dyktowaniem), Rysowanie, Ping-pong, Pogoda, Zegar (ze stoperem), Info/Diagnostyka.
• Motywy świata: jezioro, zachód słońca, kosmos, zorza.
• Śledzenie głowy czujnikami telefonu, z wyśrodkowaniem widoku.
• Automatyczna jakość obrazu: system sam dopasowuje rozdzielczość do FPS.
• Sterowanie zapasowe: spojrzenie (dwell), mysz/klawiatura i pad.
• Zapamiętywanie układu, ustawień, notatek i zdjęć (pamięć przeglądarki).
• PWA: po pierwszym wejściu można dodać do ekranu głównego i uruchamiać pełnoekranowo.
• Języki: polski i angielski.

Jak używać

1. Otwórz link w Chrome na telefonie (nie w podglądzie pliku ani w oknie innej aplikacji).
2. Wybierz język, tryb stereo, sterowanie i kamerę, potem naciśnij START.
3. Zezwól na aparat i czujniki ruchu.
4. Poczekaj na odliczanie, włóż telefon w gogle (poziomo) i postępuj według samouczka.

Gesty

Gest
Działanie
Wskazanie dłonią
kursor
Szczypnięcie kciuka i palca wskazującego
klik / chwyć
Szczypnięcie i ruch
przesuwanie okien i ikon
Dwie dłonie na jednym oknie
skalowanie okna
Otwarta, nieruchoma dłoń przez ok. 1 s
przywołanie docka

Wymagania i wskazówki

• Telefon z Androidem, Chrome, kamera tylna i czujniki orientacji.
• Strona musi być serwowana przez HTTPS (np. GitHub Pages). Plik otwarty lokalnie nie dostanie dostępu do kamery.
• Pierwsze uruchomienie wymaga internetu: biblioteki (Three.js, MediaPipe) i model dłoni ładują się z sieci.
• Dobre oświetlenie i dłoń w całości w kadrze, ok. 30 cm od kamery.
• Gdy obraz jest zbyt wolny: włącz Tryb wydajności w Ustawieniach albo zmniejsz jakość obrazu.
• Przy problemach z rękami otwórz Ustawienia → Diagnostyka. Pokaże stan kamery, modelu i liczbę wykrytych dłoni.

Pliki

Plik
Rola
vr_os.html
cały system
sw.js
tryb offline (service worker)
manifest.json
ustawienia PWA
icon-192.png, icon-512.png
ikony aplikacji

Technologie

Three.js (renderowanie 3D i stereo), MediaPipe Tasks Vision (śledzenie dłoni), Web Audio, WebXR-niezależne śledzenie głowy przez deviceorientation, localStorage, Service Worker.

Status

Projekt w rozwoju, testowany na prawdziwych goglach. Pomysły na dalej: sterowanie telefonem jako pilotem, prawdziwy podgląd świata z kamery (passthrough), własne gry 3D, więcej języków.
