# Animations-Stack

Übersicht aller unterstützten Animations-Libraries — alle lokal einzubinden, alle kostenlos und kommerziell nutzbar.

## Library-Übersicht

| Library | Version | Lizenz | Größe | Hauptzweck |
|---------|---------|--------|-------|-----------|
| Three.js | r175 | MIT | ~600 KB | 3D-Szenen im Browser |
| GSAP + ScrollTrigger | 3.12.5+ | No-Charge | ~50 KB | Hochwertige Animationen |
| GSAP SplitText | 3.12.5+ | No-Charge | ~8 KB | Textanimationen (Chars/Words/Lines) |
| AOS | 2.3.4 | MIT | ~13 KB | Einfache Scroll-Einblendungen |
| Lenis | 1.3.23 | MIT | ~10 KB | Smooth Scroll |
| Vanilla Tilt.js | 1.8.1 | MIT | ~8 KB | 3D-Tilt-Hover-Effekte |
| Alpine.js | 3.15.12 | MIT | ~43 KB | UI-Interaktivität |
| Swiper.js | 12.2.0 | MIT | ~140 KB | Slider/Karussell |

## GSAP — Goldstandard für Animationen

**Lizenz seit 30. April 2025:** Vollständig kostenlos, auch kommerziell (No-Charge License von Webflow). Alle ehemaligen Club-Plugins (ScrollTrigger, SplitText, MorphSVG etc.) sind inklusive.

### Korrekte Initialisierung in Divi

```javascript
document.addEventListener('DOMContentLoaded', function () {
    window.addEventListener('load', function () {

        // Divi Builder ausschließen — sonst Chaos im Editor
        if (document.body.classList.contains('et-fb') ||
            document.body.classList.contains('wp-admin')) {
            return;
        }

        // ?et_fb=1 Vorschau ausschließen
        const params = new URLSearchParams(window.location.search);
        if (params.has('et_fb') || params.has('et_pb_preview')) {
            return;
        }

        gsap.registerPlugin(ScrollTrigger);

        // WICHTIG: Nach Bild-Laden neu berechnen (Divi lazy-loadt!)
        ScrollTrigger.refresh();

        // Divi-Sektionen einblenden
        gsap.from('.et_pb_section', {
            scrollTrigger: {
                trigger: '.et_pb_section',
                start: 'top 85%',
                toggleActions: 'play none none none',
            },
            opacity: 0,
            y: 40,
            duration: 0.8,
            ease: 'power2.out',
        });

    }, false);
});
```

### Bekannte Divi-Quirks mit GSAP

| Problem | Ursache | Fix |
|---------|---------|-----|
| Falsche Trigger-Positionen | Divi lazy-loadt Bilder | `window.load` + `ScrollTrigger.refresh()` |
| Animationen im Builder | GSAP läuft in wp-admin | `et-fb` und `wp-admin` Klasse prüfen |
| Dot Navigation hängt | `pin: true` + Divi Nav inkompatibel | Divi Dot Nav deaktivieren wenn Pinning |
| `$` nicht definiert | WordPress noConflict jQuery | `jQuery()` statt `$()` |

### Selektoren: Divi-Module und Strukturelemente

```css
.et_pb_section    /* Divi Sektion */
.et_pb_row        /* Divi Zeile */
.et_pb_column     /* Divi Spalte */
.et_pb_module     /* Jedes Divi-Modul */
.et_pb_text       /* Text-Modul */
.et_pb_image      /* Bild-Modul */
.et_pb_button     /* Button-Modul */
```

---

## Three.js — 3D-Szenen

### Canvas in WordPress einbetten

```html
<!-- Im Divi Code-Modul oder Page Template -->
<div id="threejs-container" style="width:100%; height:500px; position:relative;">
    <canvas id="threejs-canvas" style="display:block; width:100%; height:100%;"></canvas>
</div>
```

