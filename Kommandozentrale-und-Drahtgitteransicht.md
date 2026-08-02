# Kommandozentrale und Drahtgitteransicht

## Kommandozentrale

Die Divi-5-Kommandozentrale öffnet mit `⌘ K` auf macOS beziehungsweise `Strg K` unter Windows. Sie reduziert Mauswege und kann Module, Einstellungen, Ansichten und Builder-Aktionen finden.

### Wichtig: kontextabhängiges Einfügen

Das Einfügen eines Moduls hängt von der aktuellen Auswahl ab:

- Ein ausgewähltes Modul: neues Modul wird in dessen Kontext ergänzt.
- Eine ausgewählte Zeile: Divi kann eine neue Zeile erzeugen und dort das Modul platzieren.
- Eine ausgewählte Sektion: Divi kann eine neue Sektion mit Zeile und Modul erzeugen.

> [!WARNING]
> **⚠️ FALLSTRICK** — Dasselbe Kommando erzeugt je nach Auswahl ein Modul, eine
> Zeile oder eine ganze Sektion. Deshalb immer zuerst die gewünschte Ebene
> auswählen und danach die Kommandozentrale nutzen. Bei Unsicherheit abbrechen
> und die Drahtgitteransicht öffnen.

## Drahtgitteransicht

Die Drahtgitteransicht ist das zuverlässigste Werkzeug, um komplexe Seiten zu verstehen. Blaue Flächen stehen für Sektionen, grüne für Zeilen; Spalten und Module werden darin klar sichtbar. Plus-Symbole fügen jeweils auf der sichtbaren Ebene hinzu.

### Bewährter Ablauf

1. Zielsektion in der Drahtgitteransicht finden.
2. Elementbeschriftung prüfen.
3. Nur die benötigte Zeile, Spalte oder Gruppe auswählen.
4. Modul ergänzen oder bearbeiten.
5. In die visuelle Ansicht zurückwechseln und Wirkung prüfen.

## Native Gestaltung statt fragilem Code

Für einen hochwertigen, weichen Studio-Look reichen oft Divis eigene Einstellungen:

- Hintergrundfarbe oder zurückhaltender Verlauf
- feiner Rand
- gleichmäßiger Radius
- sehr weicher Schatten
- konsistente Innen- und Außenabstände

So bleiben spätere Änderungen im Builder nachvollziehbar und ohne eigenes CSS wartbar.
