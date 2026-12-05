<!-- header:start -->
<h1 align="center">Gothic Remake Save Explorer</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/gothic-save-explorer"><img src="docs/readme/icon.png" alt="Gothic Remake Save Explorer" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Otwiera zapisy Gothic 1 Remake i pokazuje cały stan gry – postać, ekwipunek, zadania, NPC i reputację – a w trybie edytora pozwala go bezpiecznie zmienić.</strong><br>
  <em>Opens Gothic 1 Remake saves and shows the whole game state – character, inventory, quests, NPCs and reputation – and lets you change it safely in editor mode.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/gothic-save-explorer"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/gothic-remake-save-explorer?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Eksplorator zapisów z najnowszym zapisem i podsumowaniem postaci" width="860">
</p>
<!-- header:end -->

Nieoficjalny, lokalny eksplorator zapisów dla **Gothic 1 Remake**. Automatycznie wykrywa katalog zapisów, wyciąga z nich możliwie pełny obraz stanu gry i pokazuje go w czytelnym, dwujęzycznym (PL/EN) interfejsie — bez modyfikowania oryginalnych plików. Osobny tryb edytora pozwala świadomie zmieniać dane, ale zawsze na kopii, dokładanej jako nowy slot zapisu.

Projekt nie jest afiliowany z Alkimia Interactive ani THQ Nordic.

## Eksplorator

- automatyczne wykrywanie `%LOCALAPPDATA%\G1R\Saved\SaveGames`, ręczna zmiana katalogu, monitoring zmian w czasie rzeczywistym,
- widoki **listy i kafelków** dla zapisów, ekwipunku, NPC i kompendium,
- profile, rozdział, mapa, poziom trudności, czas gry, autentyczne SHA-1 i miniatury zapisów,
- atrybuty postaci (odkrywane generycznie z zapisu, nie tylko lista podstawowa), pozycja w świecie z najbliższą lokacją,
- pełny ekwipunek, umiejętności, aktywne/ukończone zadania wraz z opisami,
- pełna lista NPC świata z relacją, stanem zdrowia i ekwipunkiem, lista handlarzy z ich stokiem,
- przestępstwa i reputacja wobec frakcji, kompendium (bestiariusz i lokacje),
- dziennik zdarzeń pamięci i wiedzy dialogowej postaci, stan fabuły i flagi scenariusza,
- tryb zaawansowany — generyczne przeszukiwanie surowych właściwości zapisu,
- **Statystyki**: wykres poziomu i czasu gry w czasie, reputacja frakcji, porównywarka dwóch zapisów (co się zmieniło),
- eksport danych do JSON/CSV — appka nigdy nie kopiuje plików zapisu, jedyną drogą wyjścia jest eksport.

## Tryb edytora

Osobna sekcja aplikacji do świadomej edycji zapisu: atrybuty, teleportacja (wyszukiwarka miejsc), ekwipunek (zmiana ilości, dodawanie, usuwanie), umiejętności, stan zadań, relacje z NPC (w tym wskrzeszanie), stok handlarzy, wybaczanie przestępstw frakcjom, rozdział fabuły, oraz tryb zaawansowany do edycji dowolnej surowej właściwości zapisu.

Każda zmiana trafia do kolejki, a zapis odbywa się dopiero po kliknięciu „Zapisz jako nowy zapis”:

1. edycje zapisywane są do tymczasowej kopii — oryginalny plik nigdy nie jest otwierany do zapisu,
2. kopia jest niezależnie zwalidowana (pełny odczyt zwrotny),
3. dopiero wtedy zostaje dołożona jako nowy, osobny slot `G1R-XXX.sav` w katalogu zapisów wybranego profilu.

## Instalacja i aktualizacje

Instalator `Gothic-Remake-Save-Explorer-Setup-X.Y.Z.exe` można pobrać ze strony [redzikowski.com/portfolio/gothic-save-explorer](https://redzikowski.com/portfolio/gothic-save-explorer). Program instaluje się w `Program Files`, więc instalator prosi o zgodę administratora. Przy starcie aplikacja sprawdza na redzikowski.com, czy jest nowsza wersja, i pokazuje pasek z przyciskiem **Zainstaluj**: instalator jest pobierany i uruchamiany po cichu w folderze poprzedniej instalacji, a po aktualizacji aplikacja uruchamia się ponownie. Gdy zgoda administratora zostanie odrzucona, aplikacja zostaje otwarta i pokazuje komunikat.

## Nazwy po polsku

Nazwy przedmiotów, NPC, questów i lokacji są tłumaczone przez łańcuch źródeł: jeśli gra jest zainstalowana lokalnie, aplikacja odczytuje jej własny (zaszyfrowany) plik lokalizacji i pokazuje autentyczny polski tekst; w innym wypadku korzysta z bundlowanego słownika angielskiego, a na końcu z uczłowieczonego identyfikatora. Interfejs (przyciski, nagłówki) ma osobny przełącznik PL/EN w Ustawieniach.

## Bezpieczeństwo

Tryb eksploratora otwiera pliki gry wyłącznie do odczytu i nigdy ich nie kopiuje ani nie nadpisuje — jedyną drogą wyjścia danych jest jawny eksport JSON/CSV. Renderer Electron działa z `contextIsolation`, bez dostępu do Node.js; operacje plikowe przechodzą przez wąski preload API, a każda ścieżka pliku jest weryfikowana względem wybranego katalogu zapisów.

Tryb edytora nigdy nie modyfikuje oryginalnego pliku — pracuje na tymczasowej kopii, którą niezależnie waliduje przed dołożeniem jako nowy slot. Aplikacja nie czyta pamięci procesu gry.

## Licencja

[MIT](LICENSE)

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/windows.png" alt="Gothic Remake Save Explorer – Windows" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/gothic-save-explorer">redzikowski.com/portfolio/gothic-save-explorer</a></p>
<!-- posters:end -->
