# Runbook: Novamira (WordPress‑MCP) – Skills & Abilities richtig & schnell nutzen

_Erstellt 2026-06-25. Leitfaden, damit Novamira‑Arbeit den vorgesehenen (schnelleren, sichereren) Weg nimmt statt allem per rohem PHP._

---

## Grundregel
1. **Jede neue Novamira‑Aufgabe startet mit `mcp-adapter-discover-abilities`.** Das liefert: Umgebung (WP/PHP/Theme/aktive Plugins), die **Ability‑Liste** und die verfügbaren **Skills** (inkl. selbst angelegter „(User)"-Skills).
2. **Passt ein Skill zum Thema → zuerst laden** (`novamira/skill-get` mit dem Slug, wie in den Novamira‑Anweisungen beschrieben) **und der Anleitung folgen, bevor** man arbeitet.
3. **Dedizierte Ability vor rohem `execute-php`**, wenn eine passt.
4. `execute-php` nur, wenn es **keinen** passenden Skill/keine Ability gibt.

## Aufruf‑Mechanik (über den MCP)
- `mcp-adapter-discover-abilities` — Überblick + Skills.
- `mcp-adapter-get-ability-info {ability_name}` — Input‑Schema einer Ability ansehen (nicht raten!).
- `mcp-adapter-execute-ability {ability_name, parameters}` — ausführen, z. B. `novamira/execute-php`, `novamira/run-wp-cli`, `novamira/skill-get`, `novamira/gutenberg-*`.

## Entscheidungsbaum — welches Werkzeug?
| Aufgabe | Werkzeug |
|---|---|
| Native Gutenberg/Block‑Inhalte erstellen/ändern | **Skill `gutenberg-edit-content`** laden → dann `gutenberg-*` + Block‑Editor‑Queue |
| Wiederkehrende eigene Aufgabe als Skill ablegen | Skill `skill-creator` |
| WPForms ansehen | `wpforms/list-forms` · `get-form` · `get-form-stats` |
| Alt‑Texte, Post‑Details/Terms | `ai/alt-text-generation` · `ai/get-post-details` · `ai/get-post-terms` |
| Dateien lesen/schreiben/ändern | `read-file` · `write-file` · `edit-file` · `list-directory` (PHP‑Dateien nur im Sandbox‑Ordner!) |
| WP‑CLI | `run-wp-cli` (falls vorhanden — **auf ai2wp NICHT installiert**) |
| Browser‑Login für Automation | `create-admin-access-link` |
| Elementor‑Seiten (`_elementor_data`), Multisite‑Konstanten, Revisions‑Restore, Reverse‑Engineering | **`execute-php`** (kein passender Skill) |

## Native Gutenberg: die Block‑Editor‑Queue (wichtig!)
- `gutenberg-get-content` — liest den geparsten Block‑Baum + Queue‑Runtime‑Status. Immer zuerst.
- `gutenberg-write-content` — schreibt **nur Novamira‑eigene, dynamische** Blöcke direkt.
- **Native/statische Blöcke** (Cover, Group, Heading, Columns, Shortcode/CF7 …) brauchen **Browser‑Finalisierung**:
  1. `gutenberg-add-pending-change` (Ziel + Block‑Spezifikation) → Queue‑Eintrag.
  2. `gutenberg-enable-batch-finalization` → Batch „ready".
  3. **Nutzer muss die „Block Editor Queue"-Admin‑Seite offen halten** (URL aus den Ability‑Antworten bzw. `gutenberg-get-finalization-url`) — sie serialisiert die Blöcke per Editor‑JS.
  4. Status: `gutenberg-get-pending-batch` / `gutenberg-list-pending-batches`; Aufräumen: `gutenberg-delete-pending-batch/-change`.
- ⚠️ Blöcke NICHT roh per `execute-php` ins `post_content` schreiben — genau das hat schon mal `wpautop`-Korruption verursacht (Block‑Kommentare in `<p>` eingewickelt → kaputtes Layout). Die Queue ist der sichere Weg.

## Effizienz (war bisher zu langsam)
- **Zusammengehörige Schritte in EINEN Ability‑Call bündeln** statt vieler kleiner Round‑Trips.
- **Weniger Zwischen‑Verifikation** — am Ende gezielt prüfen (z. B. `apply_filters('the_content', …)` serverseitig, oder ein curl).
- **Erst den passenden Skill/Ability** nehmen, statt lange selbst zu reverse‑engineeren.
- Bei großen Strukturen (Elementor‑JSON) Helfer/Schleifen in einem Call bauen, mit `token_get_all($code, TOKEN_PARSE)`-Syntaxcheck.

## Sandbox & Sicherheit (`execute-php`)
- Kein `exit()/die()`, keine Endlos‑Loops (**30‑s‑Limit**), kein `<?php`-Tag; `return $wert;` zum Inspizieren.
- PHP‑Dateien nur in `wp-content/novamira-sandbox/` via `write-file`. Andere Dateien überall unter ABSPATH.
- Temporäre Optionen/Transients mit Präfix anlegen und am Ende aufräumen.

## ai2wp.de‑spezifisch
- **Multisite**: Hauptsite = blog 1; „Praxisraum Mitte" = `/doc` = blog 2. Für Subsite: `switch_to_blog(2); … restore_current_blog();`.
- Theme **Astra**; **kein WP‑CLI** → `run-wp-cli` schlägt fehl.
- **Elementor**: kein Novamira‑Skill dafür → `_elementor_data` per `execute-php` (siehe `xpro-footer-runbook.md` / Elementor‑Notizen).
- Login‑Stolperstein: WP‑Login `user01091008539134` (nicht Anzeigename `tb`).
- Verwandte Runbooks: `ai2wp-multisite-mcp-runbook.md`, `xpro-footer-runbook.md`.

## Quick‑Reference: zuletzt gesehene Abilities
Code/Dateien: `execute-php`, `run-wp-cli`, `get-wp-cli-job`, `read-file`, `write-file`, `edit-file`, `delete-file`, `list-directory`, `disable-file`, `enable-file`, `create-upload-link`, `create-admin-access-link` ·
Gutenberg: `get-content`, `write-content`, `create-pending-batch`, `add-pending-change`, `enable-batch-finalization`, `get-pending-batch`, `list-pending-batches`, `delete-pending-batch`, `delete-pending-change`, `get-finalization-url`, `get-finalizer-runtime` ·
WPForms: `list-forms`, `get-form`, `get-form-stats` · AI: `alt-text-generation`, `get-post-details`, `get-post-terms` ·
Skills (built‑in): `gutenberg-edit-content`, `skill-creator` (+ evtl. „(User)"-Skills) ·
Discovery: `discover-abilities`, `get-ability-info`, `execute-ability`, `skill-get`

> Hinweis: Diese Liste ist eine Momentaufnahme. **Immer aktuell per `discover-abilities` prüfen** — es können (User‑)Skills/Abilities dazukommen.
