# WordPress-Plugin Entwickeln

Vollständige Anleitung für sichere, professionelle WordPress-Plugins.

## Plugin-Grundstruktur

```
wp-content/plugins/
└── mein-plugin/
    ├── mein-plugin.php        ← Haupt-Datei (Plugin-Header hier)
    ├── uninstall.php          ← Läuft beim endgültigen Löschen
    ├── README.md
    ├── includes/
    │   ├── class-core.php     ← Hauptklasse
    │   ├── class-admin.php    ← Admin-Funktionalität
    │   └── class-frontend.php ← Frontend-Funktionalität
    ├── assets/
    │   ├── css/
    │   └── js/
    └── languages/             ← .pot, .po, .mo Übersetzungsdateien
```

## Haupt-Plugin-Datei

```php
<?php
/**
 * Plugin Name:       Mein Plugin
 * Plugin URI:        https://Michael-Gahn.de
 * Description:       Kurze, präzise Beschreibung des Plugins.
 * Version:           1.0.0
 * Requires at least: 6.4
 * Requires PHP:      8.2
 * Author:            Michael Gahn DESIGN
 * Author URI:        https://Michael-Gahn.de
 * License:           GPL v2 or later
 * License URI:       https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain:       mein-plugin
 * Domain Path:       /languages
 */

defined('ABSPATH') || exit; // Direkten Datei-Aufruf verhindern

define('MEINPLUGIN_VERSION', '1.0.0');
define('MEINPLUGIN_FILE', __FILE__);
define('MEINPLUGIN_DIR', plugin_dir_path(__FILE__));
define('MEINPLUGIN_URL', plugin_dir_url(__FILE__));

// Lifecycle-Hooks
register_activation_hook(__FILE__, 'meinplugin_activate');
register_deactivation_hook(__FILE__, 'meinplugin_deactivate');

function meinplugin_activate() {
    // Eigene Datenbank-Tabellen anlegen
    // Optionen mit Standardwerten setzen
    flush_rewrite_rules(); // Wichtig nach CPT-Registrierung
}

function meinplugin_deactivate() {
    flush_rewrite_rules();
}

require_once MEINPLUGIN_DIR . 'includes/class-core.php';
```

## Sicherheit — Die Wichtigsten Regeln

### 1. Direkten Datei-Aufruf verhindern (JEDE PHP-Datei!)

```php
defined('ABSPATH') || exit;
```

### 2. Nonces — CSRF-Schutz

```php
// Im Formular
wp_nonce_field('meinplugin_speichern_' . $post->ID, 'meinplugin_nonce');

// Bei Formular-Verarbeitung
if (!isset($_POST['meinplugin_nonce']) ||
    !wp_verify_nonce($_POST['meinplugin_nonce'], 'meinplugin_speichern_' . $post_id)) {
    wp_die('Sicherheitsprüfung fehlgeschlagen.');
}
```

### 3. Capability-Check — Berechtigungen prüfen

```php
// Immer VOR dem Nonce-Check oder danach — nie weglassen!
if (!current_user_can('manage_options')) {
    wp_die('Keine Berechtigung.');
}
```

### 4. Sanitierung — Eingaben säubern

```php
$titel      = sanitize_text_field(wp_unslash($_POST['titel'] ?? ''));
$email      = sanitize_email($_POST['email'] ?? '');
$url        = sanitize_url($_POST['url'] ?? '');
$zahl       = absint($_POST['anzahl'] ?? 0);
$html       = wp_kses_post($_POST['inhalt'] ?? '');
$slug       = sanitize_title($_POST['slug'] ?? '');
```

### 5. Escaping — Ausgaben sichern

```php
echo esc_html($variable);          // Innerhalb von HTML-Tags
echo esc_attr($variable);          // In HTML-Attributen
echo esc_url($url);                // In href/src
echo esc_js($variable);            // In Inline-JavaScript
echo wp_kses_post($html_inhalt);   // HTML-Ausgabe mit erlaubten Tags
```

### 6. SQL-Sicherheit — $wpdb->prepare()

```php
global $wpdb;

// RICHTIG: prepare() verwenden
$ergebnis = $wpdb->get_results(
    $wpdb->prepare(
        "SELECT * FROM {$wpdb->prefix}posts WHERE post_author = %d AND post_status = %s",
        $author_id,
        'publish'
    )
);

// FALSCH: Direkte Konkatenation
// $wpdb->query("SELECT * FROM ... WHERE id = " . $_GET['id']); // SQL-Injection!
```

## AJAX-Handler

```php
// Handler registrieren (eingeloggt + öffentlich)
add_action('wp_ajax_meinplugin_aktion', 'meinplugin_ajax_handler');
add_action('wp_ajax_nopriv_meinplugin_aktion', 'meinplugin_ajax_handler');

function meinplugin_ajax_handler() {
    // Nonce prüfen
    check_ajax_referer('meinplugin_ajax');

    // Berechtigung prüfen
    if (!current_user_can('edit_posts')) {
        wp_send_json_error(['nachricht' => 'Keine Berechtigung.'], 403);
    }

    // Eingabe säubern
    $daten = sanitize_text_field(wp_unslash($_POST['daten'] ?? ''));

    // Verarbeitung...

    wp_send_json_success(['ergebnis' => $daten]);
}
```

JavaScript-Seite (modernes Fetch):

```javascript
const antwort = await fetch(meinPluginDaten.ajax_url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
        action: 'meinplugin_aktion',
        nonce:  meinPluginDaten.nonce,
        daten:  'meinWert',
    }),
});
const json = await antwort.json();
if (json.success) console.log(json.data);
```

PHP-Daten an JavaScript übergeben:

```php
wp_localize_script('meinplugin-script', 'meinPluginDaten', [
    'ajax_url'  => admin_url('admin-ajax.php'),
    'nonce'     => wp_create_nonce('meinplugin_ajax'),
    'rest_url'  => rest_url('meinplugin/v1/'),
]);
```

## REST API-Endpunkte

```php
add_action('rest_api_init', 'meinplugin_register_routes');

function meinplugin_register_routes() {
    register_rest_route('meinplugin/v1', '/items', [
        [
            'methods'             => WP_REST_Server::READABLE,
            'callback'            => 'meinplugin_get_items',
            'permission_callback' => '__return_true', // Öffentlich
        ],
        [
            'methods'             => WP_REST_Server::CREATABLE,
            'callback'            => 'meinplugin_create_item',
            'permission_callback' => fn() => current_user_can('edit_posts'),
        ],
    ]);
}

function meinplugin_get_items(WP_REST_Request $request) {
    $daten = get_option('meinplugin_items', []);
    return rest_ensure_response($daten);
}
```

## Wichtige WordPress-Hooks

| Hook | Wann | Verwendung |
|------|------|-----------|
| `init` | Nach WordPress-Init | CPTs, Taxonomien, Rewrite-Regeln |
| `admin_init` | Admin-Init | Einstellungen registrieren |
| `wp_enqueue_scripts` | Frontend | CSS/JS einbinden |
| `admin_enqueue_scripts` | Admin | Admin-CSS/JS einbinden |
| `save_post` | Post-Speicherung | Meta-Daten speichern |
| `wp_ajax_{aktion}` | AJAX eingeloggt | AJAX-Handler |
| `wp_ajax_nopriv_{aktion}` | AJAX öffentlich | Öffentliche AJAX-Handler |
| `rest_api_init` | REST API | Endpunkte registrieren |
| `the_content` | Inhalt filtern | Eigenen Inhalt hinzufügen |
| `admin_menu` | Admin-Menü | Menüeinträge hinzufügen |
