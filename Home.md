# MGD Divi 5 Dev — Wiki

Willkommen im Wiki des **MGD Divi 5 Dev** Skills. Ausführliche Anleitungen, Code-Beispiele und Referenzen für professionelle Arbeit mit WordPress, Divi 5 und dem kompletten Animations-Stack.

## Einstieg

| Seite | Beschreibung |
|-------|-------------|
| [Schnellstart](Schnellstart) | Installation und erste Schritte mit allen Slash-Commands |
| [DSGVO und Fonts](DSGVO-und-Fonts) | Google Fonts ersetzen, lokale Fonts, DSGVO-Checkliste |
| [Divi-Quirks und Fixes](Divi-Quirks-und-Fixes) | Bekannte Probleme und bewährte Lösungen |

## Technische Anleitungen

| Seite | Beschreibung |
|-------|-------------|
| [Divi Child-Theme erstellen](Divi-Child-Theme-erstellen) | Vollständige Ordnerstruktur, functions.php, lokale Fonts |
| [WordPress-Plugin entwickeln](WordPress-Plugin-entwickeln) | Sicheres Plugin mit Nonces, AJAX, REST API |
| [Divi Theme Builder](Divi-Theme-Builder) | Header, Footer, Single Post, Archive, CPT-Templates mit Conditions |
| [Divi Design System](Divi-Design-System) | Global Colors, CSS Variables, Fluid Typography mit clamp(), Presets |
| [Divi Canvas](Divi-Canvas) | Popups, Off-Canvas Menüs, Scroll-Trigger, Exit-Intent |
| [Divi AI Workflow](Divi-AI-Workflow) | Divi AI sinnvoll einsetzen — kombiniert mit Claude Code, DSGVO |
| [Animations-Stack](Animations-Stack) | GSAP, Three.js, AOS, Lenis, Alpine.js, Swiper — alle mit Divi-Fixes |
| [GSAP SplitText](GSAP-SplitText) | Textanimationen: Zeichen, Wörter, Zeilen — mit Divi-Kompatibilität |
| [Docker-Entwicklungsumgebung](Docker-Entwicklungsumgebung) | docker-compose.yml, WP-CLI, lokale WordPress-Entwicklung |
| [Library-Referenz](Library-Referenz) | Alle Libraries: Lizenzen, Versionen, Download-Quellen |

## Praxisbeispiele

| Seite | Beschreibung |
|-------|-------------|
| [Unternehmenswebsite](Praxisbeispiel-Website) | Hero mit GSAP, Karten-Hover, Zähler-Animation, AJAX-Kontaktformular |
| [App-Landingpage](Praxisbeispiel-App-Landingpage) | Three.js Partikel, horizontaler Feature-Scroll, Screenshot-Slider |
| [WooCommerce Shop](Praxisbeispiel-WooCommerce) | Produkt-Animationen, Template-Overrides, DSGVO-Payments |

---

## Grundregeln (immer gültig)

- **Umlaute korrekt** — ä, ö, ü, ß
- **Deutsch** — Kommentare und Erklärungen auf Deutsch
- **Lokal** — Fonts, Libraries, Icons immer lokal einbinden (kein CDN ohne explizite Freigabe)
- **DSGVO-konform** — kein Google Fonts CDN, kein externes Tracking ohne Consent
- **Kommerziell nutzbar** — nur MIT / No-Charge / Apache 2.0 Libraries
- **Sicherheit** — Nonces, Capability-Checks, Sanitization, Escaping bei jedem Plugin
- **`window.load`** statt `DOMContentLoaded` für Divi-Animationen (wegen Lazy-Loading)
- **Builder ausschließen** — `et-fb` Klasse + `?et_fb=1` URL-Parameter prüfen

---

## Verwandte Projekte

- [MGD-AI-Basic-Projektordner](https://github.com/MichaelGahnDESIGN/MGD-AI-Basic-Projektordner)
- [MGD-DEV-Skill](https://github.com/MichaelGahnDESIGN/MGD-DEV-Skill)
- [MGD-AI-PlayTest-Skill](https://github.com/MichaelGahnDESIGN/MGD-AI-PlayTest-Skill)

---

Repository: [github.com/MichaelGahnDESIGN/MGD-Divi5-Dev](https://github.com/MichaelGahnDESIGN/MGD-Divi5-Dev) — MIT Lizenz
