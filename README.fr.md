# Antigravity Desktop Statusline

🌐 [🇬🇧 English](README.md) | [🇩🇪 Deutsch](README.de.md) | **🇫🇷 Français** | [🇨🇳 中文](README.zh.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.ua.md)

[![Version](https://img.shields.io/badge/version-v1.5.3-2f7de1.svg)](https://github.com/Biz2k/Antigravity-desktop-statusline/releases/tag/v1.5.3)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6.svg)](https://github.com/Biz2k/Antigravity-desktop-statusline)
[![Target](https://img.shields.io/badge/Google%20AntiGravity-2.0%2B-orange.svg)](https://antigravity.google)
[![Zero Dependencies](https://img.shields.io/badge/npm%20dependencies-0-10b981.svg)](package.json)

**Une barre d’état compacte et sans aucune dépendance, placée juste au-dessus du champ de saisie dans Google AntiGravity 2.0 Desktop** — inspirée de `desktop-statusline` pour Claude Code.

![Antigravity Desktop Statusline — Interface française](assets/preview-fr.png)

---

## ✨ Fonctionnalités

1. **Jauge de fenêtre de contexte en temps réel (`Contexte`)**
   - Lit la transcription locale de la conversation active (`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`) en temps réel avec mise en cache incrémentale (`mtime` + `size`).
   - Affiche le nombre exact de tokens utilisés par rapport à la fenêtre de contexte effective dans AntiGravity (`512K` pour Gemini 4 / Gemini 3.x, `200K` pour Claude, `128K` pour GPT-OSS, avec ajustement automatique en cas de dépassement).
   - Affiche le **compteur de compressions** (avec réinitialisation instantanée sur `CHECKPOINT`), un bouton **`/compact` toujours visible et cliquable** (déclenche directement la commande `/compact` d’AntiGravity ou la copie si un brouillon est en cours), le **taux de succès du cache** (`cache 99%`), un **badge de modèle** optionnel (masqué par défaut), le **badge d’offre** (`Pro` / `Ultra` / `Free`, sans lire ni stocker votre e-mail) et l’indicateur de **sessions parallèles / sous-agents actifs** (`+N`).
   - Chaque élément des deux lignes peut être affiché ou masqué individuellement dans les paramètres.

2. **Jauges de quotas 5 heures et hebdomadaire (`5 heures` / `Semaine`)**
   - Synchronise automatiquement les limites (`5 heures` et `Semaine`) toutes les 90 secondes et via `↻` directement depuis le démon local d’AntiGravity (`~/.gemini/antigravity/daemon/hub_*.json`) — **sans avoir à ouvrir « Paramètres → Modèles »** — avec compte à rebours en direct (`↻ 3h 42m (04:08)`, `↻ 6j 22h`), ainsi que le **rythme de consommation (burn rate) et l’estimation** dans l’infobulle 5h.
   - **Barres dynamiques de largeur égale** : une mise en page pilotée par `ResizeObserver` garde les barres `5 heures` et `Semaine` strictement identiques en largeur tout en s’adaptant à la fenêtre.
   - **Seuils de couleur Jaune / Rouge** personnalisables pour chaque indicateur (**Contexte**, **Cache (`<`)**, **5 heures**, **Semaine**).

3. **Zéro dépendance, injection autonome, mise à jour auto, SSE et Shadow DOM**
   - Pur Node.js ESM/CJS (`>= 18`) — **aucun paquet `npm` et aucun mod tiers requis** (patcheur `app.asar` intégré avec sauvegarde, recalcul d’intégrité SHA-256 et auto-réparation après les mises à jour d’AntiGravity ; cohabite aussi parfaitement avec `antigravity-features-v2`).
   - Fonctionne comme un serveur MCP stdio léger (`antigravity-statusline`, exposant `get_statusline_metrics` et `get_usage_summary`) + serveur HTTP/SSE local sur `127.0.0.1:39229` avec mises à jour instantanées via `fs.watch`.
   - Isolé dans le **Shadow DOM** afin que les traducteurs DOM externes n’altèrent jamais les libellés, tout en héritant automatiquement des thèmes sombre et clair d’AntiGravity.
   - Sélecteur de langue intégré **`EN | DE | FR | ZH | RU | UA`** (**anglais** par défaut), **mise à jour automatique GitHub** avec pastille verte sur `⚙` et application immédiate des réglages.
   - Au survol, les commandes apparaissent en haut à droite : **Actualiser (`↻`)**, **Réduire (`▾`)** et **Paramètres (`⚙`)**.

---

## ⚙️ Menu des paramètres (`⚙`)

Cliquez sur **`⚙`** au survol en haut à droite de la barre pour changer de langue (`EN | DE | FR | ZH | RU | UA`), afficher ou masquer chaque élément dans la section **Afficher / Masquer** (`Contexte`, `Comp.`, `/compact`, `Cache`, `Modèle`, `Offre`, `5 heures`, `Semaine`), régler vos seuils **Jaune / Rouge** (appliqués en temps réel), activer la **mise à jour automatique** ou vérifier les mises à jour manuellement et consulter l’état de synchronisation :

![Antigravity Desktop Statusline — Paramètres (FR)](assets/settings-fr.png)

Toutes les préférences sont enregistrées automatiquement dans `~/.antigravity-statusline/config.json` :

| Option | Par défaut | Description |
| :--- | :--- | :--- |
| `enabled` | `true` | Afficher ou masquer la barre d’état |
| `lang` | `"en"` | Langue de l’interface : `"en"`, `"de"`, `"fr"`, `"zh"`, `"ru"` ou `"uk"` (`EN \| DE \| FR \| ZH \| RU \| UA`) |
| `collapsed` | `false` | Mode résumé compact sur une seule ligne |
| `showFirstRow` | `true` | Afficher ou masquer la 1re ligne (jauge `Contexte`) |
| `showCompacts` | `true` | Afficher ou masquer le compteur de compressions |
| `showCompactBtn` | `true` | Afficher ou masquer le bouton cliquable `/compact` |
| `showCache` | `true` | Afficher le taux de succès du cache (`cache XX%`) |
| `showModelBadge` | `false` | Afficher ou masquer le badge compact du modèle (`Neon`, `Opus 4.6`, etc.) |
| `showPlanBadge` | `true` | Afficher ou masquer le badge d’offre (`Pro`, `Ultra`, `Free`) |
| `showFiveHour` | `true` | Afficher ou masquer la jauge `5 heures` |
| `showWeekly` | `true` | Afficher ou masquer la jauge `Semaine` |
| `autoUpdate` | `true` | Télécharger et installer automatiquement les nouvelles versions GitHub en arrière-plan |
| `thresholds` | `80/95`, cache `50/20` | Seuils Jaune/Rouge (%) par métrique pour `context`, `cache` (`<`), `fiveHour` et `weekly` |

---

## ⚡ Installation rapide

### Prérequis
- **Node.js 18+** ([nodejs.org](https://nodejs.org/))
- **Google AntiGravity 2.0 Desktop**
- **Aucun mod tiers requis :** `install.cjs` patche directement `app.asar` en mode autonome (avec sauvegarde `app.asar.bak` et recalcul SHA-256). Si [`antigravity-features-v2`](https://github.com/WiseYaroslav28/antigravity-features-v2) est déjà installé, le chargeur s’y rattache automatiquement sans conflit (ajoutez `--standalone` pour forcer le patch direct de `app.asar`).

### Windows (PowerShell — 1 ligne)
```powershell
irm https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/install.ps1 | iex
```

### macOS / Linux (Bash — 1 ligne)
```bash
curl -fsSL https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/install.sh | bash
```

### Installation manuelle (`git clone`)
```bash
git clone https://github.com/Biz2k/Antigravity-desktop-statusline.git ~/.antigravity-statusline
node ~/.antigravity-statusline/install.cjs
```

Ensuite, **redémarrez complètement AntiGravity** (y compris depuis la zone de notification).

---

## 🗂️ Architecture du projet

| Fichier | Rôle |
| :--- | :--- |
| [`server.mjs`](server.mjs) | Serveur MCP stdio (`get_statusline_metrics`, `get_usage_summary`) + API HTTP/SSE locale (`http://127.0.0.1:39229`) + analyseur incrémental + auto-réparation et mise à jour GitHub |
| [`widget.js`](widget.js) | Widget Shadow DOM avec rechargement à chaud au-dessus du champ de chat + SSE + barres adaptatives `ResizeObserver` + menu de paramètres |
| [`loader.js`](loader.js) | Chargeur léger pour la coque AntiGravity vérifiant `widgetHash` via `/health` (diffère le rechargement tant que les paramètres sont ouverts) |
| [`asar-patcher.cjs`](asar-patcher.cjs) | Patcheur/dépatcheur `app.asar` autonome sans dépendance (intégrité SHA-256 + sauvegarde + codesign macOS) |
| [`install.cjs`](install.cjs) | Installateur multiplateforme (enregistrement MCP + patch autonome `app.asar` ou hook `antigravity-features-v2`) |
| [`install.ps1`](install.ps1) / [`install.sh`](install.sh) | Installateurs en une ligne pour Windows et macOS/Linux |
| [`uninstall.cjs`](uninstall.cjs) / [`uninstall.ps1`](uninstall.ps1) / [`uninstall.sh`](uninstall.sh) | Désinstallation propre (supprime l’entrée MCP, le chargeur et le dossier) |

---

## 🔒 Confidentialité et fonctionnement local

- **Traitement local** — toutes les métriques tournent sur `127.0.0.1:39229` et lisent uniquement vos transcriptions locales (`~/.gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl`). Les requêtes externes servent uniquement à vérifier/installer les nouvelles versions GitHub (désactivable dans les paramètres).
- **Aucun e-mail, mot de passe ou jeton lu** — les quotas et le nom de l’offre sont lus localement depuis le démon AntiGravity sans stocker votre adresse e-mail.
- **Isolé dans l’interface AntiGravity** — ne s’injecte jamais dans les onglets web ou webviews.

---

## 🗑️ Désinstallation

**Windows (PowerShell) :**
```powershell
irm https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/uninstall.ps1 | iex
```

**macOS / Linux (Bash) :**
```bash
curl -fsSL https://raw.githubusercontent.com/Biz2k/Antigravity-desktop-statusline/main/uninstall.sh | bash
```

**Multiplateforme (Node.js) :**
```bash
node ~/.antigravity-statusline/uninstall.cjs
```

---

## 📜 Licence

Licence MIT — voir [`LICENSE`](LICENSE) pour plus de détails.
