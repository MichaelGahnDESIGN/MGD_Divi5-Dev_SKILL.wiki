# Divi Canvas

Divi Canvases (neu in Divi 5) — Popups, Off-Canvas Menüs, Slide-In Panels und modale Overlays außerhalb des normalen Seitenlayouts.

## Was sind Divi Canvases?

Canvases sind separate Layout-Bereiche die:
- Außerhalb des Seiten-Layouts existieren
- Über dem Seiteninhalt eingeblendet werden
- Durch Trigger (Klick, Scroll, Timer, Exit) aktiviert werden
- Mit normalen Divi-Modulen gestaltet werden können

## Canvas anlegen

```
Divi → Theme Builder → Canvases → Neuer Canvas
→ Name: "Kontakt-Popup" (interner Name)
→ Typ: Modal, Off-Canvas Links/Rechts, Vollbild
→ Layout mit Divi-Modulen aufbauen
→ Speichern
```

## Canvas-Typen

| Typ | Beschreibung | Typische Nutzung |
|-----|-------------|-----------------|
| Modal/Popup | Zentriert mit Overlay | Newsletter, Angebote, Bestätigung |
| Off-Canvas Links | Slide von links | Mobile Navigation |
| Off-Canvas Rechts | Slide von rechts | Warenkorb, Filter |
| Vollbild | Ganzer Viewport | Fullscreen-Menü, Begrüßung |
| Slide-In | Ecke einblenden | Cookie-Hinweis, Chat-Opener |

---

## Popup — Vollständiges Beispiel

### CSS

```css
/* Canvas Grundgerüst */
.mgd-canvas {
    position: fixed;
    inset: 0;
    z-index: 99999;
    display: flex;
    align-items: center;
    justify-content: center;
    visibility: hidden;
    pointer-events: none;
}

.mgd-canvas--aktiv {
    visibility: visible;
    pointer-events: all;
}

/* Overlay */
.mgd-canvas__overlay {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.65);
    opacity: 0;
    transition: opacity 300ms ease;
    cursor: pointer;
}

.mgd-canvas--aktiv .mgd-canvas__overlay {
    opacity: 1;
}

/* Popup-Box */
.mgd-canvas__inhalt {
    position: relative;
    background: #ffffff;
    border-radius: 8px;
    padding: 2.5rem;
    width: min(560px, 90vw);
    max-height: 85vh;
    overflow-y: auto;
    transform: scale(0.92) translateY(-16px);
    opacity: 0;
    transition: transform 350ms cubic-bezier(0.34, 1.56, 0.64, 1),
                opacity 250ms ease;
}

.mgd-canvas--aktiv .mgd-canvas__inhalt {
    transform: scale(1) translateY(0);
    opacity: 1;
}

/* Schließen-Button */
.mgd-canvas__schliessen {
    position: absolute;
    top: 1rem;
    right: 1rem;
    width: 2rem;
    height: 2rem;
    background: #f0f0f0;
    border: none;
    border-radius: 50%;
    cursor: pointer;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 150ms ease;
}

.mgd-canvas__schliessen:hover { background: #e0e0e0; }
```

### Off-Canvas Menü (Slide von rechts)

```css
.mgd-canvas--rechts {
    position: fixed;
    top: 0;
    right: 0;
    bottom: 0;
    width: min(360px, 85vw);
    z-index: 99999;
    transform: translateX(100%);
    transition: transform 350ms cubic-bezier(0.4, 0, 0.2, 1);
    background: #ffffff;
    overflow-y: auto;
    visibility: visible;
    pointer-events: none;
}

.mgd-canvas--rechts.mgd-canvas--aktiv {
    transform: translateX(0);
    pointer-events: all;
}
```

---

## JavaScript — Trigger-System

```javascript
// js/divi-canvas.js
(function () {
    'use strict';

    // Divi Builder ausschließen
    if (document.body.classList.contains('et-fb') ||
        new URLSearchParams(window.location.search).has('et_fb')) {
        return;
    }

    // Alle Canvas-Elemente
    const canvasse = document.querySelectorAll('[data-canvas]');
    // Alle Trigger-Elemente
    const trigger  = document.querySelectorAll('[data-canvas-oeffnen]');

    // Canvas öffnen
    function oeffne(canvasId) {
        const canvas = document.querySelector('[data-canvas="' + canvasId + '"]');
        if (!canvas) return;
        canvas.classList.add('mgd-canvas--aktiv');
        document.body.classList.add('mgd-canvas-offen');
        document.body.style.overflow = 'hidden';
        // iOS: Scroll-Position merken
        document.body.dataset.scrollpos = window.scrollY;
    }

    // Canvas schließen
    function schliesse() {
        canvasse.forEach(function (c) {
            c.classList.remove('mgd-canvas--aktiv');
        });
        document.body.classList.remove('mgd-canvas-offen');
        document.body.style.overflow = '';
        // iOS: Position wiederherstellen
        if (document.body.dataset.scrollpos) {
            window.scrollTo(0, parseInt(document.body.dataset.scrollpos));
        }
    }

    // Trigger-Buttons
    trigger.forEach(function (btn) {
        btn.addEventListener('click', function (e) {
            e.preventDefault();
            oeffne(btn.dataset.canvasOeffnen);
        });
    });

    // Overlay-Klick schließt
    document.addEventListener('click', function (e) {
        if (e.target.classList.contains('mgd-canvas__overlay') ||
            e.target.classList.contains('mgd-canvas__schliessen')) {
            schliesse();
        }
    });

    // Escape-Taste schließt
    document.addEventListener('keydown', function (e) {
        if (e.key === 'Escape') schliesse();
    });

    // Öffentliche API
    window.MGDCanvas = { oeffne: oeffne, schliesse: schliesse };

}());
```

