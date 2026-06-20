# Divi-Quirks und Fixes

Gesammelte Eigenheiten von Divi 5 + WordPress mit bewährten Lösungen. Wer diese kennt, spart Stunden.

---

## JavaScript und jQuery

### Das `$`-Problem

WordPress setzt jQuery in den `noConflict`-Modus — `$` ist nicht mehr das jQuery-Objekt.

```javascript
// FALSCH — wirft "$ is not a function" in WordPress
$(document).ready(function() { ... });

// RICHTIG — jQuery statt $
jQuery(document).ready(function($) {
    // Hier drin darf $ wieder verwendet werden!
    $('.mein-element').fadeIn();
});

// ODER — modernes JavaScript (kein jQuery nötig)
document.addEventListener('DOMContentLoaded', function() {
    document.querySelector('.mein-element').style.display = 'block';
});
```

---

## GSAP und ScrollTrigger in Divi

### Problem: Falsche Trigger-Positionen

**Ursache:** Divi lädt Bilder lazy — wenn `DOMContentLoaded` feuert, haben Bilder noch keine Höhe, ScrollTrigger berechnet falsche Positionen.

**Fix:**
```javascript
// window.load abwarten, DANN ScrollTrigger initialisieren
window.addEventListener('load', function() {
    gsap.registerPlugin(ScrollTrigger);
    ScrollTrigger.refresh(); // Nach dem Bild-Laden neu berechnen
    // Animationen hier...
});
```

### Problem: Animationen laufen im Divi Builder

**Ursache:** GSAP startet auch im Visual Builder (wp-admin).

**Fix:**
```javascript
// Builder erkennen und ausschließen
if (document.body.classList.contains('et-fb') ||
    document.body.classList.contains('wp-admin')) {
    return; // Kein GSAP im Builder!
}

// Vorschau-URL ausschließen
const params = new URLSearchParams(window.location.search);
if (params.has('et_fb') || params.has('et_pb_preview')) {
    return;
}
```

### Problem: `pin: true` bricht Divi Dot-Navigation

**Ursache:** Divi's `.et-dot-nav` ist `position: fixed` — Pinning-Container und Fixed-Elements interagieren problematisch.

**Fix:** Divi Dot Navigation in den Einstellungen deaktivieren wenn Pinning-Sektionen eingesetzt werden, oder `pin: false` nutzen und alternativ `pinnedContainer` mit einem eigenen Container ohne Divi-Nav verwenden.

---

## AOS — Animate On Scroll

### Problem: Keine Animationen

**Ursache:** AOS wartet standardmäßig auf `DOMContentLoaded`, aber Divi-Elemente werden nach dem DOM-Ready noch geladen.

**Fix:**
```javascript
AOS.init({
    startEvent: 'load', // NICHT 'DOMContentLoaded'
    duration: 800,
    once: true,
});
```

---

## Lenis Smooth Scroll

### Problem: Doppelter Scroll-Effekt

**Ursache:** Divi hat sein eigenes Smooth Scroll.

**Fix:** In **Divi → Theme Options → General** → **Smooth Scrolling** auf **Aus** stellen.

---

## Alpine.js

### Problem: `x-*`-Attribute verschwinden

**Ursache:** Wenn Alpine.js-Code über den normalen WordPress-Content eingegeben wird (z.B. Classic Editor, Shortcode), filtert `wp_kses_post()` alle unbekannten Attribute wie `x-data`, `@click`, `x-show` heraus.

**Fix:** Alpine.js-Code IMMER im **Divi Code-Modul** einsetzen. Das Divi Code-Modul verwendet kein `wp_kses_post()` und lässt den Code unverändert durch.

```html
<!-- Im Divi Code-Modul — funktioniert -->
<div x-data="{ offen: false }">
    <button @click="offen = !offen">Öffnen</button>
    <div x-show="offen">Inhalt</div>
</div>
```

---

## Google Fonts in Divi deaktivieren

**Problem:** Auch mit lokalem Font-Setup lädt Divi Fonts von Google.

**Fix:**
1. **Divi → Theme Options → General** → **Google Fonts** auf **Nein** stellen
2. Eigene Fonts lokal bereitstellen (siehe [DSGVO und Fonts](DSGVO-und-Fonts))

---

## CSS Spezifität in Divi

Divi generiert Inline-Styles und hochspezifische Selektoren. Eigenes CSS muss oft überspezifiziert werden.

