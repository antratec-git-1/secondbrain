# 🚀 ai2wp.de

## Überblick
- **Status:** 🟡 Aktiv
- **Start:** 2026-06-24
- **Deadline:** 
- **Verantwortlich:** Tom
- **Priorität:** 

## Ziel
Marketing-/Demo-Site für den Dienst **„KI-WordPress-Design — Website in 48 Stunden, von KI entworfen"**. Betrieben als Service der **[[Antratec Systems GmbH]]**. Die Site wird **vollständig KI-gesteuert per Novamira-MCP** verwaltet — sie ist zugleich Schaufenster für genau diese Arbeitsweise.

*(Strategisches Ziel/Deadline/Priorität: noch von Tom zu bestätigen.)*

## Erfolgskriterien (Definition of Done)
- [ ] 
- [ ] 
- [ ] 

## Beteiligte Personen
- [[People/]]

---

## 📋 Zusammenfassung Chat „WP ai2wp" (24.–25.06.2026)

> Quelle: Claude-Code-Session „WP ai2wp". Erstellt 2026-06-27.
> Vom MCP-Anschluss bis zur fertigen Demo-Site — alles per Novamira-MCP (`execute-php`), ohne WP-CLI.

### 1. MCP-Anbindung ✅
- Server `novamira-ai2wp-de` angebunden (`@automattic/mcp-wordpress-remote`, App-Password-Auth, www-URL).
- 3 Tools: `discover-abilities`, `get-ability-info`, `execute-ability`. MCP authentifiziert als **admin (User-ID 1)**, voller Server-Zugriff.
- **Stolperstein (kostete Zeit):** Der echte WP-Login ist `user01091008539134` (IONOS-generiert), **nicht** der Anzeigename `tb`. Falscher Username → `rest_not_logged_in`, sieht aus wie ein Header-Problem. → im Gedächtnis gesichert.

### 2. Backup eingerichtet ✅
- **UpdraftPlus 1.26.5 → Google Drive** (Broker-Auth über auth.updraftplus.com, Konto antratec@gmail.com).
- Zeitplan: **DB täglich / Dateien wöchentlich**, je 2 Sets; lokale Kopien nach Upload gelöscht (Drive = Primärspeicher).
- Off-site-Upload mit echtem Voll-Backup verifiziert. ⚠️ Unter Multisite **noch nicht re-verifiziert** (UpdraftPlus Free hat eingeschränkten Multisite-Support).

### 3. Umstellung auf Subdir-Multisite ✅ (der heikelste Eingriff)
- Single → **Subdirectory-Multisite** (`DOMAIN_CURRENT_SITE='ai2wp.de'`). Strikt schrittweise mit `.bak` oberhalb des Webroots + Syntax-Check vor jedem `wp-config`-Edit.
- **Der teure Bug:** Nach der Umstellung lieferte die App-Password-REST-Auth (= MCP-Zugang) für **alles 401**. Mehrere Fehl-Diagnosen (Apache-Header-Stripping etc.), bis der WP-7.0-Core-Quellcode auf dem Server gelesen wurde.
- **Echte Ursache:** Core `wp_authenticate_application_password()` bricht bei `WP_Application_Passwords::is_in_use()` ab — die **Netzwerk**-Option `using_application_passwords` liegt nach der Umstellung noch in `wp_options` und wird **nicht** nach `wp_sitemeta` migriert.
- **Fix (dauerhaft in der DB):** Option `using_application_passwords='1'` in `wp_sitemeta` (site_id=1) gesetzt + mu-Plugin `ai2wp-auth-header.php` (rekonstruiert `PHP_AUTH_*`). **Reines WP-Core-Verhalten, kein Novamira/Pro-Limit.**
- Ergebnis: Multisite aktiv, MCP steuert es voll (Super-Admin), Subsite `/doc/` routet sauber. → Runbook erstellt.

### 4. Demo-Site `/doc` „Praxisraum Mitte" gebaut ✅ (blog 2)
- 4 Seiten (Start, Leistungen, Über uns, Kontakt) **nativ in Elementor + Xpro**, kein eigenes HTML/CSS, aus einem Stitch-Prototyp (Arztpraxis Berlin, Teal/Terracotta, DM Sans/Inter).
- Theme auf **Astra** umgestellt; 5 Prototyp-Bilder fest in die Mediathek geladen.
- Termin-Buttons → **Doctolib (Platzhalter-Link)**, später durch echtes Profil zu ersetzen.
- Globaler **Xpro-Footer** (statt 4× pro Seite). **Gotcha:** Xpro erwartet die Typ-Meta `type_footer` (nicht `footer`). → Runbook.
- Favicon auf ärztliches Motiv geändert (Teal Medizin-Kreuz, Site-Icon blog 2).

