# Divi 5: Presets und Designvarianten

Presets machen wiederkehrende Gestaltungsentscheidungen in Divi nachvollziehbar und wiederverwendbar. Statt Farben, Abstände, Schatten und Typografie an jeder Stelle neu einzustellen, wird eine verlässliche Basis aufgebaut. So bleibt die Website konsistent, auch wenn sie wächst.

> **Merksatz:** Variablen liefern die Werte. Presets bestimmen, wie diese Werte an einem Element eingesetzt werden. Varianten verändern nur den Kontext, nicht das Grundsystem.

## Für Nutzer: Wofür Presets gut sind

Ein Preset ist eine gespeicherte Kombination von Divi-Einstellungen. Es wird über die normalen Einstellungen des jeweiligen Elements verwaltet und ist kein Ersatz für ein individuelles Design. Sein Zweck ist, bewusste Entscheidungen wiederzuverwenden.

Sinnvolle Beispiele:

- ein ruhiger Standard-Button mit Markenfarbe, Fokuszustand und angemessenem Abstand,
- eine Kartenfläche mit abgerundeten Ecken und einem dezenten Schatten,
- eine wiederkehrende Überschriften-Hierarchie,
- eine dunkle Variante derselben Karte für einen kontrastreichen Abschnitt.

Dadurch wird eine Änderung nicht unbemerkt zu einer Vielzahl einzelner Korrekturen: Ein sauber gepflegtes Preset aktualisiert die Elemente, die es verwenden, zentral.

## Die fünf Preset-Bausteine

### Default Presets: die Ausgangsbasis

Jeder Elementtyp kann ein **Default Preset** haben. Es bestimmt, wie ein neu eingefügtes Element dieses Typs von Beginn an aussieht. Ein Standard für Buttons wirkt also auf künftig angelegte Buttons, nicht als pauschale Umgestaltung jedes vorhandenen Elements.

Default Presets sollten zurückhaltend sein: Sie bilden die häufigste, sichere Gestaltung ab. Vor dem Festlegen wird mit einem frisch eingefügten Element geprüft, ob Abstände, Lesbarkeit und mobile Darstellung stimmen.

### Element Presets: vollständige Gestaltung je Elementtyp

Ein **Element Preset** speichert die veränderten Einstellungen eines bestimmten Elementtyps, etwa eines Button-, Bild- oder Blurb-Moduls. Es lässt sich nur auf denselben Elementtyp anwenden.

Das eignet sich für klar benannte Bausteine wie `Button – Standard`, `Bild – Portfolio` oder `Blurb – Leistung`. Keine kryptischen Namen und keine Sammel-Presets für mehrere unzusammenhängende Zwecke verwenden.

### Option Group Presets: eine Regel, viele Elemente

**Option Group Presets (OGP)** speichern nur eine Designgruppe, etwa Typografie, Abstand, Hintergrund, Rahmen oder Schatten. Sie können über verschiedene Elementtypen hinweg genutzt werden.

Ein Schatten-OGP kann zum Beispiel für Karten, Bilder und Spalten verwendet werden. Ein Abstand-OGP schafft einen gemeinsamen vertikalen Rhythmus. Dadurch wird nicht das ganze Modul kopiert, sondern genau die wiederkehrende Regel.

### Stacked Presets: gezielte Varianten übereinanderlegen

Mit **Stacked Presets** können mehrere Presets auf einem Element kombiniert werden. Ein Basis-Button bleibt dadurch erhalten, während etwa eine Variante `groß für Hero` oder `helle Schrift auf dunkel` ergänzend darübergelegt wird.

**Reihenfolge ist entscheidend:** Definieren zwei gestapelte Presets dieselbe Eigenschaft, gewinnt das zuletzt angewendete Preset. Das ist gewollt, muss aber klar dokumentiert sein. Varianten sollten daher nur die Eigenschaften überschreiben, die sie wirklich ändern müssen.

### Nested Presets: Regeln in Komponenten einbetten

**Nested Presets** erlauben, Option Group Presets in Element Presets einzubetten. Eine Karten-Komponente kann so zum Beispiel ihre Standardabstände, Ecken und Schatten als verknüpfte Teilregeln enthalten.

Das ist besonders hilfreich, wenn helle und dunkle Varianten dieselbe Grundform teilen: Strukturregeln bleiben identisch, während sich nur Hintergrund oder Textfarbe unterscheiden. Änderungen an einem eingebetteten OGP bleiben dabei zentral steuerbar.

## Schlanker Startbaukasten

Nicht mit einer großen Bibliothek anfangen. Ein brauchbares Designsystem entsteht in dieser Reihenfolge:

