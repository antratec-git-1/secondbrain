# 🚀 WP Antratec

## Überblick
- **Status:** 🟡 Aktiv
- **Start:** 2026-06-10
- **Deadline:** 
- **Verantwortlich:** Tom
- **Priorität:** 

## Ziel
**antratec.de** ist die Unternehmens-/Lead-Gen-Site der **[[Antratec Systems GmbH]]** (KI-Beratung, KI-Entwicklung, Mentoring; „38 Jahre Software-Innovation", seit 1986, Aachen). [[ai2wp.de]] läuft als Service unter diesem Dach. Vollständige Verwaltung KI-gesteuert per Novamira-MCP. Eigene **Wissen**-Rubrik als Content-/Autoritäts-Hub.

*(Strategisches Projektziel/Deadline/Priorität: noch von Tom zu bestätigen.)*

## Erfolgskriterien (Definition of Done)
- [ ] 
- [ ] 
- [ ] 

## Beteiligte Personen
- [[People/]]

---

## 📋 Zusammenfassung Chat „WP Antratec" (10.–24.06.2026)

> Quelle: Claude-Code-Session „WP Antratec" (sehr lang, ~230 Anweisungen, mehrere Context-Resets). Erstellt 2026-06-27.
> Kompletter Redesign + Content-Aufbau von antratec.de, alles per Novamira-MCP (`execute-php`) über Elementor/Astra.

### 1. MCP-Anbindung ✅
- Server `novamira-antratec-de` angebunden (User `tb`, App-Password). Init-Handshake-Timeout des npx-Pakets durch korrekte Handshake-Reihenfolge gelöst. 3 Tools (discover/get-info/execute-ability).

### 2. Seiten gebaut (nativ Elementor, aus Stitch-Designs) ✅
- **/ki-beratung/**, **/kontakt/** (WPForms), **/mentoring/**, **/uber-uns/** (Bento/Timeline „Unsere DNA"), **/erstgespraech/**, **/leistungen/**.
- **/leistungen/** mehrfach iteriert: erst Accordion pro Kategorie → dann nach HTML-Vorlage → finaler Design-Handoff (Hero hell, 5 Kategorien mit Anker-Chips, Karten + „Mehr erfahren"-Toggle). Inhalte: KI & Entwicklung, WordPress, Design (Pomelli/Stitch/Claude Design), Beratung, Automatisierung (Claude/Gemini), Vibe Coding = **Antigravity**.

### 3. Header & Footer ✅
- **Header** über Astra Header Builder (nicht Xpro): Logo, Navigation, „Erstgespräch"-Pill-Button. Viel Iteration (richtige Astra-Option-Keys, Cache, Button-Radius/Letter-Spacing).
- **Footer** als **Xpro Theme Builder**-Template (ID 1254); alter HFE-Footer (ID 486) auf Entwurf gesetzt (nicht gelöscht). Xpro-Bug gefixt: Meta muss **serialisiertes PHP** sein, kein JSON (sonst Fatal Error im Admin).

### 4. Branding — mehrere Kits durchlaufen ✅
- Start: Violet `#6366F1`, Manrope/Inter → zwischendurch Deep Navy + Electric Blue `#3B82F6` + Emerald → finales Brand Kit: **Indigo `#6366F1`**, Ink `#1E1B4B`/Navy `#0F172A`, **neues Logo** (drei verschränkte Quadrate + „Antratec"), **Kettenglied-Favicon**.
- Finale: alle ~20 Seiten + Footer/Header auf das neue Mapping vereinheitlicht (alte Blau/Türkis/Rot/Grün-Töne ersetzt; Restschriften „Lato"→Manrope/Inter).
- **Logo war zäh:** viele Runden (Site-Title vs. SVG, vertikal/horizontal, Symbol+Text). Lösung: **eine Custom-SVG-Lockup** (große Quadrate + „Antratec" daneben), Astra-Titel-Text deaktiviert.
- **Favicon zäh:** echtes `/favicon.ico` + `apple-touch-icon.png` physisch ins Web-Root gelegt (WordPress-Site-Icon allein reichte Browsern nicht).

### 5. Terminbuchung Calendly ✅ (mit Lehrgeld)
- `/erstgespraech/` bindet **Calendly** (`calendly.com/tb-antratec/30min`) per **MU-Plugin-Shortcode** über Elementor-Shortcode-Widget ein (kein HTML-Widget). `data-resize="true"` gegen Scrollbalken.
- ⚠️ Ein fehlerhaftes MU-Plugin legte die **ganze Site lahm** (lädt vor WP → auch REST/MCP tot) → Tom musste die Datei per Hosting-Dateimanager löschen. Lehre: MU-Plugins immer syntaxgeprüft.
- **DSGVO:** Calendly-Cookie-Banner **bleibt an** (`hide_gdpr_banner` wäre rechtswidrig). Kostenlose cookie-freie Buchung gibt es praktisch nicht; Calendly-Free-Branding bleibt.

### 6. Performance ✅
- Diagnose: **LiteSpeed-Cache-Plugin greift nicht**, weil der WP-Origin auf **Apache** (Webhost One Shared) läuft. → **WP Super Cache** installiert → Seiten von **~1,3 s auf 80–140 ms** (~10×).
- **PHP 8.1 → 8.2.31** umgestellt. Hosting-Upgrade (VPS/Managed) besprochen, Tom bleibt vorerst bei Webhost One.

### 7. Animationen ✅
- Elementor Scroll-Animationen (`_animation`-Key) auf allen Seiten. **Lottie-Plugin** + KI-Animation (Live-Chatbot, 0,5×) auf /ki-beratung/.

### 8. Wissen-Rubrik (Content + Recherche) ✅
- Menüpunkt **Wissen** mit Vorseite + Baumstruktur (Grundlagen / Regulatorik & Recht).
- Seiten: EU AI Act, Cyber Resilience Act, CSRD, eRechnung, **NIS-2, Data Act, DSGVO & KI**, sowie Grundlagen (Was ist ein LLM?, RAG, KI-Agenten, Prompt-Grundlagen).
- **Bäckerei-Bezüge** der Vorlagen entfernt/verallgemeinert. **Fakten/Fristen per Websuche aktualisiert** (Stand Juni 2026: „Digital Omnibus", CRA-/CSRD-/AI-Act-Verschiebungen), tote Links geprüft/ersetzt.

---

## Nächste Schritte
- [ ] Mittlere Startseiten-Karte „KI-gestützte Entwicklung" verlinken — hatte keine Zielseite (offen)
- [ ] WPForms-Empfänger/Notifications final prüfen (wohin gehen Einsendungen)
- [ ] Hosting-Upgrade-Entscheidung (Webhost One vs. VPS/Managed) bei Bedarf
- [ ] Ziel/Deadline/Priorität festlegen

## Entscheidungen in diesem Projekt
- Header über **Astra Header Builder**, Footer über **Xpro Theme Builder** (alter HFE-Footer stillgelegt)
- Terminbuchung über **Calendly** (Cookie-Banner bleibt aus DSGVO-Gründen an)
- Cache: **WP Super Cache** (LiteSpeed funktioniert auf Apache-Origin nicht)
- Vorerst **bei Webhost One bleiben**, PHP auf 8.2.31
- Branding final: **Indigo `#6366F1`**, Manrope/Inter, Quadrate-Logo, Kettenglied-Favicon
- [[Decisions/]]

## Relevante Meetings
- [[Meetings/]]

## Risiken & Hindernisse
| Risiko | Wahrscheinlichkeit | Maßnahme |
|---|---|---|
| Fehlerhaftes MU-Plugin legt Site lahm (Recovery nur per Dateizugriff) | Mittel | MU-Plugins syntaxgeprüft schreiben; Recovery-Weg = Hosting-Dateimanager |
| Shared Apache limitiert Performance | Mittel | WP Super Cache aktiv; ggf. Hosting-Upgrade |
| Veraltende Compliance-Inhalte (Wissen-Rubrik) | Mittel | „Stand Juni 2026"-Hinweis; periodisch per Websuche aktualisieren |

## Technischer Kontext
- **Hosting:** **Webhost One**, Shared — WP-**Origin auf Apache** (Server-Pfad `/home/www/antratec-company/`); `server: nginx`-Header kommt vom Edge-Proxy. **Kein** Multisite.
- **PHP:** **8.2.31** (von 8.1 hochgestuft)
- **Stack:** WordPress, Theme **Astra**, **Elementor**, **WPForms**, **Xpro Theme Builder**, **WP Super Cache**, Lottie-Plugin
- **MCP:** `novamira-antratec-de`, URL `https://www.antratec.de/wp-json/mcp/novamira`, User `tb` (ID 26) — **Login = Anzeigename**, saubere Auth (kein IONOS-Quirk wie bei [[ai2wp.de]]); kein Multisite-App-Password-Problem
- **Buchung:** Calendly `calendly.com/tb-antratec/30min`, eingebunden per MU-Plugin-Shortcode
- **Branding:** Indigo `#6366F1`, Ink `#1E1B4B` / Navy `#0F172A`; Manrope (Headings) + Inter (Body); Logo = drei Quadrate + „Antratec" (Custom-SVG); Kettenglied-Favicon (`/favicon.ico` + apple-touch-icon im Root)
- **Footer:** Xpro-Template ID 1254 (HFE-Footer ID 486 stillgelegt)
- **Seiten (Auswahl, per URL stabil):** `/`, `/ki-beratung/`, `/kontakt/`, `/mentoring/`, `/uber-uns/`, `/erstgespraech/`, `/leistungen/`, `/wissen/` (+ Unterseiten)

## Notizen & Learnings
- **Kein eigenes CSS** verwenden — nur native Plugin-/Elementor-Mittel (klare Tom-Vorgabe; injiziertes CSS wurde wieder entfernt).
- Elementor-Inhalte sicher über `$doc->save()` schreiben (nicht nur `update_post_meta`) → interne Elementor-Caches greifen.
- Bei „greift nicht": meist **Astra/Elementor-CSS-Cache** in der DB (`astra_settings_css`) — gezielt leeren statt auf Browser-Cache schieben. Tom reagiert allergisch auf „liegt am Cache".
- antratec.de diente [[ai2wp.de]] als funktionierende Auth-Referenz.

---
*Erstellt: 2026-06-27 · Quelle: Chat „WP Antratec"*
