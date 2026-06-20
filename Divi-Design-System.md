# Divi Design System

Globale Farben, CSS Custom Properties, Fluid Typography mit `clamp()`, Button-Presets und Spacing-System — für konsistente Projekte die einfach zu warten sind.

## Warum ein Design System?

Ohne Design System änderst du eine Farbe in 47 Modulen einzeln. Mit Design System änderst du eine CSS-Variable — und alles zieht mit.

## Schritt 1 — Divi Global Colors

```
Divi Customize → Global Colors
```

Empfohlene Struktur:

| Name | CSS Variable | Verwendung |
|------|-------------|-----------|
| Primär | `--clr-primary` | Buttons, Links, Akzente |
| Primär Hell | `--clr-primary-light` | Hover-Zustände |
| Primär Dunkel | `--clr-primary-dark` | Active-Zustände |
| Text | `--clr-text-dark` | Fließtext, Überschriften |
| Text Mittel | `--clr-text-mid` | Sekundärtext, Captions |
| Hintergrund | `--clr-bg` | Seiten-Hintergrund |
| Hintergrund Alt | `--clr-bg-alt` | Abwechselnde Sektionen |
| Akzent | `--clr-accent` | Hervorhebungen, Tags |
| Rand | `--clr-border` | Trennlinien, Card-Ränder |

## Schritt 2 — CSS Custom Properties im Child-Theme

```css
/* css/design-tokens.css */
:root {
    /* — Farben — */
    --clr-primary:        #ce1517;
    --clr-primary-light:  #e01915;
    --clr-primary-dark:   #a01012;
    --clr-text-dark:      #333333;
    --clr-text-mid:       #666666;
    --clr-text-light:     #999999;
    --clr-bg:             #ffffff;
    --clr-bg-alt:         #f8f8f8;
    --clr-accent:         #1a1a2e;
    --clr-border:         #e5e5e5;

    /* — Fluid Typografie — */
    --fs-xs:   clamp(0.75rem,  0.5vw  + 0.65rem, 0.875rem);
    --fs-sm:   clamp(0.875rem, 0.6vw  + 0.75rem, 1rem);
    --fs-base: clamp(1rem,     0.8vw  + 0.85rem, 1.125rem);
    --fs-md:   clamp(1.125rem, 1vw    + 0.95rem, 1.375rem);
    --fs-lg:   clamp(1.375rem, 1.5vw  + 1.1rem,  1.875rem);
    --fs-xl:   clamp(1.75rem,  2.5vw  + 1.2rem,  2.5rem);
    --fs-2xl:  clamp(2.25rem,  4vw    + 1.4rem,  3.5rem);
    --fs-3xl:  clamp(3rem,     6vw    + 1.5rem,  5rem);

    /* — Spacing (8px-Raster) — */
    --sp-1:   0.5rem;   /*  8px */
    --sp-2:   1rem;     /* 16px */
    --sp-3:   1.5rem;   /* 24px */
    --sp-4:   2rem;     /* 32px */
    --sp-6:   3rem;     /* 48px */
    --sp-8:   4rem;     /* 64px */
    --sp-12:  6rem;     /* 96px */
    --sp-16:  8rem;     /* 128px */

    /* — Radius — */
    --radius-sm:   4px;
    --radius-md:   8px;
    --radius-lg:   16px;
    --radius-xl:   24px;
    --radius-full: 9999px;

    /* — Schatten — */
    --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
    --shadow-md: 0 4px 16px rgba(0,0,0,0.10);
    --shadow-lg: 0 8px 32px rgba(0,0,0,0.15);
    --shadow-xl: 0 16px 48px rgba(0,0,0,0.18);

    /* — Übergänge — */
    --transition-fast:   150ms ease;
    --transition-normal: 300ms ease;
    --transition-slow:   600ms ease;
}
```

## Fluid Typography — Wie clamp() funktioniert

```
clamp(MINIMUM, BEVORZUGT, MAXIMUM)
```

Der mittlere Wert skaliert flüssig — ohne Media-Queries:

```
Beispiel: h1 soll zwischen 28px (Mobil) und 60px (Desktop) skalieren
Viewport-Spanne: 320px → 1440px

Steigung    = (60 - 28) / (1440 - 320) = 32 / 1120 ≈ 2.86vw
Offset      = 28px - (0.0286 × 320)    ≈ 18.85px ≈ 1.18rem

Ergebnis: clamp(1.75rem, 2.86vw + 1.18rem, 3.75rem)
```

### Online-Rechner
Für schnelle Berechnung: **utopia.fyi/type/calculator** (keine Daten werden dauerhaft gespeichert)

### Fluid Typo in Divi überschreiben

```css
/* style.css */
.et_pb_text h1,
.et_pb_section h1 {
    font-size: var(--fs-3xl) !important;
    line-height: 1.1;
    letter-spacing: -0.02em;
}

.et_pb_text h2 { font-size: var(--fs-2xl) !important; line-height: 1.15; }
.et_pb_text h3 { font-size: var(--fs-xl)  !important; line-height: 1.2;  }
.et_pb_text h4 { font-size: var(--fs-lg)  !important; line-height: 1.3;  }

.et_pb_text p,
.et_pb_text li {
    font-size: var(--fs-base) !important;
    line-height: 1.7;
}
```

