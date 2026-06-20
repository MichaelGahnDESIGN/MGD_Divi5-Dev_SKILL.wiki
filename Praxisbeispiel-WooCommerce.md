# Praxisbeispiel: WooCommerce Shop mit Divi

WooCommerce-Shop mit Divi 5 — Child-Theme-Integration, eigene Templates, Produkt-Animationen und DSGVO-Konformität.

## Besonderheiten WooCommerce + Divi

- Divi überschreibt WooCommerce-Templates via Child-Theme
- Der WooCommerce-Block-Checkout ist ab WC 8.3+ Standard — Template-Overrides greifen nur bei Classic-Checkout
- `woocommerce_single_product_summary` Hooks für Produktseite
- CartFragments verwendet AJAX — Scripts müssen das berücksichtigen

## 1. Projektsetup

```text
/divi-childtheme
Theme-Name: "Shop Child"
WooCommerce: ja
Primärfarbe: #1a1a2e
Akzentfarbe: #e94560
Schriften: Inter (lokal)
```

## 2. WooCommerce-Templates im Child-Theme überschreiben

```
mein-child-theme/
└── woocommerce/
    ├── single-product/
    │   ├── add-to-cart/
    │   │   └── simple.php       ← In-den-Warenkorb Bereich
    │   └── product-image.php    ← Produktbild-Bereich
    ├── archive-product.php      ← Shop-Übersicht
    └── content-product.php      ← Produkt-Karte
```

WooCommerce-Templates aus `wp-content/plugins/woocommerce/templates/` in den Child-Theme-Ordner kopieren und anpassen.

## 3. Produkt-Karten mit Hover-Animationen

```css
/* WooCommerce Produkt-Karte */
.woocommerce ul.products li.product {
    position: relative;
    overflow: hidden;
    border-radius: 12px;
    box-shadow: 0 2px 15px rgba(0,0,0,0.06);
    transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.woocommerce ul.products li.product:hover {
    box-shadow: 0 8px 30px rgba(0,0,0,0.15);
    transform: translateY(-4px);
}

/* Produktbild — Zoom beim Hover */
.woocommerce ul.products li.product img {
    transition: transform 0.5s ease;
}
.woocommerce ul.products li.product:hover img {
    transform: scale(1.05);
}

/* Quick-Add-Button — erscheint beim Hover */
.woocommerce ul.products li.product .button {
    position: absolute;
    bottom: -50px;
    left: 50%;
    transform: translateX(-50%);
    white-space: nowrap;
    transition: bottom 0.3s ease;
    background: var(--farbe-akzent);
    color: #fff;
    border: none;
    padding: 12px 24px;
    border-radius: 6px;
    font-weight: 600;
}
.woocommerce ul.products li.product:hover .button { bottom: 20px; }

/* Sale-Badge */
.woocommerce span.onsale {
    background: var(--farbe-akzent);
    border-radius: 50%;
    width: 50px; height: 50px;
    line-height: 50px;
    text-align: center;
    font-size: 0.85rem;
    font-weight: 700;
}
```

## 4. Cart-Seite mit Lenis Smooth Scroll

```javascript
// Cart-Updates nach AJAX-Warenkorb-Änderung
jQuery(document.body).on('updated_cart_totals', function () {
    if (typeof ScrollTrigger !== 'undefined') {
        ScrollTrigger.refresh();
    }
});

// Mengen-Animation beim Hinzufügen
jQuery(document.body).on('adding_to_cart', function () {
    const icon = document.querySelector('.et-cart-info');
    if (icon && typeof gsap !== 'undefined') {
        gsap.from(icon, { scale: 1.3, duration: 0.3, ease: 'back.out(2)' });
    }
});
```

## 5. functions.php — WooCommerce Hooks

```php
defined('ABSPATH') || exit;

// Produkt-Anzahl pro Zeile (Archiv)
add_filter('loop_shop_columns', function() { return 3; });

// Produkte pro Seite
add_filter('loop_shop_per_page', function() { return 12; }, 20);

// Breadcrumb-Trenner
add_filter('woocommerce_breadcrumb_defaults', function($defaults) {
    $defaults['delimiter'] = ' &rsaquo; ';
    return $defaults;
});

// Checkout-Felder anpassen (Firmenfeld entfernen)
add_filter('woocommerce_checkout_fields', function($fields) {
    unset($fields['billing']['billing_company']);
    return $fields;
});

// Eigene Tab auf Produktseite
add_filter('woocommerce_product_tabs', function($tabs) {
    $tabs['versand_info'] = [
        'title'    => 'Versandinfo',
        'priority' => 50,
        'callback' => function() {
            echo '<p>' . esc_html__('Kostenloser Versand ab 50 €.', 'mein-shop') . '</p>';
        },
    ];
    return $tabs;
});

// WooCommerce-Scripts nur auf WC-Seiten laden
add_action('wp_enqueue_scripts', function() {
    if (!is_woocommerce() && !is_cart() && !is_checkout()) {
        wp_dequeue_style('woocommerce-general');
        wp_dequeue_style('woocommerce-layout');
        wp_dequeue_style('woocommerce-smallscreen');
    }
}, 99);
```

## 6. DSGVO + WooCommerce

### Cookies

WooCommerce setzt folgende Cookies:
- `woocommerce_cart_hash` — Warenkorb-Hash (technisch notwendig)
- `woocommerce_items_in_cart` — Anzahl Artikel (technisch notwendig)
- `wp_woocommerce_session_*` — Session-Daten (technisch notwendig)

Technisch notwendige Cookies brauchen KEINEN Consent-Banner — sie sind für den Betrieb des Shops zwingend erforderlich.

### Payment-Provider

| Anbieter | Datenschutz | Empfehlung |
|----------|-------------|-----------|
| Stripe | Daten teilweise in USA | Privacy Shield-Nachfolger beachten, AVV abschließen |
| PayPal | Eigene Datenschutzseite | AVV + Datenschutzerklärung-Eintrag |
| Mollie | EU-Server (Niederlande) | DSGVO-konform, AVV verfügbar |
| Klarna | EU-Server | AVV abschließen |

**Empfehlung:** Mollie für DE/EU-Shops — vollständig DSGVO-konform, keine US-Server-Transfers.

### Bestelldaten

```php
// Personenbezogene Bestelldaten automatisch anonymisieren (WC Einbau)
// In WooCommerce → Einstellungen → Konten & Datenschutz:
// → "Persönliche Daten anonymisieren" aktivieren
// → Zeitraum festlegen (z.B. 2 Jahre nach Abschluss)
```
