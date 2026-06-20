# GSAP SplitText — Textanimationen

SplitText ist seit April 2025 vollständig kostenlos (GSAP No-Charge License). Es zerlegt Text in animierbare Einheiten: **Zeichen**, **Wörter** und **Zeilen**.

## Lokal einbinden

```
js/libs/gsap.min.js
js/libs/SplitText.min.js
```

```php
// functions.php
wp_enqueue_script('gsap',      $uri . '/js/libs/gsap.min.js',      [], '3.12.5', true);
wp_enqueue_script('splittext', $uri . '/js/libs/SplitText.min.js', ['gsap'], '3.12.5', true);
```

---

## Grundprinzip

```javascript
gsap.registerPlugin(SplitText);

// Text aufteilen
const split = new SplitText('.mein-text', { type: 'chars,words,lines' });

// Ergebnis:
// split.chars  → Array aller Zeichen
// split.words  → Array aller Wörter
// split.lines  → Array aller Zeilen

// Animieren
gsap.from(split.chars, {
    opacity: 0,
    y: 30,
    stagger: 0.02,
    duration: 0.5,
});

// Aufräumen wenn nicht mehr gebraucht
split.revert();
```

---

## Beispiel 1 — Headline Zeichen für Zeichen

```javascript
window.addEventListener('load', function () {
    if (document.body.classList.contains('et-fb') ||
        document.body.classList.contains('wp-admin')) return;

    gsap.registerPlugin(SplitText, ScrollTrigger);

    document.querySelectorAll('.headline-animiert').forEach(function (el) {
        const split = new SplitText(el, { type: 'chars' });

        gsap.from(split.chars, {
            scrollTrigger: {
                trigger: el,
                start: 'top 85%',
            },
            opacity:  0,
            y:        40,
            rotateX:  90,
            stagger:  0.025,
            duration: 0.6,
            ease:     'back.out(1.5)',
            onComplete: () => split.revert(),
        });
    });
});
```

```html
<!-- Divi Text-Modul → Advanced → CSS Class: "headline-animiert" -->
```

---

## Beispiel 2 — Absatz Zeile für Zeile einblenden

```javascript
document.querySelectorAll('.absatz-animiert').forEach(function (el) {
    // overflow: hidden am Container verhindert Clip-Artefakte
    el.style.overflow = 'hidden';

    const split = new SplitText(el, {
        type: 'lines',
        linesClass: 'zeile',    // Jede Zeile bekommt diese Klasse
    });

    gsap.from(split.lines, {
        scrollTrigger: {
            trigger: el,
            start: 'top 80%',
        },
        y:        '100%',       // Von unten ins Bild schieben
        opacity:  0,
        stagger:  0.1,
        duration: 0.7,
        ease:     'power3.out',
    });
});
```

---

## Beispiel 3 — Wörter gestaffelt mit ScrollTrigger

```javascript
document.querySelectorAll('.wort-animation').forEach(function (el) {
    const split = new SplitText(el, { type: 'words' });

    gsap.from(split.words, {
        scrollTrigger: {
            trigger:      el,
            start:        'top 75%',
            toggleActions: 'play none none reverse',
        },
        opacity:  0,
        scale:    0.8,
        filter:   'blur(4px)',
        stagger:  0.05,
        duration: 0.5,
        ease:     'power2.out',
    });
});
```

---

## Beispiel 4 — Zähler / Scrubbed Number Animation

```javascript
// Zahl beim Scrollen hochzählen
document.querySelectorAll('.count-up').forEach(function (el) {
    const zielwert = parseInt(el.dataset.ziel || '100', 10);
    const obj = { wert: 0 };

    gsap.to(obj, {
        scrollTrigger: {
            trigger: el,
            start:   'top 85%',
            scrub:   false,
        },
        wert:     zielwert,
        duration: 2,
        ease:     'power1.out',
        onUpdate: function () {
            el.textContent = Math.round(obj.wert).toLocaleString('de-DE');
        },
    });
});
```

```html
<!-- Im Divi Code-Modul -->
<span class="count-up" data-ziel="2500">0</span>+
```

---

## Wichtige SplitText-Optionen

```javascript
new SplitText('.element', {
    type:        'chars,words,lines',   // Was aufgeteilt wird
    charsClass:  'char',               // CSS-Klasse für jedes Zeichen
    wordsClass:  'wort',               // CSS-Klasse für jedes Wort
    linesClass:  'zeile',              // CSS-Klasse für jede Zeile
    tag:         'span',               // HTML-Tag der Wrapper-Elemente
    lineThreshold: 0.2,                // Toleranz für Zeilenerkennung
});
```

---

## Bekannte Probleme mit Divi

| Problem | Ursache | Fix |
|---------|---------|-----|
| Falsche Zeilenerkennung | Divi setzt andere Schriftgrößen im Builder | `window.load` abwarten, dann initialisieren |
| Text verschwindet nach Animation | `onComplete` fehlt | `split.revert()` in `onComplete` aufrufen |
| Zeilen-Splitting falsch nach Resize | Viewport ändert sich | `ScrollTrigger.addEventListener('refresh', () => split.split())` |
| Sonderzeichen werden getrennt | Unicode-Zeichen | `smartWrap: true` in neueren GSAP-Versionen |

**Resize-Fix:**

```javascript
ScrollTrigger.addEventListener('refresh', function () {
    split.revert();
    split.split({ type: 'chars' });
});
```

---

## CSS-Vorbereitung für Zeilen-Animation

Damit Zeilen-Animationen sauber clippen (kein Overflow sichtbar):

```css
.absatz-animiert {
    overflow: hidden;
}

/* Jede automatisch erzeugte Zeile */
.absatz-animiert .zeile {
    display: block;
    overflow: hidden;
}
```
