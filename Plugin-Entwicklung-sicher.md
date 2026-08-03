# WordPress: Plugin-Entwicklung sicher

> Stand: 3. August 2026 · Für Entwickler und KI-Agenten

## Für Website-Verantwortliche

Ein Plugin ist die richtige Heimat für Funktionen, die unabhängig vom Design bestehen sollen:
Schnittstellen, eigene Daten, Formulare, Automatisierungen oder Geschäftslogik. Ein Wechsel des
Themes darf diese Funktion nicht zerstören.

## Architektur

- Eine klar benannte Hauptdatei registriert das Plugin; Funktionen, Einstellungen, REST-Endpunkte,
  Datenzugriffe und Admin-Oberflächen liegen in getrennten, verständlichen Dateien.
- Datenbanktabellen nur bei echtem Bedarf anlegen. Sie brauchen eine Version, Migrationen und eine
  dokumentierte Lösch- beziehungsweise Aufbewahrungsentscheidung.
- Hooks, Cron-Aufgaben und E-Mails müssen bei Deaktivierung sauber behandelt werden.

## Sicherheitsminimum

1. Für schreibende Aktionen Nonce und Berechtigung prüfen.
2. Eingaben früh validieren und mit WordPress-Funktionen bereinigen.
3. Alle Ausgaben im passenden Kontext escapen.
4. REST- und AJAX-Endpunkte erhalten eine eindeutige Berechtigungsprüfung.
5. Keine Geheimnisse im Quellcode, in JavaScript, Logs oder Git. Konfigurationen werden außerhalb
   der Versionsverwaltung sicher hinterlegt.

## Divi-Bezug

Ein eigenes Divi-Modul ist nur sinnvoll, wenn ein natives Divi-Modul die Anforderung nicht erfüllt.
Gestaltung bleibt im Builder; Datenverarbeitung und Geschäftslogik bleiben im Plugin.

## Quellen

- [Plugin Developer Handbook](https://developer.wordpress.org/plugins/)
- [Security](https://developer.wordpress.org/advanced-administration/security/)
- [REST API Handbook](https://developer.wordpress.org/rest-api/)
