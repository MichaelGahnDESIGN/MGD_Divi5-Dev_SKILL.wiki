# Sicher im Divi-5-Visual-Builder arbeiten

## Warum dieser Ablauf wichtig ist

Auf echten Unternehmensseiten liegen im selben Builder oft Startseite, globale Vorlagen, Formulare, Referenzen und rechtlich relevante Inhalte. Deshalb ist „ich ändere schnell etwas“ kein geeigneter Prozess. Dieser Ablauf hält Gestaltung, Sicherheit und Nachvollziehbarkeit zusammen.

## Vor dem ersten Klick

> [!NOTE]
> **👤 FÜR ENTWICKLER** —
>
> 1. **Ziel bestätigen:** Welche Seite wird bearbeitet? Ist sie Entwurf, Staging oder veröffentlicht?
> 2. **Rückfallpunkt prüfen:** In UpdraftPlus muss ein vollständiges, erfolgreich abgeschlossenes Backup verfügbar sein. Datenbank, Plugins, Themes und Uploads gehören dazu.
> 3. **Schutzbereiche benennen:** Globaler Header, eigenes Menü, globaler Footer und fremde Theme-Builder-Vorlagen bleiben geschlossen, wenn sie nicht ausdrücklich Teil des Auftrags sind.
> 4. **Wartungsmodus beachten:** Während größerer Umbauten bleibt er aktiv, sofern der Auftrag nichts anderes sagt.

## Struktur zuerst, Gestaltung danach

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Wechsle in die Drahtgitteransicht. Dort wird die Hierarchie sichtbar:
>
> ```text
> Sektion
> └── Zeile
>     └── Spalte
>         └── Gruppe
>             └── Modul
> ```
>
> Bearbeite immer das kleinste passende Element. Soll nur eine Überschrift geändert werden, wird nicht die ganze Sektion geöffnet. Soll eine neue Karte entstehen, wird zuerst die richtige Zeile oder Gruppe gewählt.

## Elementbeschriftungen

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Neue Elemente erhalten in den Meta-Einstellungen eine eindeutige Beschriftung, etwa:
>
> ```text
> Startseite – Wissen – Dunkel
> Startseite – Referenzen – TOPSTAR Sports
> Startseite – Arbeitsweise – Richtung finden
> ```
>
> Das spart Zeit bei späteren Änderungen und verhindert Verwechslungen in langen Seiten.

## Speichern und Abnahme

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Vor dem Speichern Desktop, Tablet und Phone prüfen. Danach speichern und die angemeldete Frontend-Vorschau kontrollieren. Dokumentiere kurz: geänderte Bereiche, verwendete Medien, Tests und bewusst unberührte Schutzbereiche.