1. **Variablen:** Markenfarben, Schriftfamilien, Größen, Abstände und Radien im Variablen-Manager festlegen.
2. **Defaults:** Für die am häufigsten verwendeten Elemente eine neutrale, erprobte Ausgangsbasis festlegen.
3. **OGPs:** Wiederkehrende Einzelregeln für Typografie, Abstand, Rahmen, Hintergrund und Schatten anlegen.
4. **Element Presets:** Aus den OGPs verständliche Komponenten zusammensetzen, beispielsweise Karte, Button oder Bilddarstellung.
5. **Varianten:** Kontextspezifische Anpassungen klein halten und als Stacked Presets ergänzen, statt komplette Komponenten zu duplizieren.

Diese Reihenfolge verhindert, dass ein Designsystem aus ähnlich klingenden Einzellösungen besteht. Sie macht spätere Anpassungen sicherer und nachvollziehbarer.

## Sichere Änderungsregeln

Ein Preset kann globale Auswirkungen haben. Daher gilt vor jeder Änderung:

- **Wirkung prüfen:** Welche Seiten und Elemente verwenden das Preset? Bei Unsicherheit zuerst an einer Staging- oder Testseite arbeiten.
- **Backup bereithalten:** Vor strukturellen Änderungen ein aktuelles UpdraftPlus-Backup kontrollieren; keine funktionierende Sicherung entfernen.
- **Klein ändern:** Eine Designentscheidung pro Änderung. Anschließend Frontend, Desktop und die Divi-Breakpoints kontrollieren.
- **Zugänglichkeit prüfen:** Textkontrast, sichtbarer Fokus, verständliche Beschriftungen, sinnvolle Lesereihenfolge und Touch-Ziele dürfen durch eine Variante nicht schlechter werden.
- **Benennen und dokumentieren:** Name, Zweck, betroffene Eigenschaften und zulässige Verwendung festhalten. Veraltete Presets erst entfernen, wenn keine Abhängigkeit mehr besteht.

Für die Seiten dieses Projekts wird die Gestaltung in den nativen Divi-5-Einstellungen umgesetzt. Custom CSS oder JavaScript sind kein Ausweichweg für eine unklare Preset-Struktur.

## Für Entwickler und KI-Agenten

### Entscheidungslogik

| Anforderung | Passendes Mittel |
| --- | --- |
| Ein Markenwert soll überall gleich bleiben | Variable |
| Neue Elemente eines Typs sollen gut starten | Default Preset |
| Eine einzelne Regel wird elementübergreifend wiederholt | Option Group Preset |
| Ein vollständiger, wiederkehrender Baustein wird benötigt | Element Preset |
| Ein Baustein braucht in einem Kontext eine kleine Abweichung | Stacked Preset |
| Ein Baustein besteht aus zentral gepflegten Teilregeln | Nested Preset |

### Arbeitsauftrag für Agenten

1. Vorhandene Variablen, Defaults und Presets im Visual Builder erfassen; keine Namen oder Zuordnungen raten.
2. Vor einer globalen Änderung Wirkung, verwendete Seiten und Backup-Status transparent machen.
3. Nur native Divi-5-Optionen verwenden und vorhandene Presets bevorzugen.
4. Neue Presets nur dann anlegen, wenn sich eine Regel mindestens sinnvoll wiederholt; immer einen deutschen, eindeutigen Namen und Zweck vergeben.
5. Bei Stacks die Überschreibungsreihenfolge dokumentieren und nur absichtlich konfliktierende Eigenschaften setzen.
6. Nach der Änderung responsive Darstellung, Kontrast, Fokus und Inhalt im Frontend prüfen; erst dann speichern oder veröffentlichen.

### Beispiel: Kartenfamilie ohne Duplikate

Eine Kartenfamilie kann mit drei OGPs beginnen: `Abstand – Karte`, `Radius – weich` und `Schatten – dezent`. Diese werden im Element Preset `Karte – Standard` verschachtelt. Für eine dunkle Sektion wird nicht eine zweite, kopierte Karte gebaut. Stattdessen wird eine kleine Variante mit passendem Hintergrund und geprüfter heller Textfarbe gestapelt. Damit bleibt die gemeinsame Struktur erhalten und eine spätere Änderung am Schatten oder Abstand wirkt konsistent.

## Quelle und Pflege

Die Begriffe und das Zusammenspiel der Preset-Typen folgen der offiziellen Anleitung von Elegant Themes: [The Ultimate Guide To Presets In Divi 5](https://www.elegantthemes.com/blog/divi-resources/the-ultimate-guide-to-presets-in-divi-5-including-new-features).

Bei Änderungen an Divi wird diese Seite gegen die aktuelle offizielle Dokumentation geprüft. Versions-, Leistungs- oder Preisangaben gehören nicht in dieses Kapitel, solange sie nicht für eine konkrete Entscheidung geprüft und datiert wurden.