### Fluid Sektions-Abstände

```css
/* Normaler Abstand */
.et_pb_section {
    padding-top:    clamp(3rem, 8vw, 8rem) !important;
    padding-bottom: clamp(3rem, 8vw, 8rem) !important;
}

/* Enger Abstand — CSS Klasse "eng" im Modul setzen */
.et_pb_section.eng {
    padding-top:    clamp(1.5rem, 4vw, 4rem) !important;
    padding-bottom: clamp(1.5rem, 4vw, 4rem) !important;
}

/* Kein Abstand — CSS Klasse "kein-abstand" */
.et_pb_section.kein-abstand {
    padding: 0 !important;
}
```

## Button-Presets

CSS-Klasse im Divi Modul → Advanced → CSS Class eintragen:

```css
/* Primär-Button */
.et_pb_button.btn-primary {
    background-color: var(--clr-primary) !important;
    border-color:     var(--clr-primary) !important;
    color:            #ffffff !important;
    border-radius:    var(--radius-sm) !important;
    font-weight:      600 !important;
    padding:          0.75rem 1.75rem !important;
    letter-spacing:   0.03em !important;
    transition:       background-color var(--transition-fast),
                      transform var(--transition-fast),
                      box-shadow var(--transition-fast) !important;
}
.et_pb_button.btn-primary:hover {
    background-color: var(--clr-primary-dark) !important;
    border-color:     var(--clr-primary-dark) !important;
    transform:        translateY(-2px) !important;
    box-shadow:       var(--shadow-md) !important;
}

/* Outline-Button */
.et_pb_button.btn-outline {
    background-color: transparent !important;
    border-color:     var(--clr-primary) !important;
    border-width:     2px !important;
    color:            var(--clr-primary) !important;
    border-radius:    var(--radius-sm) !important;
    font-weight:      600 !important;
}
.et_pb_button.btn-outline:hover {
    background-color: var(--clr-primary) !important;
    color:            #ffffff !important;
}

/* Ghost-Button (für dunkle Backgrounds) */
.et_pb_button.btn-ghost {
    background-color: rgba(255,255,255,0.12) !important;
    border-color:     rgba(255,255,255,0.5) !important;
    border-width:     2px !important;
    color:            #ffffff !important;
    border-radius:    var(--radius-sm) !important;
    backdrop-filter:  blur(4px) !important;
}
.et_pb_button.btn-ghost:hover {
    background-color: rgba(255,255,255,0.22) !important;
    border-color:     #ffffff !important;
}
```

## Colorscheme Generator (Divi 5.5+)

Der eingebaute Generator erstellt Farbpaletten basierend auf Harmonieregeln:

```
Divi Visual Builder → Design → Colors → Colorscheme Generator

Harmonie-Typen:
  Komplementär  — Gegenüberliegende Farben (maximaler Kontrast)
  Analog        — Benachbarte Farben (harmonisch, ruhig)
  Triadisch     — 3 gleichmäßig verteilte Farben (lebendig)
  Split-Kompl.  — Weicherer Kontrast als Komplementär

→ Gewünschte Farben in Global Colors übernehmen
```

## Sizing Variable in Divi (5.5+)

```
Divi → Design → Typography → Sizing Variable

→ Gibt euch einen visuellen Editor für clamp()-Werte
→ Direkt in Divi-Modulen verwendbar ohne manuelles CSS
```

## Laden in functions.php

```php
add_action('wp_enqueue_scripts', function () {
    // Design Tokens als erstes laden
    wp_enqueue_style(
        'mgd-tokens',
        get_stylesheet_directory_uri() . '/css/design-tokens.css',
        ['divi-style'],
        '1.0.0'
    );

    wp_enqueue_style(
        'mgd-style',
        get_stylesheet_directory_uri() . '/style.css',
        ['mgd-tokens'],
        '1.0.0'
    );
});

// Auch im Builder verfügbar machen
add_action('et_fb_enqueue_assets', function () {
    wp_enqueue_style(
        'mgd-tokens-builder',
        get_stylesheet_directory_uri() . '/css/design-tokens.css',
        [],
        '1.0.0'
    );
});
```

## Praxistipp — Dark Mode Support

```css
@media (prefers-color-scheme: dark) {
    :root {
        --clr-bg:       #1a1a1a;
        --clr-bg-alt:   #242424;
        --clr-text-dark: #f0f0f0;
        --clr-text-mid:  #aaaaaa;
        --clr-border:    #333333;
    }
}
```

> Divi unterstützt Dark Mode nicht nativ — diese Lösung wirkt nur wenn man CSS Custom Properties konsequent verwendet.

## Verwandte Wiki-Seiten

- [Divi Theme Builder](Divi-Theme-Builder) — Design System auf alle Templates anwenden
- [DSGVO und Fonts](DSGVO-und-Fonts) — Schriften ins Design System integrieren
- [Animations-Stack](Animations-Stack) — Animationen mit Design Tokens kombinieren
