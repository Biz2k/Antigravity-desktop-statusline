# Antigravity Desktop Statusline

🌐 [🇬🇧 English](README.md) | **🇩🇪 Deutsch** | [🇫🇷 Français](README.fr.md) | [🇨🇳 中文](README.zh.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.ua.md)

[![Version](https://img.shields.io/badge/version-v1.5.1-2f7de1.svg)](https://github.com/Biz2k/Antigravity-desktop-statusline/releases/tag/v1.5.1)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6.svg)](https://github.com/Biz2k/Antigravity-desktop-statusline)
[![Target](https://img.shields.io/badge/Google%20AntiGravity-2.0%2B-orange.svg)](https://antigravity.google)
[![Zero Dependencies](https://img.shields.io/badge/npm%20dependencies-0-10b981.svg)](package.json)

**Eine schlanke Statusleiste ohne externe Abhängigkeiten direkt über dem Chat-Eingabefeld in Google AntiGravity 2.0 Desktop** — inspiriert von Claude Codes `desktop-statusline`.

![Antigravity Desktop Statusline — Deutsche Oberfläche](assets/preview-de.png)

---

## ✨ Funktionen

1. **Live-Kontextfenster-Anzeige (`Kontext`)**
   - Liest das lokale Transkript des aktiven Gesprächs (`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`) in Echtzeit mit inkrementellem `mtime` + `size` Caching.
   - Zeigt die exakt verbrauchten Tokens im Verhältnis zum Kontextfenster des Modells (`512K` für Gemini 4 Neon, `1M` für Gemini 4 Carbon / Argon / Hydrogen / Gemini 3.x / Claude 5.5, `200K` für Claude 4.6, `128K` für GPT-OSS).
   - Zeigt den automatischen **Komprimierungszähler** (mit sofortigem Zurücksetzen bei `CHECKPOINT`), einen stets sichtbaren klickbaren **`/compact`-Button** (löst AntiGravitys `/compact`-Befehl direkt aus oder kopiert ihn sicher, falls ein Entwurf im Eingabefeld steht), die **Prompt-Cache-Trefferquote** (`Cache 99%`), ein optionales **Modell-Badge** (standardmäßig ausgeblendet), das **Abo-Badge** (`Pro` / `Ultra` / `Free`, ohne E-Mail zu lesen oder zu speichern) sowie aktive **parallele/Subagent-Sitzungen** (`+N`).
   - Jedes Element in beiden Zeilen lässt sich in den Einstellungen einzeln ein- oder ausblenden.

2. **5-Stunden- & Wochenkontingent-Anzeigen (`5 Std.` / `Woche`)**
   - Synchronisiert die Kontingente (`5 Std.` & `Woche`) automatisch alle 90 Sekunden und per `↻` direkt über den lokalen AntiGravity-IDE-Daemon (`~/.gemini/antigravity/daemon/hub_*.json`) — **ohne „Einstellungen → Modelle“ öffnen zu müssen** — mit Live-Countdown (`↻ 3h 42m (04:08)`, `↻ 6T 22h`) sowie **Verbrauchsrate (Burn Rate) & Prognose** im 5-Stunden-Tooltip.
   - **Dynamische gleichbreite Balken**: Ein `ResizeObserver`-Layout hält die Balken für `5 Std.` und `Woche` exakt gleich lang, skaliert fließend mit der Fensterbreite und bricht nur bei sehr schmalen Fenstern um.
   - Individuelle **Gelb-/Rot-Schwellenwerte** für jeden Indikator (**Kontext**, **Cache (`<`)**, **5 Std.**, **Woche**).

3. **Null Abhängigkeiten, eigenständige Injektion, Auto-Update, SSE & Shadow DOM**
   - Reines Node.js ESM/CJS (`>= 18`) — **keine `npm`-Pakete und keine Drittanbieter-Mods erforderlich** (eingebauter `app.asar`-Patcher mit Backup, SHA-256-Integritätsberechnung und automatischer Selbstheilung nach AntiGravity-Updates; funktioniert nahtlos auch zusammen mit `antigravity-features-v2`).
   - Läuft als leichtgewichtiger MCP-Stdio-Server (`antigravity-statusline` mit den Tools `get_statusline_metrics` und `get_usage_summary`) + lokaler HTTP/SSE-Server auf `127.0.0.1:39229` mit `fs.watch` Live-Push.
   - Isoliert im **Shadow DOM**, sodass externe DOM-Übersetzer die Beschriftungen nicht überschreiben, während alle Dark/Light-Theme-Variablen von AntiGravity automatisch übernommen werden.
   - Integrierter Sprachumschalter **`EN | DE | FR | ZH | RU | UA`** (**Englisch** als Standard), integriertes **GitHub-Auto-Update** mit grünem Indikatorpunkt auf `⚙` und sofort wirksame Einstellungen.
   - Beim Überfahren erscheinen rechts oben die Bedienelemente: **Aktualisieren (`↻`)**, **Einklappen (`▾`)** und **Einstellungen (`⚙`)**.

---

## ⚙️ Einstellungsmenü (`⚙`)

Klicken Sie beim Überfahren rechts oben auf **`⚙`**, um die Sprache umzuschalten (`EN | DE | FR | ZH | RU | UA`), im Abschnitt **Ein- / Ausblenden** jedes einzelne Element zu steuern (`Kontext`, `Kompr.`, `/compact`, `Cache`, `Modell`, `Abo`, `5 Std.`, `Woche`), individuelle **Gelb-/Rot-Schwellenwerte** festzulegen (sofort aktiv), das **Auto-Update** zu steuern oder manuell nach Updates zu suchen und den Synchronisierungsstatus einzusehen:

![Antigravity Desktop Statusline — Einstellungen (DE)](assets/settings-de.png)

Alle Einstellungen werden automatisch in `~/.antigravity-statusline/config.json` gespeichert:

| Option | Standard | Beschreibung |
| :--- | :--- | :--- |
| `enabled` | `true` | Statusleiste ein- oder ausblenden |
| `lang` | `"en"` | Sprache der Oberfläche: `"en"`, `"de"`, `"fr"`, `"zh"`, `"ru"` oder `"uk"` (`EN \| DE \| FR \| ZH \| RU \| UA`) |
| `collapsed` | `false` | Kompakter einzeiliger Zusammenfassungsmodus |
| `showFirstRow` | `true` | 1. Zeile (`Kontext`-Anzeige) ein- oder ausblenden |
| `showCompacts` | `true` | Komprimierungszähler ein- oder ausblenden |
| `showCompactBtn` | `true` | Klickbaren `/compact`-Button ein- oder ausblenden |
| `showCache` | `true` | Prompt-Cache-Trefferquote (`Cache XX%`) anzeigen |
| `showModelBadge` | `false` | Kompaktes Modell-Badge (`Neon`, `Opus 4.6` usw.) ein- oder ausblenden |
| `showPlanBadge` | `true` | Abo-Badge (`Pro`, `Ultra`, `Free`) ein- oder ausblenden |
| `showFiveHour` | `true` | `5 Std.`-Kontingentanzeige ein- oder ausblenden |
| `showWeekly` | `true` | `Woche`-Kontingentanzeige ein- oder ausblenden |
| `autoUpdate` | `true` | Neue GitHub-Releases automatisch im Hintergrund laden und installieren |
| `thresholds` | `80/95`, Cache `50/20` | Gelb-/Rot-Schwellenwerte (%) pro Metrik für `context`, `cache` (`<`), `fiveHour` und `weekly` |

---

## ⚡ Schnellinstallation

### Voraussetzungen
- **Node.js 18+** ([nodejs.org](https://nodejs.org/))
- **Google AntiGravity 2.0 Desktop**
- **Keine Drittanbieter-Mods nötig:** `install.cjs` patcht AntiGravitys `app.asar` direkt im Standalone-Modus (mit `app.asar.bak`-Backup und SHA-256-Integrität). Falls [`antigravity-features-v2`](https://github.com/WiseYaroslav28/antigravity-features-v2) bereits installiert ist, erfolgt die Einbindung nahtlos über `localization_injected.js` (mit `--standalone` lässt sich das direkte Patchen von `app.asar` erzwingen).

### Windows (PowerShell — Einzeiler)
```powershell
irm https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/install.ps1 | iex
```

### macOS / Linux (Bash — Einzeiler)
```bash
curl -fsSL https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/install.sh | bash
```

### Manuelle Installation (`git clone`)
```bash
git clone https://github.com/Biz2k/Antigravity-desktop-statusline.git ~/.antigravity-statusline
node ~/.antigravity-statusline/install.cjs
```

Starten Sie anschließend **AntiGravity vollständig neu** (inklusive Beenden über das System-Tray).

---

## 🗂️ Projektarchitektur

| Datei | Zweck |
| :--- | :--- |
| [`server.mjs`](server.mjs) | MCP-Stdio-Server (`get_statusline_metrics`, `get_usage_summary`) + lokale HTTP/SSE-API (`http://127.0.0.1:39229`) + inkrementeller Transkript-Parser + Selbstheilung & GitHub-Updater |
| [`widget.js`](widget.js) | Hot-reload-fähiges Shadow-DOM-Widget über dem Eingabefeld + SSE-Live-Updates + responsive `ResizeObserver`-Balken + Einstellungs-Popover |
| [`loader.js`](loader.js) | Leichtgewichtiger Shell-Loader, der `/health` (`widgetHash`) prüft und Hot-Reloads bei geöffnetem Menü zurückstellt |
| [`asar-patcher.cjs`](asar-patcher.cjs) | Eigenständiger Zero-Dependency-`app.asar`-Patcher & Unpatcher (SHA-256-Integrität + Backup + macOS-Codesign) |
| [`install.cjs`](install.cjs) | Plattformübergreifender Installer (MCP-Registrierung + Standalone-`app.asar` oder `antigravity-features-v2`-Hook) |
| [`install.ps1`](install.ps1) / [`install.sh`](install.sh) | Einzeiler-Installer für Windows sowie macOS/Linux |
| [`uninstall.cjs`](uninstall.cjs) / [`uninstall.ps1`](uninstall.ps1) / [`uninstall.sh`](uninstall.sh) | Saubere Deinstallation (entfernt MCP-Eintrag, Loader und Installationsordner) |

---

## 🔒 Datenschutz & Lokaler Betrieb

- **Lokale Datenverarbeitung** — Metriken laufen ausschließlich über `127.0.0.1:39229` und lesen nur Ihre lokalen Transkripte (`~/.gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl`). Externe Verbindungen erfolgen nur optional zur Prüfung/Installation neuer GitHub-Releases (in den Einstellungen deaktivierbar).
- **Keine E-Mails, Passwörter oder API-Keys** — Kontingente und Abo-Stufe werden ausschließlich lokal vom laufenden AntiGravity-Daemon gelesen, ohne E-Mail-Adressen zu speichern.
- **Auf die AntiGravity-Shell isoliert** — wird niemals in Browser-Tabs oder Webviews injiziert.

---

## 🗑️ Deinstallation

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/uninstall.ps1 | iex
```

**macOS / Linux (Bash):**
```bash
curl -fsSL https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/uninstall.sh | bash
```

**Plattformübergreifend (Node.js):**
```bash
node ~/.antigravity-statusline/uninstall.cjs
```

---

## 📜 Lizenz

MIT-Lizenz — Details siehe [`LICENSE`](LICENSE).
