# Praxisbeispiel: App-Landingpage

Moderne Landingpage für eine mobile App — mit Three.js-Hintergrund, GSAP-Scroll-Animationen, Feature-Slider und Download-CTA.

## Zielstruktur

- Fullscreen Hero mit Three.js-Partikel-Hintergrund
- Horizontal scrollendes Feature-Showcase
- Screenshot-Slider mit Swiper.js
- Testimonials-Bereich
- Download-Buttons (App Store / Google Play)

## 1. Projektsetup

```text
/divi-install-docker
Erstelle lokale Umgebung für App-Landingpage.
```

```text
/divi-childtheme
Theme-Name: "App Child"
Primärfarbe: #6c5ce7
Sekundärfarbe: #a29bfe
Schriften: Inter (lokal)
```

## 2. Three.js Partikel-Hintergrund im Hero

```javascript
// Partikel-System für Hero-Background
function initPartikel() {
    const canvas = document.getElementById('hero-canvas');
    if (!canvas || typeof THREE === 'undefined') return;

    const scene    = new THREE.Scene();
    const camera   = new THREE.PerspectiveCamera(75, canvas.clientWidth / canvas.clientHeight, 0.1, 100);
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
    renderer.setSize(canvas.clientWidth, canvas.clientHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    camera.position.z = 3;

    // Partikel-Geometrie
    const anzahl  = 2000;
    const positionen = new Float32Array(anzahl * 3);
    for (let i = 0; i < anzahl * 3; i++) {
        positionen[i] = (Math.random() - 0.5) * 10;
    }
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.BufferAttribute(positionen, 3));

    const mat = new THREE.PointsMaterial({ size: 0.015, color: 0x6c5ce7, transparent: true, opacity: 0.8 });
    const partikel = new THREE.Points(geo, mat);
    scene.add(partikel);

    let mausX = 0, mausY = 0;
    document.addEventListener('mousemove', function (e) {
        mausX = (e.clientX / window.innerWidth  - 0.5) * 0.5;
        mausY = (e.clientY / window.innerHeight - 0.5) * 0.5;
    });

    let rafId;
    function tick() {
        rafId = requestAnimationFrame(tick);
        partikel.rotation.y += 0.001 + mausX * 0.002;
        partikel.rotation.x += 0.0005 + mausY * 0.001;
        renderer.render(scene, camera);
    }

    // Nur rendern wenn sichtbar
    new IntersectionObserver(entries => {
        if (entries[0].isIntersecting) tick();
        else cancelAnimationFrame(rafId);
    }, { threshold: 0.1 }).observe(canvas);

    window.addEventListener('resize', function () {
        camera.aspect = canvas.clientWidth / canvas.clientHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(canvas.clientWidth, canvas.clientHeight);
    });
}
```

```html
<!-- Im Divi Code-Modul (Hero-Sektion) -->
<canvas id="hero-canvas" style="position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:0;"></canvas>
```

```css
/* Hero-Sektion: Position für Canvas */
.hero-app-sektion {
    position: relative;
    overflow: hidden;
}
.hero-app-sektion .et_pb_row {
    position: relative;
    z-index: 1; /* Inhalt über Canvas */
}
```

## 3. Horizontales Feature-Showcase mit GSAP

```javascript
function initHorizontalScroll() {
    const container = document.querySelector('.features-horizontal');
    if (!container) return;

    const items = container.querySelectorAll('.feature-item');
    const breite = items.length * 100; // vw

    gsap.to(container, {
        x: () => -(container.scrollWidth - window.innerWidth),
        ease: 'none',
        scrollTrigger: {
            trigger: '.features-sticky-wrapper',
            pin: true,
            scrub: 1,
            end: () => '+=' + (container.scrollWidth - window.innerWidth),
        },
    });

    // Feature-Items einzeln einblenden
    items.forEach(function (item) {
        gsap.from(item, {
            scrollTrigger: {
                trigger: item,
                containerAnimation: gsap.getProperty(container, 'x') !== undefined
                    ? gsap.getTweensOf(container)[0] : null,
                start: 'left 80%',
            },
            opacity: 0,
            scale: 0.9,
            duration: 0.6,
        });
    });
}
```