```javascript
// Nur rendern wenn Canvas sichtbar — GPU nicht belasten!
const canvas = document.getElementById('threejs-canvas');
if (!canvas || typeof THREE === 'undefined') return;

// Scene Setup
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, canvas.clientWidth / canvas.clientHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
renderer.setSize(canvas.clientWidth, canvas.clientHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

// Objekt
const geometry = new THREE.TorusKnotGeometry(1, 0.3, 128, 16);
const material = new THREE.MeshStandardMaterial({ color: 0xce1517, metalness: 0.3, roughness: 0.4 });
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);

// Licht
scene.add(new THREE.AmbientLight(0xffffff, 0.5));
const dirLight = new THREE.DirectionalLight(0xffffff, 1);
dirLight.position.set(5, 5, 5);
scene.add(dirLight);
camera.position.z = 3;

// Render-Loop mit IntersectionObserver
let rafId, sichtbar = false;

function tick() {
    if (!sichtbar) return;
    rafId = requestAnimationFrame(tick);
    mesh.rotation.x += 0.005;
    mesh.rotation.y += 0.01;
    renderer.render(scene, camera);
}

new IntersectionObserver(entries => {
    sichtbar = entries[0].isIntersecting;
    if (sichtbar) tick();
    else cancelAnimationFrame(rafId);
}, { threshold: 0.1 }).observe(canvas);

window.addEventListener('resize', () => {
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(canvas.clientWidth, canvas.clientHeight);
});
```

---

## AOS — Animate On Scroll

```php
// functions.php
wp_enqueue_style('aos-css', get_stylesheet_directory_uri() . '/css/libs/aos.css', [], '2.3.4');
wp_enqueue_script('aos', get_stylesheet_directory_uri() . '/js/libs/aos.min.js', [], '2.3.4', true);
```

```javascript
// AOS — startEvent 'load' wegen Divi Lazy-Loading!
AOS.init({
    duration: 800,
    once: true,
    startEvent: 'load',  // NICHT 'DOMContentLoaded' bei Divi
    offset: 80,
});
```

```html
<!-- Divi-Elemente animieren: Custom CSS Class setzen -->
<!-- Modul → Advanced → CSS Class: "mein-element" -->
<!-- Dann per JS: -->
<div data-aos="fade-up" data-aos-duration="1000" data-aos-delay="200">
    Inhalt
</div>
```

**Verfügbare Animationen:** `fade-up`, `fade-down`, `fade-left`, `fade-right`, `zoom-in`, `zoom-out`, `flip-left`, `flip-right`, `slide-up` und mehr.

---

## Lenis — Smooth Scroll

```javascript
// Divi Builder ausschließen
const params = new URLSearchParams(window.location.search);
if (!params.has('et_fb') && !params.has('et_pb_preview')) {
    const lenis = new Lenis({ autoRaf: true });

    // Mit GSAP ScrollTrigger synchronisieren
    lenis.on('scroll', ScrollTrigger.update);
    gsap.ticker.add((time) => { lenis.raf(time * 1000); });
    gsap.ticker.lagSmoothing(0);
}
```

> **Wichtig:** In Divi → Theme Options → General **Divis eigenes Smooth Scroll deaktivieren**, sonst doppelter Scroll-Effekt.

---

## Alpine.js — UI-Interaktivität

```html
<!-- WICHTIG: Immer im Divi Code-Modul verwenden!
     wp_kses_post() entfernt sonst alle x-* Attribute -->

<!-- Akkordeon / FAQ -->
<div x-data="{ offen: false }">
    <button @click="offen = !offen" class="et_pb_button">FAQ öffnen</button>
    <div x-show="offen" x-transition>
        Hier steht die Antwort auf die Frage.
    </div>
</div>

<!-- Tab-Navigation -->
<div x-data="{ aktiv: 'tab1' }">
    <button @click="aktiv = 'tab1'" :class="{ 'active': aktiv === 'tab1' }">Tab 1</button>
    <button @click="aktiv = 'tab2'" :class="{ 'active': aktiv === 'tab2' }">Tab 2</button>
    <div x-show="aktiv === 'tab1'">Inhalt Tab 1</div>
    <div x-show="aktiv === 'tab2'">Inhalt Tab 2</div>
</div>
```

---

## Swiper.js — Slider

```html
<div class="swiper mgd-slider">
    <div class="swiper-wrapper">
        <div class="swiper-slide">Slide 1</div>
        <div class="swiper-slide">Slide 2</div>
        <div class="swiper-slide">Slide 3</div>
    </div>
    <div class="swiper-button-next"></div>
    <div class="swiper-button-prev"></div>
    <div class="swiper-pagination"></div>
</div>
```

```javascript
new Swiper('.mgd-slider', {
    loop: true,
    speed: 600,
    navigation: { nextEl: '.swiper-button-next', prevEl: '.swiper-button-prev' },
    pagination: { el: '.swiper-pagination', clickable: true },
    breakpoints: {
        768: { slidesPerView: 2 },
        1200: { slidesPerView: 3 },
    },
    autoplay: { delay: 4000, pauseOnMouseEnter: true },
});
```

```css
.swiper-button-next, .swiper-button-prev { color: #ce1517; }
.swiper-pagination-bullet-active { background: #ce1517; }
```
