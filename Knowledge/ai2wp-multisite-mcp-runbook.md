# Runbook: MCP‑Zugang bei WordPress‑Multisite (ai2wp.de)

_Erstellt 2026‑06‑24. Zweck: Single→Subdir‑Multisite umstellen, OHNE den MCP‑Zugang (App‑Passwort‑REST‑Auth) zu verlieren._

---

## TL;DR — das eine entscheidende Detail
Nach der Umstellung Single→Multisite bricht die **Application‑Password‑REST‑Auth** (die der MCP nutzt) mit **401** ab. Ursache: die Netzwerk‑Option `using_application_passwords` wird bei der Umstellung **nicht** von `wp_options` nach `wp_sitemeta` migriert.
**Fix = ein DB‑Eintrag** (siehe Schritt 5). Danach läuft der MCP im Multisite sofort wieder.

---

## Symptom
- `GET /wp-json/wp/v2/users/me` mit App‑Passwort → **401 `rest_not_logged_in`** — und zwar **identisch für richtiges UND falsches Passwort** (= Credentials werden gar nicht ausgewertet).
- Alle MCP‑Tools schlagen mit 401 fehl.
- Frontend + Netzwerk‑Admin funktionieren normal; nur App‑Passwort/REST‑Auth ist tot.

## Ursache (im WP‑7.0‑Core auf dem Server verifiziert)
`wp_authenticate_application_password()` bricht ganz am Anfang ab:
```php
if ( ! WP_Application_Passwords::is_in_use() ) return $input_user; // -> liefert NULL
```
`is_in_use()` liest `get_network_option( $network_id, 'using_application_passwords' )` aus **`wp_sitemeta`**. Diese Option wird beim ersten App‑Passwort gesetzt — im Single‑Site‑Modus aber in **`wp_options`**. Die Multisite‑Umstellung kopiert Netzwerk‑Optionen nicht nach `wp_sitemeta` → Wert fehlt → `is_in_use()=false` → App‑Passwort‑Auth wird komplett übersprungen.
➡️ Reines WordPress‑Core‑Verhalten. **Kein Novamira‑ und kein Pro‑Problem** (der fehlschlagende Endpoint ist der Core‑Endpoint `wp/v2/users/me`).

---

## Die Schritte (alle über `novamira/execute-php`, da kein WP‑CLI vorhanden)

### Schritt 1 — Sicherung
`wp-config.php` **oberhalb des Webroots** sichern (sonst sind DB‑Zugangsdaten per HTTP erreichbar!) und `.htaccess` sichern:
```php
copy(ABSPATH.'wp-config.php', dirname(rtrim(ABSPATH,'/')).'/wp-config-premultisite.bak');
copy(ABSPATH.'.htaccess', ABSPATH.'.htaccess.premultisite.bak');
```
Voraussetzung außerdem: **Pretty Permalinks aktiv** (Pflicht für Subdir‑Multisite) und ein aktuelles UpdraftPlus‑Backup.

### Schritt 2 — Netzwerk‑Tabellen anlegen
Wichtig: solange `is_multisite()` noch `false` ist, sind die MS‑Tabellen‑Properties in `$wpdb` leer → vorher manuell setzen, sonst legt `populate_network` nichts an.
```php
global $wpdb;
foreach (['blogs','blogmeta','signups','site','sitemeta','sitecategories','registration_log'] as $t)
    if (empty($wpdb->$t)) $wpdb->$t = $wpdb->base_prefix.$t;
if (!defined('WP_ALLOW_MULTISITE'))   define('WP_ALLOW_MULTISITE', true);
if (!defined('WP_INSTALLING_NETWORK')) define('WP_INSTALLING_NETWORK', true);
require_once ABSPATH.'wp-admin/includes/upgrade.php';
require_once ABSPATH.'wp-admin/includes/network.php';
install_network();
populate_network(1, 'ai2wp.de', get_user_by('id',1)->user_email, get_bloginfo('name').' Network', '/', false); // false = Subdirectory
```

### Schritt 3 — Multisite‑Konstanten in `wp-config.php`
Vor `/* That's all, stop editing! */` einfügen (vorher mit `token_get_all($neu, TOKEN_PARSE)` syntaxprüfen, nur dann schreiben):
```php
/* Multisite */
define( 'WP_ALLOW_MULTISITE', true );
define( 'MULTISITE', true );
define( 'SUBDOMAIN_INSTALL', false );
define( 'DOMAIN_CURRENT_SITE', 'ai2wp.de' );
define( 'PATH_CURRENT_SITE', '/' );
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
/* End Multisite */
```

### Schritt 4 — `.htaccess` auf Multisite‑Subdir umstellen
Nur den `# BEGIN WordPress … # END WordPress`-Block ersetzen, **die Authorization‑Zeile beibehalten** (sonst kommt das App‑Passwort nicht bei PHP an):
```apache
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
</IfModule>
# END WordPress
```