```html
<!-- Divi Code-Modul — Features Wrapper -->
<div class="features-sticky-wrapper">
    <div class="features-horizontal">
        <div class="feature-item">
            <div class="feature-icon">📱</div>
            <h3>Feature 1</h3>
            <p>Beschreibung des ersten Features.</p>
        </div>
        <div class="feature-item">
            <div class="feature-icon">⚡</div>
            <h3>Feature 2</h3>
            <p>Beschreibung des zweiten Features.</p>
        </div>
        <div class="feature-item">
            <div class="feature-icon">🔒</div>
            <h3>Feature 3</h3>
            <p>Beschreibung des dritten Features.</p>
        </div>
    </div>
</div>
```

```css
.features-sticky-wrapper { height: 400vh; } /* Scroll-Raum für Pin */
.features-horizontal {
    display: flex;
    width: max-content;
    will-change: transform;
}
.feature-item {
    width: 100vw;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 40px;
}
```

## 4. Screenshot-Slider (Swiper.js)

```html
<!-- Im Divi Code-Modul -->
<div class="swiper screenshots-slider">
    <div class="swiper-wrapper">
        <div class="swiper-slide">
            <img src="BILD_URL_1" alt="App Screenshot 1" loading="lazy">
        </div>
        <div class="swiper-slide">
            <img src="BILD_URL_2" alt="App Screenshot 2" loading="lazy">
        </div>
        <div class="swiper-slide">
            <img src="BILD_URL_3" alt="App Screenshot 3" loading="lazy">
        </div>
    </div>
    <div class="swiper-pagination"></div>
</div>
```

```javascript
new Swiper('.screenshots-slider', {
    slidesPerView: 1.3,
    spaceBetween: 20,
    centeredSlides: true,
    loop: true,
    pagination: { el: '.swiper-pagination', clickable: true },
    breakpoints: {
        768:  { slidesPerView: 2.5 },
        1200: { slidesPerView: 3.5 },
    },
    autoplay: { delay: 3000, pauseOnMouseEnter: true },
});
```

```css
.screenshots-slider .swiper-slide {
    border-radius: 20px;
    overflow: hidden;
    transform: scale(0.9);
    transition: transform 0.4s ease;
}
.screenshots-slider .swiper-slide-active { transform: scale(1); }
.screenshots-slider img { width: 100%; height: auto; display: block; }
```

## 5. Download-Buttons (DSGVO-konform)

```html
<!-- App Store / Google Play — eigene SVG-Icons lokal, kein CDN -->
<div class="download-buttons">
    <a href="#" class="download-btn download-apple" aria-label="Im App Store laden">
        <img src="/wp-content/themes/mein-child/img/badge-appstore.svg"
             alt="Auf dem App Store laden" width="160" height="53">
    </a>
    <a href="#" class="download-btn download-google" aria-label="Bei Google Play laden">
        <img src="/wp-content/themes/mein-child/img/badge-googleplay.svg"
             alt="Jetzt bei Google Play" width="180" height="53">
    </a>
</div>
```

```css
.download-buttons { display: flex; gap: 16px; flex-wrap: wrap; }
.download-btn img {
    transition: transform 0.2s ease, opacity 0.2s ease;
    height: 53px; width: auto;
}
.download-btn:hover img { transform: translateY(-3px); opacity: 0.85; }
```

> **Hinweis:** App Store und Google Play Badges sind offizielle Assets — keine Drittanbieter-Versionen von CDNs laden, sondern direkt von Apple/Google herunterladen und lokal einbinden.

## 6. Scroll-Fortschrittsbalken

```javascript
// Scroll-Fortschrittsbalken oben auf der Seite
function initScrollProgress() {
    const balken = document.getElementById('scroll-progress');
    if (!balken) return;

    gsap.to(balken, {
        scaleX: 1,
        ease: 'none',
        scrollTrigger: {
            trigger: document.body,
            start: 'top top',
            end: 'bottom bottom',
            scrub: 0,
        },
    });
}
```

```html
<!-- Im Header-Code-Modul oder direkt nach <body> via wp_body_open -->
<div id="scroll-progress" style="
    position: fixed; top: 0; left: 0; right: 0; height: 3px;
    background: #6c5ce7; transform-origin: left; transform: scaleX(0);
    z-index: 99999; pointer-events: none;
"></div>
```
