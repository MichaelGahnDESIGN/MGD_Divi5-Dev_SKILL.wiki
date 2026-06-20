# Divi Theme Builder

Vollständige Anleitung zum Divi 5 Theme Builder — Header, Footer, Single Post Templates, Archive Pages, Custom Post Types und WooCommerce-Templates.

## Was ist der Theme Builder?

Der Divi Theme Builder ersetzt die Standard-WordPress-Templates (header.php, footer.php, single.php etc.) durch visuell gestaltete Divi-Layouts. Du kannst für jeden Seitentyp ein eigenes Template definieren — mit Conditions die bestimmen wo es gilt.

## Template-Typen

| Template | Wofür | Condition |
|----------|-------|-----------|
| Global Header | Alle Seiten | All Pages |
| Global Footer | Alle Seiten | All Pages |
| Single Post | Blog-Beiträge | Singular → Post |
| Page Template | Statische Seiten | Singular → Page |
| Archive | Kategorie/Tag/Autor | Archive → Post Archive |
| 404 | Fehlerseite | 404 Page |
| CPT Single | Custom Post Type | Singular → [CPT] |
| WooCommerce | Shop, Produkt | WC-spezifische Conditions |

## Globaler Header einrichten

```
Divi → Theme Builder → Add Global Header
```

Typischer Aufbau:
1. **Logo** links (Divi Image Modul oder Header Logo)
2. **Navigation** mitte/rechts (Divi Menu Modul)
3. **CTA-Button** rechts (z.B. „Kontakt" oder Telefonnummer)
4. **Hamburger** für Mobil (automatisch via Divi Responsive Settings)

### Sticky Header (JavaScript)

```javascript
// js/sticky-header.js
(function () {
    if (document.body.classList.contains('et-fb')) return;

    const header = document.querySelector('#main-header, .et-l--header');
    if (!header) return;

    let letztePos = 0;

    window.addEventListener('scroll', function () {
        const pos = window.scrollY;
        header.classList.toggle('mgd-sticky', pos > 80);
        header.classList.toggle('mgd-versteckt', pos > letztePos && pos > 80);
        letztePos = pos;
    }, { passive: true });
}());
```

```css
.mgd-sticky {
    position: fixed !important;
    top: 0; left: 0; right: 0;
    z-index: 9999;
    background: rgba(255,255,255,0.97) !important;
    backdrop-filter: blur(8px);
    box-shadow: 0 2px 20px rgba(0,0,0,0.1);
    transition: transform 0.3s ease;
}
.mgd-versteckt { transform: translateY(-100%) !important; }
```

## Single Post Template

```
Divi → Theme Builder → Add New Template
Conditions: Singular → Post
```

### Empfohlener Aufbau

```
Sektion 1 — Hero
  ├── Divi Post Title (Dynamic Content)
  ├── Divi Post Author + Divi Post Date
  └── Divi Post Featured Image

Sektion 2 — Inhalt
  ├── Divi Post Content (Dynamic Content)
  └── Divi Post Tags

Sektion 3 — Ähnliche Beiträge
  └── Divi Blog Modul (Related Posts)
```

### Dynamic Content Module

| Modul | Dynamic Field |
|-------|--------------|
| Divi Post Title | `{{Beitragsname}}` |
| Divi Post Content | `{{Beitragsinhalt}}` |
| Divi Post Featured Image | `{{Beitragsbild}}` |
| Divi Post Author | `{{Autor}}` |
| Divi Post Date | `{{Datum}}` → Format: `j. F Y` |
| Divi Post Categories | `{{Kategorien}}` |
| Divi Post Tags | `{{Schlagwörter}}` |

## Archive Template

```
Conditions: Archive → Post Archive
```

```
Sektion 1 — Archiv-Header
  └── Divi Post Title (zeigt Kategorie/Tag-Name)

Sektion 2 — Beitrags-Grid
  └── Divi Blog Modul
        → Layout: Grid oder Masonry
        → Pro Zeile: 3 (Desktop), 2 (Tablet), 1 (Mobil)
        → Featured Image: aktiviert
        → Excerpt: 25 Wörter
        → Paginierung: aktiviert
```

## Custom Post Types

```php
// Plugin oder functions.php
register_post_type('projekte', [
    'labels'      => ['name' => 'Projekte', 'singular_name' => 'Projekt'],
    'public'      => true,
    'has_archive' => true,
    'show_in_rest' => true,
    'supports'    => ['title', 'editor', 'thumbnail', 'custom-fields'],
    'rewrite'     => ['slug' => 'projekte'],
    'menu_icon'   => 'dashicons-portfolio',
]);
```

```
Theme Builder → Add New Template
Conditions: Singular → Projekte

Theme Builder → Add New Template
Conditions: Archive → Projekte Archive
```

> Nach dem Registrieren eines CPT: **Einstellungen → Permalinks → Speichern** — sonst gibt es 404-Fehler.

## WooCommerce Templates

Divi hat spezifische WooCommerce-Conditions:

```
Singular → Product (Einzelprodukt)
Archive → Product Archive (Shop-Übersicht)
Taxonomy → Product Category
Taxonomy → Product Tag
```

### Empfohlene WooCommerce-Module im Template

```
Produkt-Template:
  ├── Divi Woo Product Image
  ├── Divi Woo Product Title
  ├── Divi Woo Product Price
  ├── Divi Woo Product Description
  ├── Divi Woo Product Meta
  └── Divi Woo Add To Cart Button

Shop-Übersicht:
  └── Divi Woo Product Grid
        → Spalten: 3 (Desktop), 2 (Tablet), 1 (Mobil)
        → Paginierung: aktiviert
        → Sortierung: aktiviert
```

## Conditions — Ausschlüsse

Du kannst Templates auf bestimmten Seiten ausschließen:

```
Template → Conditions → Exclude:
  → Singular → Page → [Startseite auswählen]
```

Nützlich wenn die Startseite ein eigenes Layout ohne Standard-Footer hat.

## 404-Seite

```
Conditions: 404 Page
```

Inhalt:
- Klare Fehlermeldung (z.B. „Diese Seite existiert nicht mehr")
- Suchfeld (Divi Search Modul)
- Link zur Startseite
- Eventuell: Top 5 Seiten als schnelle Navigation

## Häufige Fehler

| Problem | Ursache | Fix |
|---------|---------|-----|
| Header/Footer fehlt | Template hat falsche Conditions | Conditions prüfen: „All Pages" gesetzt? |
| CPT zeigt 404 | Permalinks nicht aktualisiert | Einstellungen → Permalinks → Speichern |
| Dynamic Content leer | Falsches Post-Format | Post-Format auf „Standard" prüfen |
| WC-Conditions fehlen | WooCommerce nicht aktiv | WooCommerce Plugin installieren |
| Header überlappt Inhalt | Sticky Header kein Offset | Padding-Top auf body oder ersten Sektion |

## Performance-Tipp

Theme Builder kann viel CSS generieren. Nach dem Aufbau:

```
/divi-optimize
→ Static CSS aktivieren
→ Critical CSS für Template-CSS
→ Divi Performance → CSS Output prüfen
```

## Verwandte Wiki-Seiten

- [Divi Design System](Divi-Design-System) — Globale Stile für alle Templates
- [Divi Canvas](Divi-Canvas) — Popups und Off-Canvas Menüs
- [Docker-Entwicklungsumgebung](Docker-Entwicklungsumgebung) — Lokal testen vor Live-Deploy