### Schritt 5 — ⭐ DER KRITISCHE FIX: Netzwerk‑Option migrieren
**Das ist der Schritt, der den MCP‑Zugang im Multisite überhaupt ermöglicht.**
```php
global $wpdb;
$key = WP_Application_Passwords::OPTION_KEY_IN_USE; // 'using_application_passwords'
$val = get_option($key) ?: '1';
$sid = get_main_network_id();
$exists = $wpdb->get_var($wpdb->prepare(
  "SELECT meta_id FROM {$wpdb->base_prefix}sitemeta WHERE site_id=%d AND meta_key=%s", $sid, $key));
if ($exists) $wpdb->update("{$wpdb->base_prefix}sitemeta", ['meta_value'=>$val], ['site_id'=>$sid,'meta_key'=>$key]);
else        $wpdb->insert("{$wpdb->base_prefix}sitemeta", ['site_id'=>$sid,'meta_key'=>$key,'meta_value'=>$val]);
```

### Schritt 6 — Defensive Ergänzung: mu‑Plugin
`wp-content/mu-plugins/ai2wp-auth-header.php` (stellt `PHP_AUTH_*` aus dem Authorization‑Header her — robust für FastCGI/IONOS):
```php
<?php
/* Plugin Name: ai2wp Basic Auth Header Fix */
if (empty($_SERVER['PHP_AUTH_USER'])) {
  foreach (['HTTP_AUTHORIZATION','REDIRECT_HTTP_AUTHORIZATION','REDIRECT_REDIRECT_HTTP_AUTHORIZATION'] as $k) {
    if (!empty($_SERVER[$k]) && stripos($_SERVER[$k],'basic ')===0) {
      $d = base64_decode(substr($_SERVER[$k],6));
      if ($d!==false && strpos($d,':')!==false) { [$u,$p]=explode(':',$d,2); $_SERVER['PHP_AUTH_USER']=$u; $_SERVER['PHP_AUTH_PW']=$p; }
      break;
    }
  }
}
```

---

## Verifikation (per curl, unabhängig vom MCP)
```bash
# Core-Auth:
curl -s -o /dev/null -w "%{http_code}\n" -u "user01091008539134:<APP-PW>" \
  https://ai2wp.de/wp-json/wp/v2/users/me                      # 200 = ok

# MCP-Endpoint:
curl -s -o /dev/null -w "%{http_code}\n" -u "user01091008539134:<APP-PW>" -X POST \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"t","version":"1"}}}' \
  https://ai2wp.de/wp-json/mcp/novamira                        # 200 = MCP ok

# Subdir-Routing:
curl -s -o /dev/null -w "%{http_code}\n" https://ai2wp.de/<subsite>/   # 200
```

## Rollback (MCP‑Zugang sofort wiederherstellen)
`wp-config.php` öffnen, den Block `/* Multisite */ … /* End Multisite */` **entfernen**, speichern → zurück auf Single‑Site, MCP läuft sofort wieder. (Die Netzwerk‑Tabellen + `.htaccess` dürfen bleiben, im Single‑Site harmlos.) Der MCP‑User (`user01091008539134`) ist als Super‑Admin in `wp_sitemeta` → `site_admins` hinterlegt.

---

## ai2wp.de‑spezifische Werte
| | |
|---|---|
| WP‑Login (NICHT Anzeigename `tb`) | `user01091008539134` |
| Netzwerk‑Domain / Typ | `ai2wp.de`, Subdirectory, network/blog id 1 |
| ABSPATH | `/homepages/44/d4299906998/htdocs/wordpress/` |
| wp‑config‑Backup | `…/htdocs/wp-config-premultisite-*.bak` (oberhalb Webroot) |
| MCP‑Server | `novamira-ai2wp-de`, URL `https://www.ai2wp.de/wp-json/mcp/novamira` |
| WP‑CLI | nicht vorhanden → alles über `novamira/execute-php` |

## Wichtige Lehren / Fallstricke
1. **`using_application_passwords` nach `wp_sitemeta` migrieren** ist der eigentliche Fix (Schritt 5).
2. `rest_not_logged_in` bei richtigem **und** falschem Passwort = Credentials werden nicht ausgewertet (Header fehlt ODER `is_in_use()` false ODER falscher Login‑Name) — nicht vorschnell „Host strippt Header" diagnostizieren.
3. `wp-config.php`-Edits immer mit `token_get_all(..., TOKEN_PARSE)` vor dem Schreiben prüfen + `.bak` oberhalb Webroot halten.
4. Verifikation per **curl** machen — funktioniert auch, wenn der MCP gerade keinen Zugang hat.
5. UpdraftPlus **Free** hat eingeschränkte Multisite‑Unterstützung → Netzwerk‑Backup separat verifizieren.
