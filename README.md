<div align="center">

# 🧊 Kiara AI Limits — M5Stack Core2

**Kostka, która pokazuje limity Codex / Claude Code / Gemini na cały ekran.**
**Powstała w 100% zdalnie w Muse — od pomysłu, przez kod i GUI, po wydania i aktualizacje OTA zarządzane z rozmowy.**

> Piszę do AI „aktualizuj" — i kostka na biurku sama pobiera nowy firmware.
> Cała aplikacja powstała w rozmowie, bez otwierania IDE.

![version](https://img.shields.io/badge/wersja-0.9.2-blue) ![platform](https://img.shields.io/badge/platforma-M5Stack%20Core2-orange) ![screen](https://img.shields.io/badge/ekran-320%C3%97240-green)

</div>

## Co pokazuje

- Trzy kolumny kostek na cały ekran: ciaśniejsze okno 5H/7D jako hero, drugie okno obok
- Plan, % zostało, wiek danych, reset obu okien, sortowanie kont od najciaśniejszego
- Ekrany: przegląd, provider, ciekawostki, Zapytaj AI, Bezpieczeństwo, About, ustawienia
- Dotyk: swipe i przewijanie; obrót kostki = następny ekran; tryb ambient i auto-dim
- Konfiguracja dla każdego: QR → panel → 3 kroki; połączenie abonamentu Codex/Claude przyciskiem

## Instalacja (raz)

1. Wgraj firmware merged (offset 0x0) przez WebSerial, np. esp32ai.me/install, albo esptool.
2. Połącz telefon z WiFi kostki (QR i losowe hasło na ekranie), wybierz domowe WiFi w panelu.
3. Ustaw hasło panelu, połącz abonament albo wybierz tryb demo/feed.

## Aktualizacje

Auto-aktualizacja jest domyślnie wyłączona — włączasz ją świadomie w panelu.
Kostka sprawdza to repo, weryfikuje SHA256 wydania i instaluje je sama.
Błąd aktualizacji = stara wersja działa dalej.

## Pliki wydania

| Plik | Opis |
|---|---|
| `version.txt` | bieżąca wersja firmware |
| `manifest.txt` | lista części, wersja i SHA256 |
| `part-*` | firmware aplikacji w częściach base64 (do OTA) |

SHA256 firmware 0.9.2: `fc1cf7a10350752729cfe21714ee0d12dc58990736039fd947fc54ce5a6751af`

Kod źródłowy, warsztat i materiały marketingowe są w prywatnym repo autora.

## Changelog

### 0.9.2 — 2026-12-20
Hero ciaśniejszego okna, sortowanie kont, wiek danych, tryb ambient,
auto-dim, reconnect WiFi z powrotem AP.

### 0.9.1 — 2026-12-20
Skan bezpieczeństwa: przypięte CA w OTA, obowiązkowy SHA256,
losowe hasło AP, obowiązkowe hasło panelu, reset fabryczny,
auto-OTA domyślnie wyłączona, poprawki UX nowicjusza.

### 0.9.0 — 2026-12-20
Pełny dotyk i przewijanie, obrót IMU, ekrany About i Bezpieczeństwo.

### 0.8.0 — 2026-12-20
QC kodu i wydajności ESP32, materiały marketingowe w warsztacie.

### 0.7.0 — 2026-12-20
Auto-OTA z tego repo, GUI filozofii kostki, połączenie abonamentu
przyciskiem, Zapytaj AI, panel konfiguracji w 3 krokach.

## Zasoby

Cała aplikacja powstała zdalnie w Muse. Zużycie limitu Muse na dzień
wydania 0.7.0: 5% darmowego limitu tygodniowego. Muse raportuje zużycie
procentem limitu, nie liczbą tokenów.

## Udostępnij

Znasz kogoś, kto pali limity Codex/Claude/Gemini i sprawdza je w trzech
panelach? Wyślij mu to repo. Kostka pokazuje wszystko jednym rzutem oka,
a aktualizuje się sama z tego repo.

## Status

Projekt testowy, nie usługa publiczna. Firmware nie był jeszcze testowany
na fizycznej kostce przez autora wydania — pierwsze wgranie i test na
sprzęcie są po stronie użytkownika.