```css
/* Divi-Inline-Style überschreiben */
.et_pb_section_0.et_pb_section {
    background-color: #ce1517 !important;
}

/* Divi Button überschreiben */
.et_pb_button.et_pb_button_0 {
    border-color: #ce1517;
    color: #ce1517;
}

/* Hover-State */
.et_pb_button.et_pb_button_0:hover {
    background-color: #ce1517;
    color: #ffffff;
}
```

**Divi CSS Custom Properties nutzen (sauberer):**
```css
:root {
    --gcid-primary-color: #ce1517;
    --gcid-secondary-color: #e01915;
}
```

---

## Divi CSS-Selektoren Referenz

| Element | Selektor | Hinweis |
|---------|---------|---------|
| Sektion | `.et_pb_section` | + `.et_pb_section_X` (Index) |
| Fullwidth Sektion | `.et_pb_fullwidth_section` | |
| Zeile | `.et_pb_row` | |
| Spalte | `.et_pb_column` | |
| Jedes Modul | `.et_pb_module` | |
| Text-Modul | `.et_pb_text` | + `.et_pb_text_X` |
| Bild-Modul | `.et_pb_image` | |
| Button-Modul | `.et_pb_button_module` | |
| Button-Element | `.et_pb_button` | |
| Blurb | `.et_pb_blurb` | |
| Slider | `.et_pb_slider` | |
| Header | `#page-container` | |
| Haupt-Navigation | `#main-header` | |
| Footer | `#main-footer` | |
| Seiteninhalt | `#main-content` | |
| Visual Builder aktiv | `body.et-fb` | CSS-Klasse am Body |

---

## Horizontal Scrolling in Divi

Volle Breite über den Viewport hinaus kann zu ungewolltem horizontalen Scroll führen.

```css
/* Overflow verhindern */
body, #page-container, #main-content {
    overflow-x: hidden;
}

/* Divi-Sektionen auf volle Viewport-Breite */
.et_pb_section {
    width: 100vw;
    position: relative;
    left: 50%;
    right: 50%;
    margin-left: -50vw;
    margin-right: -50vw;
}
```

---

## Performance — Divi-Scripts deregistrieren

Nicht benötigte Divi-Scripts deaktivieren:

```php
add_action('wp_enqueue_scripts', function() {
    // Divi Fitvids (für responsive Videos) — deaktivieren wenn nicht benötigt
    wp_dequeue_script('fitvids');

    // Divi Magnific Popup — deaktivieren wenn keine Lightboxen
    wp_dequeue_script('magnific-popup');
    wp_dequeue_style('magnific-popup');

    // Divi eigenes Smooth Scroll — deaktivieren wenn Lenis verwendet wird
    // (besser: über Theme Options → Smooth Scrolling aus)
}, 99);
```

---

## Divi 5 vs. Divi 4 — Was sich geändert hat

| Bereich | Divi 4 | Divi 5 |
|---------|---------|--------|
| Builder | Shortcode-basiert | Block-Format (JSON) |
| Frontend | PHP-Rendering | React (Client) |
| CSS | 860 KB | 54 KB (Dynamic CSS) |
| JS | 276 KB | 45 KB |
| Module-API | `ET_Builder_Module` PHP | React/TSX + `module.json` |
| D4-Module | Nativ | Compatibility-Layer |

**Wichtig:** Divi 4 Plugins laufen über eine Compatibility-Layer in Divi 5 — Performance-Vorteile von D5 werden dabei nicht genutzt. Für neue Projekte direkte D5 Native Module bevorzugen.

---

## Häufige Fehler und Lösungen

| Fehler | Ursache | Fix |
|--------|---------|-----|
| Weiße Seite | PHP Fatal Error | `WP_DEBUG` aktivieren, Log prüfen |
| Builder lädt nicht | JS-Fehler | Browser-Konsole prüfen, Plugins deaktivieren |
| Änderungen verschwinden | Browser-Cache | Hard-Reload `Cmd+Shift+R` / `Ctrl+Shift+R` |
| Child-Theme überschreibt nichts | Falscher Hook | Priority auf 20+ setzen |
| GSAP-Positionen falsch | Lazy-Loading | `window.load` + `ScrollTrigger.refresh()` |
| Google Fonts werden trotzdem geladen | Divi-Einstellung | Theme Options → Google Fonts → Nein |
| Alpine `x-data` weg | `wp_kses_post` | Divi Code-Modul verwenden |
| Swiper keine Styles | CSS fehlt | `swiper-bundle.min.css` einbinden |
