# Divi 5: Module und Erweiterungen

> Stand: 3. August 2026 · Für Designer, Entwickler und KI-Agenten

## Wahl der richtigen Ebene

| Anforderung | Geeigneter Ort |
| --- | --- |
| Inhalt, Layout und einfache Gestaltung | Natives Divi-Modul und dessen Einstellungen |
| Wiederkehrende Gestaltung | Divi-Preset oder globale Variable |
| Theme-nahe, rein optische Ergänzung | Child-Theme, wenn Divi-Einstellungen nicht reichen |
| Daten, Schnittstellen, Formulare oder Geschäftslogik | Eigenes WordPress-Plugin |
| Wiederverwendbares Spezialelement | Eigenes Divi-5-Modul im Plugin |

## Barrierefreie Module

- Genau eine H1 pro Seite; Überschriften folgen einer logischen Reihenfolge.
- Buttons erhalten einen verständlichen Zweck, Bilder einen passenden Alternativtext.
- Dekorative Icons vermitteln keine notwendige Information und müssen nicht vorgelesen werden.
- Kontrast, Fokus und Berührungsflächen werden im Frontend auf allen Breakpoints geprüft.

## Erweiterungen verantwortungsvoll entwickeln

Eigene Module brauchen ein klares Einstellungsmodell, sichere Serververarbeitung und einen
Fallback für fehlendes JavaScript. Keine Bibliothek, kein Script und keine Schrift wird ungeprüft
von einem CDN eingebunden. Vor einer Veröffentlichung sind Performance, Datenschutz,
Update-Kompatibilität und Builder-Speichern zu prüfen.

## Quellen

- [Divi 5 Documentation](https://help.elegantthemes.com/en/collections/12659170-divi-5-documentation)
- [Medien, Icons und Barrierefreiheit](Medien-Icons-und-Barrierefreiheit)
- [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/)
