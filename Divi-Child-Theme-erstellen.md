# Divi Child-Theme Erstellen

Schritt-für-Schritt-Anleitung für ein professionelles Divi Child-Theme.

## Warum Child-Theme?

Änderungen direkt im Divi-Theme werden bei jedem Divi-Update überschrieben. Ein Child-Theme schützt davor: es erbt alle Funktionen von Divi, eigene Anpassungen bleiben erhalten.

## Ordnerstruktur

```
wp-content/themes/
└── mein-child-theme/                 ← Ordnername = Theme-Slug
    ├── style.css                     ← Pflicht: Theme-Header
    ├── functions.php                 ← Pflicht: Parent-Style einbinden
    ├── screenshot.png                ← Empfohlen: 1200×900px
    ├── fonts/                        ← Lokale Schriften
    │   ├── open-sans-regular.woff2
    │   └── open-sans-bold.woff2
    ├── js/
    │   ├── libs/                     ← Lokale JavaScript-Libraries
    │   │   ├── gsap.min.js
    │   │   ├── ScrollTrigger.min.js
    │   │   └── swiper-bundle.min.js
    │   └── main.js                   ← Eigener JavaScript-Code
    └── css/
        ├── libs/                     ← Lokale CSS-Libraries
        │   ├── swiper-bundle.min.css
        │   └── aos.css
        ├── fonts.css                 ← @font-face Definitionen
        └── custom.css                ← Eigenes CSS
```

## Datei 1: style.css

```css
/*
 Theme Name:   Mein Projekt Child
 Theme URI:    https://Michael-Gahn.de
 Description:  Divi Child-Theme für Mein Projekt
 Author:       Michael Gahn DESIGN
 Author URI:   https://Michael-Gahn.de
 Template:     Divi
 Version:      1.0.0
 License:      GPL v2 or later
 License URI:  https://www.gnu.org/licenses/gpl-2.0.html
 Text Domain:  mein-child-theme
*/

/* Eigene CSS-Variablen */
:root {
    --farbe-primaer: #ce1517;
    --farbe-sekundaer: #e01915;
    --farbe-text: #4e4d4d;
    --farbe-ueberschrift: #333333;
    --schrift-basis: 'Open Sans', Arial, sans-serif;
}
```

## Datei 2: functions.php

```php
<?php
/**
 * Divi Child-Theme — functions.php
 * Entwickelt von Michael Gahn DESIGN (https://Michael-Gahn.de)
 */

defined('ABSPATH') || exit;

/**
 * Styles und Scripts einbinden.
 * Priority 20 damit nach Divi's eigenem Enqueue (Priority 10) geladen wird.
 */
add_action('wp_enqueue_scripts', 'mgd_child_enqueue', 20);

function mgd_child_enqueue() {
    $ver = wp_get_theme()->get('Version');
    $uri = get_stylesheet_directory_uri();
    $dir = get_stylesheet_directory();

    // 1. Parent-Theme-Style (Pflicht!)
    wp_enqueue_style(
        'divi-parent-style',
        get_template_directory_uri() . '/style.css'
    );

    // 2. Lokale Fonts (DSGVO-konform — KEIN Google Fonts CDN!)
    wp_enqueue_style('mgd-fonts', $uri . '/css/fonts.css', [], $ver);

    // 3. Eigenes CSS
    wp_enqueue_style(
        'mgd-child-style',
        $uri . '/css/custom.css',
        ['divi-parent-style', 'mgd-fonts'],
        $ver
    );

    // 4. Swiper CSS (wenn verwendet)
    wp_enqueue_style('swiper-css', $uri . '/css/libs/swiper-bundle.min.css', [], '12.2.0');

    // 5. JavaScript Libraries (Footer, defer)
    wp_enqueue_script('gsap', $uri . '/js/libs/gsap.min.js', [], '3.12.5', true);
    wp_enqueue_script('gsap-st', $uri . '/js/libs/ScrollTrigger.min.js', ['gsap'], '3.12.5', true);
    wp_enqueue_script('swiper', $uri . '/js/libs/swiper-bundle.min.js', [], '12.2.0', true);

    // 6. Eigenes JavaScript
    wp_enqueue_script(
        'mgd-main',
        $uri . '/js/main.js',
        ['jquery', 'gsap', 'gsap-st', 'swiper'],
        filemtime($dir . '/js/main.js'),  // Cache-Busting via Dateizeitstempel
        ['in_footer' => true, 'strategy' => 'defer']
    );
}
```

## Datei 3: css/fonts.css

```css
/* Lokale Fonts — keine externen Anfragen, DSGVO-konform */

@font-face {
    font-family: 'Open Sans';
    font-style: normal;
    font-weight: 400;
    font-display: swap;
    src: local(''),
         url('../fonts/open-sans-regular.woff2') format('woff2'),
         url('../fonts/open-sans-regular.woff')  format('woff');
}

@font-face {
    font-family: 'Open Sans';
    font-style: normal;
    font-weight: 700;
    font-display: swap;
    src: local(''),
         url('../fonts/open-sans-bold.woff2') format('woff2'),
         url('../fonts/open-sans-bold.woff')  format('woff');
}
```

## Datei 4: js/main.js

```javascript
/**
 * Child-Theme Haupt-JavaScript
 * Entwickelt von Michael Gahn DESIGN
 */

document.addEventListener('DOMContentLoaded', function () {
    window.addEventListener('load', function () {

        // Divi Visual Builder ausschließen
        if (document.body.classList.contains('et-fb') ||
            document.body.classList.contains('wp-admin')) {
            return;
        }

        // Divi Vorschau ausschließen
        const params = new URLSearchParams(window.location.search);
        if (params.has('et_fb') || params.has('et_pb_preview')) {
            return;
        }

        // GSAP initialisieren
        if (typeof gsap !== 'undefined' && typeof ScrollTrigger !== 'undefined') {
            gsap.registerPlugin(ScrollTrigger);
            ScrollTrigger.refresh();
            initGsapAnimations();
        }

        // Swiper initialisieren
        if (typeof Swiper !== 'undefined') {
            initSlider();
        }

    }, false);
});

function initGsapAnimations() {
    // Beispiel-Animation: Divi-Spalten gestaffelt einblenden
    gsap.from('.et_pb_column', {
        scrollTrigger: {
            trigger: '.et_pb_row',
            start: 'top 75%',
        },
        opacity: 0,
        y: 30,
        duration: 0.7,
        stagger: 0.15,
        ease: 'power2.out',
    });
}

function initSlider() {
    document.querySelectorAll('.mgd-slider').forEach(function (el) {
        new Swiper(el, {
            loop: true,
            speed: 600,
            navigation: {
                nextEl: el.querySelector('.swiper-button-next'),
                prevEl: el.querySelector('.swiper-button-prev'),
            },
            pagination: {
                el: el.querySelector('.swiper-pagination'),
                clickable: true,
            },
        });
    });
}
```

## Nach Der Erstellung

1. Child-Theme unter **Design → Themes** aktivieren
2. **Divi → Theme Options → General → Google Fonts** deaktivieren
3. Font-Dateien in `themes/mein-child-theme/fonts/` ablegen
4. Library-Dateien in `themes/mein-child-theme/js/libs/` ablegen
5. Browser-Cache leeren und testen
