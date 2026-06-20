# Library-Referenz

Alle vom Skill unterstützten Libraries — mit Downloadquellen, Lizenzen, CDN-Alternativen und Verwendungshinweisen.

## Wichtiger Grundsatz

Alle Libraries werden **lokal eingebunden** — kein CDN, kein externer Server. Das ist:
- **DSGVO-konform** (keine IPs an externe Server)
- **Schneller** (kein DNS-Lookup, kein externes Netzwerk)
- **Offline-fähig** (lokale Entwicklung funktioniert)

---

## GSAP — GreenSock Animation Platform

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | 3.12.5+ |
| Lizenz | No-Charge License (seit 30. April 2025) |
| Kommerziell nutzbar | Ja, vollständig |
| Kostenlos | Ja |
| Download | gsap.com/docs/v3/Installation |

**Enthaltene Plugins (alle kostenlos):**
- ScrollTrigger — Scroll-basierte Animationen
- SplitText — Text in Zeichen/Wörter/Zeilen aufteilen
- MorphSVG — SVG-Pfad-Morphing
- DrawSVG — SVG-Pfade zeichnen
- Draggable — Drag & Drop
- Flip — FLIP-Animationen für Layout-Wechsel
- MotionPath — Animationen entlang eines Pfades

**Einschränkung:** Nicht in visuellen No-Code-Animationsbauern einsetzen, die mit Webflow konkurrieren.

**Lokale Dateien:**
```
js/libs/gsap.min.js
js/libs/ScrollTrigger.min.js
js/libs/SplitText.min.js
```

**WordPress-Enqueue:**
```php
wp_enqueue_script('gsap', $uri . '/js/libs/gsap.min.js', [], '3.12.5', true);
wp_enqueue_script('gsap-st', $uri . '/js/libs/ScrollTrigger.min.js', ['gsap'], '3.12.5', true);
```

---

## Three.js — 3D-Grafik im Browser

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | r175 |
| Lizenz | MIT |
| Kommerziell nutzbar | Ja |
| Kostenlos | Ja |
| Download | threejs.org / github.com/mrdoob/three.js |

**Verwendung in WordPress:**
- Canvas-Element in Divi Code-Modul einbetten
- IntersectionObserver für Render-Pause nutzen (GPU-Schonung)
- `alpha: true` für transparenten Hintergrund

**Lokale Datei:**
```
js/libs/three.min.js
```

---

## AOS — Animate On Scroll Library

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | 2.3.4 |
| Lizenz | MIT |
| Kommerziell nutzbar | Ja |
| Kostenlos | Ja |
| Download | michalsnik.github.io/aos / npm: `aos` |

**Besonderheit für Divi:** `startEvent: 'load'` statt Standard-`'DOMContentLoaded'`

**Lokale Dateien:**
```
css/libs/aos.css
js/libs/aos.min.js
```

---

## Lenis — Smooth Scroll

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | 1.3.23 |
| Lizenz | MIT |
| Kommerziell nutzbar | Ja |
| Kostenlos | Ja |
| Download | lenis.dev / npm: `lenis` |

**Besonderheit für Divi:**
1. Divi Smooth Scroll in Theme Options deaktivieren
2. Builder-Zustand prüfen bevor Lenis initialisiert wird

**Lokale Datei:**
```
js/libs/lenis.min.js
```

---

## Vanilla Tilt.js — 3D-Hover-Effekte

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | 1.8.1 |
| Lizenz | MIT |
| Kommerziell nutzbar | Ja |
| Kostenlos | Ja |
| Download | micku7zu.github.io/vanilla-tilt.js |

**Verwendung:**
```javascript
VanillaTilt.init(document.querySelectorAll('.tilt-element'), {
    max: 15,
    speed: 400,
    glare: true,
    'max-glare': 0.3,
});
```

**Lokale Datei:**
```
js/libs/vanilla-tilt.min.js
```

---

## Alpine.js — UI-Interaktivität

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | 3.15.12 |
| Lizenz | MIT |
| Kommerziell nutzbar | Ja |
| Kostenlos | Ja |
| Download | alpinejs.dev / npm: `alpinejs` |

**Besonderheit für Divi:** Immer im Divi Code-Modul nutzen — `wp_kses_post()` entfernt `x-*`-Attribute.

**Lokale Datei:**
```
js/libs/alpine.min.js
```

**WordPress-Enqueue:**
```php
// defer ist Pflicht — Alpine braucht defer!
wp_enqueue_script('alpine', $uri . '/js/libs/alpine.min.js', [], '3.15.12',
    ['in_footer' => true, 'strategy' => 'defer']);
```

---

## Swiper.js — Slider und Karussells

| Eigenschaft | Wert |
|-------------|------|
| Aktuelle Version | 12.2.0 |
| Lizenz | MIT |
| Kommerziell nutzbar | Ja |
| Kostenlos | Ja |
| Download | swiperjs.com |

**Breaking Changes in v12:**
- Kein SCSS/Less mehr — nur noch CSS Custom Properties für Theming
- Navigation-Icons sind jetzt Inline-SVG (kein Font Awesome mehr)

**Theming via CSS:**
```css
.swiper {
    --swiper-theme-color: #ce1517;
    --swiper-navigation-size: 28px;
    --swiper-pagination-bullet-size: 10px;
}
```

**Lokale Dateien:**
```
css/libs/swiper-bundle.min.css
js/libs/swiper-bundle.min.js
```

---

## Schriften — Lokale Alternativen zu Google Fonts

| Schrift | Quelle | Lizenz |
|---------|--------|--------|
| Open Sans | google-webfonts-helper.herokuapp.com | Apache 2.0 |
| Inter | rsms.me/inter | SIL Open Font |
| Roboto | google-webfonts-helper.herokuapp.com | Apache 2.0 |
| Montserrat | google-webfonts-helper.herokuapp.com | SIL Open Font |
| Lato | google-webfonts-helper.herokuapp.com | SIL Open Font |
| Source Sans Pro | google-webfonts-helper.herokuapp.com | SIL Open Font |

Alle über `google-webfonts-helper.herokuapp.com` als WOFF2 + WOFF herunterladen — ohne Internetzugang zu Google.

**Alternativer EU-CDN (wenn keine lokale Einbindung gewünscht):**
```
https://fonts.bunny.net/css?family=open-sans:400,700
```

---

## Icons — Kommerziell nutzbare Icon-Sets

| Icon-Set | Lizenz | Kostenlos | Lokal |
|----------|--------|-----------|-------|
| Heroicons | MIT | Ja | Ja (SVG-Sprites) |
| Feather Icons | MIT | Ja | Ja (SVG) |
| Phosphor Icons | MIT | Ja | Ja (SVG / CSS) |
| Bootstrap Icons | MIT | Ja | Ja (SVG-Sprite / CSS) |
| Remix Icon | Apache 2.0 | Ja | Ja |
| Font Awesome Free | CC BY 4.0 / MIT / OFL | Ja | Ja (Subset wählen) |

**Empfehlung:** SVG-Sprites lokal einbinden statt Font-Dateien. Besser für Performance und DSGVO.

**Nicht verwenden:** Flaticon, Iconfinder (Lizenz oft unklar für Kundenwebsites), Google Material Icons via CDN.
