# Medien, Icons und Barrierefreiheit

## Lokale Medien zuerst

Bilder und Icons aus der WordPress-Mediathek vermeiden unnötige Drittanbieteraufrufe. Vor der Verwendung prüfen:

- Ist das Motiv projektbezogen und rechtlich nutzbar?
- Ist es scharf genug und für den vorgesehenen Breakpoint geeignet?
- Sind Kontakt-, Bestell- oder andere personenbezogene Daten im Screenshot sichtbar?
- Passt es in Bildsprache und Seitenverhältnis zu den anderen Referenzen?

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Vor dem Einsetzen eines Bildes jede der vier Fragen
> oben beantworten. Die dritte ist eine harte Grenze: Sind personenbezogene
> Daten im Screenshot sichtbar, wird das Bild nicht verwendet.

## Alternativtexte

Ein Alternativtext beschreibt den sichtbaren Informationsgehalt. Er ist kein Dateiname und kein Keyword-Stapel.

**Gut:** `TOPSTAR Sports – JTL-Shop-5-Referenz von Michael Gahn DESIGN`

**Gut:** `Website von Energieberatung Büchi für Simon Büchi`

**Nicht gut:** `Screenshot 12 final neu.png`

Dekorative Bilder und Icons sollen vom Screenreader ignoriert werden. Inhaltliche Icons erhalten eine eindeutige Bezeichnung oder werden durch sichtbaren Text ergänzt.

## Icon-Entscheidung

Die Mediathek ist nicht automatisch die beste Quelle für Icons. Gibt es dort keine passende, lizenzrechtlich klare und einheitliche Icon-Serie, sind native Divi-Iconmodule die bessere Wahl. Sie sind konsistent, leicht skalierbar und benötigen keine zusätzlichen Dateien.

## Bildgestaltung in Divi

Bildmodule erhalten ein natürliches Seitenverhältnis, moderaten Radius und einen weichen Schatten. Harte Beschnitte, starke Schlagschatten und wechselnde Eckenradien machen Referenzstrecken schnell unruhig.

## Prüfung auf Mobilgeräten

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Diese Prüfung erfolgt am echten Gerät oder in der
> Phone-Ansicht des Builders, nicht im Kopf.

In der Phone-Ansicht müssen Bilder vollständig sichtbar bleiben, Karten einspaltig werden und Text sowie Links ausreichend Abstand erhalten. Die Mindestzielgröße für Interaktionen soll 24 × 24 CSS-Pixel nicht unterschreiten.
