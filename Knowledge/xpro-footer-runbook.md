# Runbook: Xpro Theme Builder – globaler Footer (ai2wp.de /doc)

_Erstellt 2026-06-25. Für globale Footer/Header, die EINMAL gepflegt werden und auf allen Seiten gelten._

---

## TL;DR — die entscheidenden Punkte
Globale Footer/Header laufen über **Xpro Theme Builder** (CPT `xpro-themer`). Wichtig:
- Typ-Meta `xpro_theme_builder_template_type` = **`type_footer`** (mit `type_`-Präfix! `footer` allein funktioniert NICHT). Analog: `type_header`, `type_singular`, `type_archive`.
- Anzeige-Regel „gesamte Website" = Meta `xpro_theme_builder_target_include_locations` = `['rule'=>['basic-global'],'specific'=>[]]`.
- Xpro klinkt sich bei Astra in den `astra_footer`-Hook, entfernt Astras Footer und rendert stattdessen das Template.

---

## A) Footer BEARBEITEN (der Normalfall)
1. Subsite-Admin öffnen: `https://ai2wp.de/doc/wp-admin/`
2. Menü **„Theme Builder"** → Template **„Footer – Praxisraum Mitte"**
3. **Mit Elementor bearbeiten** → ändern → **Aktualisieren**.
   Änderung wirkt **sofort auf allen Seiten** (nur diese eine Stelle).

## B) Footer/Header NEU anlegen — über das UI
1. Theme Builder → **Add New / Neu**, Titel vergeben.
2. Typ **Footer** (bzw. Header) wählen.
3. **Display Rules / Anzeige-Bedingungen** → **„Entire Website"** (gesamte Website).
4. Inhalt in Elementor bauen → **Veröffentlichen**.
5. ⚠️ Etwaige Footer-Sektionen aus einzelnen Seiten **entfernen** (sonst doppelt).

## C) Footer/Header NEU anlegen — programmatisch (Novamira `execute-php`)
```php
switch_to_blog(2); // Ziel-Subsite (/doc)

$footer_data = array( /* Elementor-Sektionen: sections > columns > widgets */ );

$id = wp_insert_post(array(
    'post_title'  => 'Footer – Praxisraum Mitte',
    'post_type'   => 'xpro-themer',
    'post_status' => 'publish',
));
update_post_meta($id, '_elementor_edit_mode', 'builder');
update_post_meta($id, '_elementor_template_type', 'xpro-themer');
update_post_meta($id, '_elementor_version', defined('ELEMENTOR_VERSION') ? ELEMENTOR_VERSION : '3.20.0');
update_post_meta($id, '_elementor_data', wp_slash(wp_json_encode($footer_data)));

// >>> die 4 entscheidenden Xpro-Metas <<<
update_post_meta($id, 'xpro_theme_builder_template_type', 'type_footer'); // type_header | type_singular | type_archive
update_post_meta($id, 'xpro_theme_builder_target_include_locations', array('rule'=>array('basic-global'), 'specific'=>array()));
update_post_meta($id, 'xpro_theme_builder_target_exclude_locations', array());
update_post_meta($id, 'xpro_theme_builder_target_user_roles', array()); // leer = alle Nutzer (auch ausgeloggt)

if (class_exists('\\Elementor\\Plugin')) { \Elementor\Plugin::$instance->files_manager->clear_cache(); }
restore_current_blog();
```

## Anzeige-Regeln (Werte im `rule`-Array)
| Wert | Bedeutung |
|---|---|
| `basic-global` | gesamte Website |
| `basic-singulars` | alle Einzelseiten/Beiträge |
| `basic-archives` | alle Archive |
| `special-front` | Startseite |
| `special-blog` | Blog-Index |
| `special-404` / `special-search` / `special-date` / `special-author` | jeweilige Spezialseite |

Mehrere kombinierbar: `'rule'=>array('basic-global')`. Ausnahmen analog in `..._target_exclude_locations`.

## Wie Xpro rendert (Astra)
- `Xpro_Theme_Builder_Main::init()` lädt je Theme eine Kompatibilitätsklasse (Astra → `themes/class-astra-compatibility.php`).
- Beim `wp`-Hook: wenn `xpro_theme_builder_footer_enabled()` == true →
  `remove_action('astra_footer','astra_footer_markup')` (+ Astra-Footer-Builder) und
  `add_action('astra_footer','xpro_theme_builder_render_footer')`.
- `footer_enabled()` ist true, sobald `get_template_id('type_footer')` ein Template findet:
  Regel matcht aktuelle Seite **und** Typ-Meta == `type_footer`.

## Fallstricke (haben hier Zeit gekostet)
1. **`type_footer`, nicht `footer`** — sonst rendert nichts. Häufigster Fehler.
2. Globales Template anlegen → **per-Seite-Footer entfernen** (sonst doppelter Footer).
3. Nach Anlegen/Ändern **Elementor-Cache leeren** (`files_manager->clear_cache()`).
4. Astra-Footer muss man NICHT extra „disablen" — Xpro entfernt ihn selbst. Falls früher per-Seite `footer-sml-layout=disabled` gesetzt wurde: wieder entfernen.
5. Elementor-Daten immer als `wp_slash(wp_json_encode($data))` speichern.
6. Theme muss unterstützt sein (Astra/GeneratePress/OceanWP/Megaone/Xpro; sonst Default-Kompatibilität).

## Debug, falls der Footer nicht erscheint
- `get_template_id('type_footer')` ausgeben (sollte die Template-ID liefern).
- `xpro_theme_builder_footer_enabled()` prüfen — testweise im `wp_footer`-Hook in eine Datei unter `wp-content/uploads/` loggen und per curl lesen (funktioniert auch anonym/ohne MCP).
- Prüfen, ob `has_action('astra_footer','xpro_theme_builder_render_footer')` gesetzt ist.

## ai2wp.de-spezifisch
- Subsite **/doc** (blog_id 2), Theme **Astra**, kein WP-CLI → alles über `novamira/execute-php`.
- Aktuelles Footer-Template: **ID 31** „Footer – Praxisraum Mitte", Typ `type_footer`, Regel `basic-global`.
- Header läuft aktuell über das **Astra-Menü** (nicht Xpro); bei Bedarf analog als `type_header`-Template baubar.
