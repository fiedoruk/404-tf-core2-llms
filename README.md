<div align="center">

# 🧊 Kiara AI Limits — M5Stack Core2

**Kostka, która pokazuje limity Codex / Claude Code / Gemini na cały ekran.**
**Powstała w 100% zdalnie w Muse — od pomysłu, przez kod i GUI, po wydania i aktualizacje OTA zarządzane z rozmowy.**

> Piszę do AI „aktualizuj" — i kostka na biurku sama pobiera nowy firmware.
> Cała aplikacja powstała w rozmowie, bez otwierania IDE.

![version](https://img.shields.io/badge/wersja-0.9.5-blue) ![platform](https://img.shields.io/badge/platforma-M5Stack%20Core2-orange) ![screen](https://img.shields.io/badge/ekran-320%C3%97240-green)

Więcej projektów autora: **[404.tf](https://404.tf)**

</div>

## Co pokazuje

- Trzy kolumny kostek na cały ekran: ciaśniejsze okno 5H/7D jako hero
- Plan, % zostało, wiek danych, resety, sortowanie kont
- Ekrany: przegląd, provider, ciekawostki, Zapytaj AI, Bezpieczeństwo, About, ustawienia
- Dotyk i przewijanie, obrót kostki = następny ekran, ambient i auto-dim
- Panel na smartfonie po WiFi kostki, konfiguracja w 3 krokach

## Instalacja (raz)

1. Wgraj firmware merged (offset 0x0) przez WebSerial, np. esp32ai.me/install.
2. Połącz telefon z WiFi kostki (QR i losowe hasło na ekranie), wybierz domowe WiFi.
3. Ustaw hasło panelu, połącz abonament Codex/Claude przyciskiem albo tryb demo.

## Aktualizacje

Auto-aktualizacja domyślnie wyłączona — włączasz ją świadomie w panelu.
Kostka weryfikuje SHA256 wydania z tego repo i instaluje je sama.

SHA256 firmware 0.9.5: `9c31004f6b3c39a1bd905609511ddefa0544e033bd92ce0d21cf9cf83356e5cb`

## Changelog

### 0.9.5 — 2026-12-20
Zakładka Energia i Pomodoro, czujniki Core2.

### 0.9.4 — 2026-12-20
Panel smartfonowy: status, szybkie ustawienia, rozłącz konta, 404.tf.

### 0.9.3 — 2026-12-20
Uproszczenia konfiguracji po audycie etapów i endpointów.

### 0.9.2 — 2026-12-20
Hero ciaśniejszego okna, ambient, auto-dim, reconnect WiFi.

### 0.9.1 — 2026-12-20
Skan bezpieczeństwa, auto-OTA domyślnie wyłączona, UX nowicjusza.

### 0.9.0 — 2026-12-20
Pełny dotyk, obrót IMU, About i Bezpieczeństwo.

### 0.8.0 / 0.7.0 — 2026-12-20
QC kodu i wydajności; auto-OTA, GUI filozofii kostki, Zapytaj AI.

## Zasoby Muse

Cała aplikacja powstała zdalnie w Muse. Zużycie darmowego limitu
tygodniowego Muse: 5% przy wydaniu 0.7.0, 10% po południu 2026-12-20
po kolejnych wydaniach, skanach i ocenach agentami. Muse raportuje
zużycie procentem limitu, nie liczbą tokenów.

## Udostępnij

Znasz kogoś, kto pali limity Codex/Claude/Gemini? Wyślij mu to repo
albo [404.tf](https://404.tf).

## Status

Projekt testowy, nie usługa publiczna. Firmware bez testu na fizycznej
kostce po stronie wydania — pierwsze wgranie jest po stronie użytkownika.
Kod, warsztat i materiały marketingowe w prywatnym repo autora.
