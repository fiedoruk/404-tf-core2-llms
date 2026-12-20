<div align="center">

# 🧊 Kiara AI Limits — M5Stack Core2

**Kostka, która pokazuje limity Codex / Claude Code / Gemini na cały ekran.**
**Powstała w 100% zdalnie w Muse — od pomysłu, przez kod i GUI, po wydania i aktualizacje OTA zarządzane z rozmowy.**

> Piszę do AI „aktualizuj" — i kostka na biurku sama pobiera nowy firmware.
> Cała aplikacja powstała w rozmowie, bez otwierania IDE.

![version](https://img.shields.io/badge/wersja-0.9.7-blue) ![platform](https://img.shields.io/badge/platforma-M5Stack%20Core2-orange) ![screen](https://img.shields.io/badge/ekran-320%C3%97240-green)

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

SHA256 firmware 0.9.7: `85cb3e3849dee17682ab587ef2494d347d01ac877e43e7cc74ba0e2ebad2ebf2`

## Changelog

### 0.9.7 — 2026-12-20
Poprawka po teście fizycznym: rotacja, QR, nawigacja.

### 0.9.6 — 2026-12-20
Wybór języka PL/EN przy konfiguracji.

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

Projekt testowy, nie usługa publiczna. Pierwszy test fizyczny 2026-12-20: kostka działa, poprawki w 0.9.7.
Kod, warsztat i materiały marketingowe w prywatnym repo autora.

---

# 🧊 Kiara AI Limits — M5Stack Core2 (EN)

**A desk cube that shows your Codex / Claude Code / Gemini limits on the whole screen.**
**Built 100% remotely in Muse — from idea, code and GUI to releases and OTA updates managed from a chat.**

> I write "update" to an AI — and the cube on my desk downloads new firmware by itself.
> The whole app was created in a conversation, without opening an IDE.

More projects by the author: **[404.tf](https://404.tf)**

## What it shows

- Three columns of cubes filling the screen: the tighter 5H/7D window as hero
- Plan, % remaining, data age, resets, accounts sorted by tightness
- Screens: overview, provider, facts, Ask AI, Security, About, settings, Energy, Pomodoro
- Touch and scrolling, rotate the cube for the next screen, ambient mode, auto-dim
- Smartphone panel over the cube's WiFi, 3-step setup, one-button Codex/Claude connect

## Install (once)

1. Flash the merged firmware (offset 0x0) via WebSerial, e.g. esp32ai.me/install.
2. Join the cube WiFi (QR and random password on screen), pick your home WiFi.
3. Set a panel password, connect Codex/Claude or use demo mode.

## Updates

Auto-update is off by default — you enable it consciously in the panel.
The cube verifies the SHA256 of each release from this repo and installs it itself.

SHA256 firmware 0.9.7: `85cb3e3849dee17682ab587ef2494d347d01ac877e43e7cc74ba0e2ebad2ebf2`

## Changelog

### 0.9.7 — 2026-12-20
Fix after physical test: rotation, QR, navigation.

### 0.9.6 — 2026-12-20
PL/EN language choice at setup.

### 0.9.5 — 2026-12-20
Energy tab and Pomodoro, Core2 sensors.

### 0.9.4 — 2026-12-20
Smartphone panel: status, quick settings, disconnect accounts, 404.tf.

### 0.9.3 — 2026-12-20
Configuration simplifications after an audit of every step and endpoint.

### 0.9.2 — 2026-12-20
Tighter-window hero, ambient mode, auto-dim, WiFi reconnect.

### 0.9.1 — 2026-12-20
Security scan, auto-OTA off by default, novice UX.

### 0.9.0 — 2026-12-20
Full touch, IMU rotation, About and Security screens.

### 0.8.0 / 0.7.0 — 2026-12-20
Code and ESP32 performance QC; auto-OTA, cube-philosophy GUI, Ask AI.

## Muse resources

The whole app was built remotely in Muse. Free weekly Muse limit usage:
5% at the 0.7.0 release, 10% on the afternoon of 2026-12-20 after further
releases, scans and agent evaluations. Muse reports usage as a percentage
of the allowance, not a token count.

## Share

Know someone burning Codex/Claude/Gemini limits? Send them this repo
or [404.tf](https://404.tf).

## Status

Experimental project, not a public service. First physical test 2026-12-20: cube works, fixes in 0.9.7.
Source, workshop and marketing materials live in the author's private repo.