### HTML-Struktur im Divi Code-Modul

```html
<!-- Trigger-Button -->
<button class="et_pb_button btn-primary" data-canvas-oeffnen="kontakt-popup">
    Kontakt aufnehmen
</button>

<!-- Canvas-Popup (z.B. im Footer-Bereich via Theme Builder) -->
<div class="mgd-canvas" data-canvas="kontakt-popup">
    <div class="mgd-canvas__overlay"></div>
    <div class="mgd-canvas__inhalt">
        <button class="mgd-canvas__schliessen" aria-label="Schließen">✕</button>
        <h2>Jetzt Kontakt aufnehmen</h2>
        <!-- Divi Kontaktformular oder CF7 hier -->
    </div>
</div>
```

---

## Scroll-Trigger Popup

```javascript
// Popup nach 60% Scrollen — einmal pro Session
(function () {
    if (document.body.classList.contains('et-fb')) return;
    if (sessionStorage.getItem('mgd-scroll-popup')) return;

    function check() {
        const scrolled = (window.scrollY + window.innerHeight) / document.body.scrollHeight;
        if (scrolled >= 0.6) {
            window.removeEventListener('scroll', check);
            window.MGDCanvas && window.MGDCanvas.oeffne('newsletter-popup');
            sessionStorage.setItem('mgd-scroll-popup', '1');
        }
    }

    window.addEventListener('scroll', check, { passive: true });
}());
```

## Exit-Intent Popup

```javascript
// Popup wenn Maus den Browser oben verlässt — einmal pro Session
(function () {
    if (document.body.classList.contains('et-fb')) return;
    if (sessionStorage.getItem('mgd-exit-popup')) return;
    if ('ontouchstart' in window) return; // Nur Desktop

    let ausgeloest = false;

    document.addEventListener('mouseleave', function (e) {
        if (e.clientY > 10 || ausgeloest) return;
        ausgeloest = true;
        window.MGDCanvas && window.MGDCanvas.oeffne('exit-popup');
        sessionStorage.setItem('mgd-exit-popup', '1');
    });
}());
```

## Timer-Popup

```javascript
// Popup nach 8 Sekunden — einmal pro Session
(function () {
    if (document.body.classList.contains('et-fb')) return;
    if (sessionStorage.getItem('mgd-timer-popup')) return;

    setTimeout(function () {
        window.MGDCanvas && window.MGDCanvas.oeffne('willkommen-popup');
        sessionStorage.setItem('mgd-timer-popup', '1');
    }, 8000);
}());
```

---

## Einbinden in functions.php

```php
add_action('wp_enqueue_scripts', function () {
    if (is_admin()) return;

    wp_enqueue_script(
        'mgd-canvas',
        get_stylesheet_directory_uri() . '/js/divi-canvas.js',
        [],
        '1.0.0',
        ['strategy' => 'defer', 'in_footer' => true]
    );
});
```

---

## iOS Scroll-Lock Fix

iOS ignoriert `overflow: hidden` auf dem `body`. Fix:

```css
body.mgd-canvas-offen {
    overflow: hidden;
    position: fixed;      /* iOS Fix */
    width: 100%;
    /* Scrollposition via JS wiederherstellen beim Schließen */
}
```

---

## Barrierefreiheit

```javascript
// Fokus beim Öffnen auf ersten fokussierbaren Element setzen
function oeffne(canvasId) {
    // ... (siehe oben)

    // Fokus setzen
    setTimeout(function () {
        const erstesFokus = canvas.querySelector(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
        );
        if (erstesFokus) erstesFokus.focus();
    }, 350); // Nach Animation
}
```

```html
<!-- ARIA für Screen Reader -->
<div class="mgd-canvas" data-canvas="kontakt-popup"
     role="dialog" aria-modal="true" aria-label="Kontakt aufnehmen">
```

---

## Checkliste

- [ ] Canvas im Theme Builder erstellt
- [ ] Trigger-Button mit `data-canvas-oeffnen` versehen
- [ ] Canvas-Element mit `data-canvas` ID versehen
- [ ] Schließen per Button, Overlay-Klick und Escape-Taste
- [ ] `sessionStorage` verhindert Popup-Spam
- [ ] iOS Scroll-Lock Fix aktiv
- [ ] Divi Builder ausgeschlossen (`et-fb`)
- [ ] Mobile getestet (320px Minimum-Breite)
- [ ] ARIA-Attribute für Barrierefreiheit
- [ ] Kein Popup beim ersten Seitenbesuch der direkt springt (mind. 3s Delay oder Scroll)

---

## Verwandte Wiki-Seiten

- [Animations-Stack](Animations-Stack) — Canvas-Animationen mit GSAP verfeinern
- [Divi Theme Builder](Divi-Theme-Builder) — Canvas global verfügbar machen
- [Divi Design System](Divi-Design-System) — Einheitliche Stile für Canvas-Komponenten
