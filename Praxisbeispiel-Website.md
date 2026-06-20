# Praxisbeispiel: Unternehmenswebsite

Vollständiges Beispiel einer Unternehmenswebsite mit Divi 5 — von der Projektstruktur bis zur fertigen Seite.

## Projektbeschreibung

Eine klassische Unternehmenswebsite mit:
- Animiertem Hero-Bereich
- Leistungsübersicht mit Icon-Karten
- Team-Sektion mit Hover-Effekten
- Kontaktbereich mit Formular
- Smooth Scroll und ScrollTrigger-Animationen

## 1. Projekt anlegen

```text
/divi-project-filesystem
Projektname: "Unternehmenswebsite"
Typ: WordPress + Divi 5
```

## 2. Child-Theme erstellen

```text
/divi-childtheme
Theme-Name: "Firmenname Child"
Primärfarbe: #2c3e50
Akzentfarbe: #e74c3c
Schriften: Inter 400, 600, 700 (lokal)
```

## 3. Hero-Sektion mit GSAP-Animation

```javascript
// js/main.js — Hero-Elemente gestaffelt einblenden

window.addEventListener('load', function () {
    if (document.body.classList.contains('et-fb') ||
        document.body.classList.contains('wp-admin')) return;
    const params = new URLSearchParams(window.location.search);
    if (params.has('et_fb') || params.has('et_pb_preview')) return;

    gsap.registerPlugin(ScrollTrigger);
    ScrollTrigger.refresh();

    // Hero: Headline + CTA gestaffelt einblenden
    const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });
    tl.from('.hero-headline', { opacity: 0, y: 60, duration: 1 })
      .from('.hero-subline',  { opacity: 0, y: 40, duration: 0.8 }, '-=0.5')
      .from('.hero-cta',      { opacity: 0, y: 30, duration: 0.6 }, '-=0.4');

    // Leistungskarten beim Scrollen einblenden
    gsap.from('.leistung-karte', {
        scrollTrigger: {
            trigger: '.leistungen-sektion',
            start: 'top 75%',
        },
        opacity: 0,
        y: 50,
        stagger: 0.15,
        duration: 0.7,
        ease: 'power2.out',
    });

    // Zähler-Animation für Statistiken
    document.querySelectorAll('.stat-zahl').forEach(function (el) {
        const ziel = parseInt(el.dataset.ziel, 10);
        gsap.from({ wert: 0 }, {
            scrollTrigger: { trigger: el, start: 'top 85%' },
            wert: ziel,
            duration: 2,
            ease: 'power1.out',
            onUpdate: function () {
                el.textContent = Math.round(this.targets()[0].wert);
            },
        });
    });
});
```

## 4. CSS-Anpassungen

```css
/* css/custom.css */

/* Eigene Variablen */
:root {
    --farbe-primaer:   #2c3e50;
    --farbe-akzent:    #e74c3c;
    --farbe-text:      #555555;
    --schrift-basis:   'Inter', Arial, sans-serif;
    --abstand-sektion: 80px;
}

/* Hero */
.hero-sektion { min-height: 90vh; display: flex; align-items: center; }
.hero-headline { font-size: clamp(2rem, 5vw, 4.5rem); line-height: 1.1; font-weight: 700; }

/* Leistungskarten */
.leistung-karte {
    padding: 40px 30px;
    border-radius: 12px;
    background: #ffffff;
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.leistung-karte:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 40px rgba(0,0,0,0.15);
}

/* Statistik-Zähler */
.stat-zahl {
    font-size: clamp(2.5rem, 6vw, 5rem);
    font-weight: 700;
    color: var(--farbe-akzent);
}

/* Mobile */
@media (max-width: 768px) {
    .hero-sektion { min-height: 70vh; padding-top: 80px; }
    :root { --abstand-sektion: 50px; }
}
```

## 5. Divi CSS-Klassen zuweisen

Im Divi Builder bei jedem Modul unter **Erweitert → CSS-Klasse** setzen:

| Element | CSS-Klasse |
|---------|-----------|
| Hero-Überschrift | `hero-headline` |
| Hero-Untertitel | `hero-subline` |
| Hero-Button | `hero-cta` |
| Leistungsbereich | `leistungen-sektion` |
| Einzelne Karte | `leistung-karte` |
| Statistik-Zahl | `stat-zahl` + `data-ziel="250"` |

## 6. Kontaktformular (Divi + AJAX)

```php
// includes/ajax-kontakt.php
defined('ABSPATH') || exit;

add_action('wp_ajax_kontakt_senden',        'mgd_kontakt_handler');
add_action('wp_ajax_nopriv_kontakt_senden', 'mgd_kontakt_handler');

function mgd_kontakt_handler() {
    check_ajax_referer('kontakt_nonce');

    $name    = sanitize_text_field(wp_unslash($_POST['name'] ?? ''));
    $email   = sanitize_email($_POST['email'] ?? '');
    $nachricht = sanitize_textarea_field(wp_unslash($_POST['nachricht'] ?? ''));

    if (empty($name) || !is_email($email) || empty($nachricht)) {
        wp_send_json_error(['fehler' => 'Bitte alle Felder ausfüllen.']);
    }

    $betreff = 'Neue Kontaktanfrage von ' . $name;
    $inhalt  = "Name: {$name}\nE-Mail: {$email}\n\nNachricht:\n{$nachricht}";
    $headers = ['Content-Type: text/plain; charset=UTF-8'];

    $gesendet = wp_mail(get_option('admin_email'), $betreff, $inhalt, $headers);

    if ($gesendet) {
        wp_send_json_success(['meldung' => 'Nachricht erfolgreich gesendet!']);
    } else {
        wp_send_json_error(['fehler' => 'Senden fehlgeschlagen. Bitte versuche es erneut.']);
    }
}
```

```javascript
// Kontaktformular absenden
document.getElementById('kontakt-form').addEventListener('submit', async function (e) {
    e.preventDefault();
    const btn = this.querySelector('[type="submit"]');
    btn.disabled = true;
    btn.textContent = 'Wird gesendet…';

    try {
        const antwort = await fetch(mgdDaten.ajax_url, {
            method: 'POST',
            headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
            body: new URLSearchParams({
                action: 'kontakt_senden',
                nonce:  mgdDaten.nonce,
                name:   this.querySelector('[name="name"]').value,
                email:  this.querySelector('[name="email"]').value,
                nachricht: this.querySelector('[name="nachricht"]').value,
            }),
        });
        const json = await antwort.json();
        document.getElementById('kontakt-feedback').textContent =
            json.success ? json.data.meldung : json.data.fehler;
    } finally {
        btn.disabled = false;
        btn.textContent = 'Senden';
    }
});
```