### 5. Hauptseite auf Elementor umgestellt ✅ (blog 1)
- Seiten **ID 2** (`/`) und **ID 15** (`/beratung/`) von Gutenberg → **Elementor**, optisch identisch zum Vorzustand.
- Zwischenfall: Ein früherer „Umstieg" hatte den Gutenberg-Inhalt per `wpautop` zerschossen → erst aus **Post-Revisionen** sauber restauriert, dann korrekt konvertiert.
- Ansatz **hybrid**: Standard-Inhalte als native Elementor-Widgets; die echten Custom-Teile 1:1 als **HTML-Widget** (animierte Sektion „SO FUNKTIONIERT ES", CF7-Formular-CSS). Altes Layout bleibt als Revision = Rollback-Pfad.

### 6. Header, Footer, Portfolio ✅ (blog 1)
- **Cooler Dark-Glass-Header** (Xpro Template **ID 86**): Gradient-Logo, Hover-Nav, leuchtender Lila-CTA → `/beratung/`, Sticky-Glas-Effekt beim Scrollen, Mobil-Burger. Ersetzt Astra-Header, global. Live per Screenshot bestätigt.
- **Footer** (Xpro **ID 87**): abgespeckte, auf ai2wp umgefärbte Version des antratec.de-Footers. Impressum/Datenschutz verlinken (noch) auf **antratec.de**.
- **Portfolio-Seite** (ID 88, `/portfolio/`): Intro + Karten-Liste, erste Karte Praxisraum Mitte mit echtem Vorschau-Screenshot (mShots → fest gehostet, Attachment 89). **Wichtig:** explizit als **Demo-Arbeiten** ausgewiesen — *keine echten Kundenprojekte*.

### 7. Arbeitsweise-Feedback (Tom)
- Tom: künftig **bevorzugt Novamira-Skills/dedizierte Abilities** statt rohem `execute-php`, fand das Vorgehen bisher langsam. → als Vorgabe im Gedächtnis + eigenes Runbook festgehalten.

---

## Nächste Schritte
- [ ] **Doctolib-Platzhalterlink** (`/doc`) durch echtes Profil ersetzen
- [ ] **Backup unter Multisite re-verifizieren** (Probe-Backup + Log prüfen, UpdraftPlus Free)
- [ ] **Eigene Rechtsseiten** für ai2wp.de (Impressum/Datenschutz) statt Verweis auf antratec.de — Pflicht in DE
- [ ] **Social-Icons im Footer** auf echte Profile setzen (aktuell Platzhalter)
- [ ] **Aufräumen:** Altlasten löschen — Seite ID 83 „Test Page", ID 84 Startseite „(Copy)"
- [ ] Erfolgskriterien/Deadline/Priorität mit Tom festlegen

## Entscheidungen in diesem Projekt
- Multisite **Subdirectory** (nicht Subdomain)
- Backup-Ziel **Google Drive**
- Terminbuchung über **Doctolib-Link** (kein Buchungs-Plugin)
- Globale Header/Footer über **Xpro Theme Builder** (einmal pflegen)
- Portfolio = **Demo-Schaufenster**, ausdrücklich keine echten Kundenaufträge
- [[Decisions/]]

## Relevante Meetings
- [[Meetings/]]

## Risiken & Hindernisse
| Risiko | Wahrscheinlichkeit | Maßnahme |
|---|---|---|
| MCP-Zugang bricht bei wp-config/.htaccess-Fehler | Mittel | `.bak` oberhalb Webroot + Syntax-Check; mu-plugins als Recovery-Kanal |
| Backup unter Multisite unvollständig (UpdraftPlus Free) | Mittel | Probe-Backup re-verifizieren |
| Fehlende eigene Rechtsseiten (DE-Pflicht) | Hoch | Impressum/Datenschutz für ai2wp.de anlegen |

## Technischer Kontext
- **Hosting:** IONOS — WP-Login `user01091008539134` (nicht `tb`); Anzeigename ≠ Login
- **Stack:** WordPress 7.0, PHP 8.3, Theme **Astra**; **Subdir-Multisite** (blog 1 = `ai2wp.de`, blog 2 = `/doc/`)
- **MCP:** `novamira-ai2wp-de` (Novamira-Plugin, voller Zugriff als admin/ID 1); **kein WP-CLI** → alles über `novamira/execute-php`
- **wp-config.php** ist von PHP beschreibbar (Edit mit `token_get_all(TOKEN_PARSE)`-Check + `.bak` über Webroot)
- **Multisite-Fix:** `using_application_passwords` = `'1'` in `wp_sitemeta` + mu-Plugin `ai2wp-auth-header.php`
- **Backups:** UpdraftPlus → Google Drive (DB täglich / Dateien wöchentlich, 2 Sets)
- **Xpro-Templates:** Header ID 86, Footer ID 87 (Typ-Meta `type_header`/`type_footer`, Regel `basic-global`)
- **Seiten blog 1:** ID 2 (`/`), ID 15 (`/beratung/`), ID 88 (`/portfolio/`)
- **Runbooks** (in `Knowledge/`): [[ai2wp-multisite-mcp-runbook]] · [[xpro-footer-runbook]] · [[novamira-skills-runbook]]

## Notizen & Learnings
- Multisite-App-Password-Bug trifft **jede** Site, die man nach App-Password-Nutzung auf Multisite umstellt → Fix dauert mit dem Wissen jetzt Minuten.
- Native Gutenberg-Inhalte **nicht** roh per PHP schreiben (`wpautop`-Korruptionsfalle) — Block-Editor-Queue nutzen.
- Bei passendem Thema **Novamira-Skills zuerst** (`skill-get`), Calls bündeln, weniger Zwischen-Checks.

---
*Erstellt: 2026-06-27 · Quelle: Chat „WP ai2wp"*
