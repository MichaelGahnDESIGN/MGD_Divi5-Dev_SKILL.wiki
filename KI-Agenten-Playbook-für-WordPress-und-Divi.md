# KI-Agenten-Playbook für WordPress und Divi

> Stand: 3. August 2026 · Verbindliche Arbeitsgrundlage für KI-gestützte Änderungen

## Vor jedem Eingriff

1. Auftrag, Zielseite und Änderungsgrenze verstehen.
2. Projektregeln, Dokumentation und aktuelle Primärquellen lesen.
3. Backup, Wartungsmodus und Rückfallweg prüfen.
4. Globale Vorlagen, Menüs, Header, Footer und Datenschutzfunktionen als geschützt behandeln,
   sofern sie nicht ausdrücklich Teil des Auftrags sind.

## Beim Umsetzen

- Kleine, überprüfbare Schritte bevorzugen und nach jeder sichtbaren Änderung kontrollieren.
- Für reine Divi-Seiten native Divi-Module und deren Einstellungen bevorzugen.
- Medien nur aus freigegebenen Quellen verwenden; Alternativtext und Nutzungsrechte prüfen.
- Keine Zugangsdaten, Tokens, Kundendaten oder produktiven Logs lesen, ausgeben oder speichern,
  wenn sie für den Auftrag nicht zwingend erforderlich sind.
- Bei Rechts-, Sicherheits- oder Versionsunsicherheit die Aussage als offen markieren und die
  Primärquelle prüfen, statt zu raten.

## Vor dem Speichern und Veröffentlichen

- Responsive Darstellung, Semantik, Kontrast und Formulare prüfen.
- Rank Math auf SEO-Titel, Beschreibung, interne Links und Bilder prüfen.
- Frontend nach dem Speichern erneut öffnen; nur dann dokumentieren und veröffentlichen.
- Committe nur die zum Auftrag gehörenden Dateien. Backups, `.env`, Konfigurationen und private
  Schlüssel bleiben lokal und außerhalb von Git.

## Weiterführend

- [Sicher im Divi 5 Visual Builder arbeiten](Sicher-im-Divi-5-Visual-Builder-arbeiten)
- [SEO mit Rank Math für Divi Seiten](SEO-mit-Rank-Math-für-Divi-Seiten)
- [Quellen und Pflege](Quellen-und-Pflege)


## Schnell umsetzen und abschließen

Für freigegebene kurze Schritte gibt es seit v1.6.0 den mitgelieferten
[Fast-dev-Begleiter](Fast-Dev-und-Releases). Er ersetzt keine Divi-Schutzgrenze.
Ein Release-Auftrag schließt Version, geprüftes Paket, Tag und GitHub-Release ein;
Website-Deployment und Wartungsmodus bleiben getrennt zu behandeln.
