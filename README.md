<div align="center">

# 🧊 Kiara AI Limits — M5Stack Core2

**Kostka, która pokazuje limity Codex / Claude Code / Gemini na cały ekran.**
**Powstała w 100% zdalnie w Muse — od pomysłu, przez kod i GUI, po wydania i aktualizacje OTA zarządzane z rozmowy.**

![version](https://img.shields.io/badge/wersja-0.7.0-blue) ![platform](https://img.shields.io/badge/platforma-M5Stack%20Core2-orange) ![screen](https://img.shields.io/badge/ekran-320%C3%97240-green)

</div>

## Co pokazuje

- Trzy kolumny kostek na cały ekran: zużycie okna 5H i pas 7D dla każdego konta
- Plan, % zostało, reset 5H i 7D, czerwień przy limicie
- Ekrany: przegląd, provider, ciekawostki, Zapytaj AI (LLM), ustawienia
- Konfiguracja dla każdego: QR → panel → 3 kroki; połączenie abonamentu Codex/Claude jednym przyciskiem

## Instalacja (raz)

1. Wgraj firmware merged (offset 0x0) przez WebSerial, np. esp32ai.me/install, albo esptool.
2. Połącz telefon z WiFi kostki (QR na ekranie ustawień), wybierz domowe WiFi w panelu.
3. Połącz abonament albo wybierz tryb demo/feed.

## Aktualizacje

Kostka sama sprawdza to repo przy starcie i co 6 godzin. Nowsza wersja
w `version.txt` = automatyczne pobranie części firmware wg `manifest.txt`,
instalacja i restart. Błąd aktualizacji = stara wersja działa dalej.

## Pliki wydania

| Plik | Opis |
|---|---|
| `version.txt` | bieżąca wersja firmware |
| `manifest.txt` | lista części firmware |
| `part-*` | firmware aplikacji w częściach base64 (do OTA) |

SHA256 firmware 0.7.0: `fa4be3399db6ec7322ac01a025c51d58bae3c999f88ab65b2bfb9a145eb20869`

Kod źródłowy i warsztat projektu są w prywatnym repo autora.

## Changelog

### 0.7.0 — 2026-12-20
- Auto-OTA z tego repo: kostka sama pobiera i instaluje nowe wersje
- GUI filozofii kostki na wszystkich ekranach
- Połączenie abonamentu Codex/Claude jednym przyciskiem (OAuth)
- Zapytaj AI na kostce, panel konfiguracji w 3 krokach

### Zasoby
Cała aplikacja powstała zdalnie w Muse. Zużycie limitu Muse na dzień
wydania 0.7.0: 5% darmowego limitu tygodniowego (wraz z pozostałą pracą
od 2026-12-08). Muse raportuje zużycie procentem limitu, nie liczbą tokenów.
