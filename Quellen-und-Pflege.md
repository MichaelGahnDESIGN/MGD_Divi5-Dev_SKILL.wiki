# Quellen und Pflege

Diese Wiki ist eine praktische Arbeitsgrundlage für Website-Verantwortliche, Entwickler und KI-Agenten. Sie ergänzt die offizielle Dokumentation, ersetzt sie aber nicht. Gerade bei Sicherheits-, Datenschutz- und Versionsfragen hat die jeweils aktuelle Primärquelle Vorrang.

> **Stand dieser Seite:** 2. August 2026

## Für Nutzer: So bleiben Inhalte verlässlich

> [!NOTE]
> **👤 FÜR ENTWICKLER** — WordPress, Plugins und Divi werden weiterentwickelt. Prüfe deshalb vor einem Update oder einer größeren Änderung immer, ob es aktuelle Hinweise der Hersteller gibt. Bei einer Website mit Shop, Formularen oder anderen personenbezogenen Daten gehören außerdem ein getestetes Backup und eine kurze Funktionsprüfung zum Standard.
>
> Wenn diese Wiki eine Aussage als **Annahme** markiert, ist sie noch nicht anhand einer offiziellen Quelle oder in der konkreten Installation bestätigt. Sie darf dann nicht als feste technische oder rechtliche Grundlage verwendet werden.

## Für Entwickler und KI-Agenten: Quellenhierarchie

> [!TIP]
> **🤖 FÜR KI-AGENTEN** —
>
> 1. **WordPress-Kern und öffentliche APIs:** offizielle WordPress-Developer-Dokumentation.
> 2. **WordPress-Betrieb und Anwenderfragen:** offizielle WordPress.org-Dokumentation.
> 3. **Divi 5 und Visual Builder:** offizielle Elegant-Themes-Hilfe und Dokumentation.
> 4. **Projektbezogene Realität:** nur nach Prüfung in der konkreten, freigegebenen Staging- oder Produktionsumgebung.
>
> Blogbeiträge, Videos, Forenbeiträge und Suchergebnisse können beim Einstieg helfen, sind aber keine Grundlage für sicherheitskritische Implementierungen oder Aussagen über aktuelle Produktfunktionen.

## Offizielle Referenzen

### WordPress

- [WordPress.org – Dokumentation und Support](https://wordpress.org/documentation/)
- [WordPress Developer Resources](https://developer.wordpress.org/)
- [Plugin Developer Handbook](https://developer.wordpress.org/plugins/)
- [Theme Developer Handbook](https://developer.wordpress.org/themes/)
- [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/)
- [REST API Handbook](https://developer.wordpress.org/rest-api/)
- [Security](https://developer.wordpress.org/advanced-administration/security/)
- [Updates und Wartung](https://wordpress.org/documentation/article/updating-wordpress/)

### Divi und Elegant Themes

- [Elegant Themes Help Center](https://help.elegantthemes.com/)
- [Divi 5 Documentation](https://help.elegantthemes.com/en/collections/12659170-divi-5-documentation)
- [Divi 5 Visual Builder](https://help.elegantthemes.com/en/articles/13741079-the-divi-5-command-center)
- [Elegant Themes Documentation](https://www.elegantthemes.com/documentation/)

## Pflegeprozess

### Vor einer Ergänzung

1. Frage klären: Für wen ist die Information wichtig – Nutzer, Entwickler oder KI-Agenten?
2. Aktuelle offizielle Quelle öffnen und Versionsstand oder Veröffentlichungsdatum prüfen.
3. Prüfen, ob sich die Aussage auf WordPress-Kern, ein Plugin, Divi oder eine projektspezifische Konfiguration bezieht.
4. Nur die notwendige Information dokumentieren. Zugangsdaten, Tokens, personenbezogene Daten und interne URLs gehören nicht in die Wiki.

### Beim Schreiben

- Zuerst eine verständliche Erklärung schreiben.
- Technische Details, Beispiele und Prüfschritte klar abtrennen.
- Aussagen zu Sicherheit, Datenschutz oder Recht mit einer offiziellen Quelle verknüpfen oder ausdrücklich als Annahme markieren.
- Versionsabhängige Aussagen mit Datum und betroffenem Produkt kennzeichnen.
- Keine Versionsnummer behaupten, wenn sie nicht aus einer offiziellen Quelle oder der geprüften Installation stammt.

### Nach einer Änderung

1. Alle Links auf korrekte Zielseite und offiziellen Absender prüfen.
2. Markdown und Codebeispiele auf Lesbarkeit prüfen.
3. Sicherstellen, dass keine Zugangsdaten, API-Schlüssel, E-Mail-Adressen oder Kundendaten enthalten sind.
4. Das Datum dieser Seite aktualisieren, wenn sich Quellen, Arbeitsregeln oder der Prüfprozess verändert haben.
5. Die Änderung mit einer verständlichen Commit-Nachricht dokumentieren.

## Regeln für KI-Agenten

> [!TIP]
> **🤖 FÜR KI-AGENTEN** —
>
> - Unbestätigte Aussagen immer sichtbar als **Annahme** kennzeichnen.
> - Bei unklaren oder sicherheitsrelevanten Punkten zuerst die Primärquelle prüfen; ohne bestätigte Grundlage nicht spekulieren.
> - Änderungen am produktiven System nur mit freigegebenem Rückfallweg vornehmen, etwa einem geprüften Backup.
> - Globale Layouts, Menüs, Header, Footer und Datenschutzfunktionen nicht ohne ausdrücklichen Auftrag verändern.
> - Externe Schriftarten, Skripte oder Medien nicht ohne Freigabe einbinden.

## Kurzcheck

- [ ] Die Aussage ist anhand einer offiziellen Quelle oder der freigegebenen Installation geprüft.
- [ ] Versionsabhängige Details haben Produkt und Datum.
- [ ] Annahmen sind klar als Annahmen markiert.
- [ ] Die Seite enthält keine sensiblen Daten.
- [ ] Nutzer können die Kernaussage verstehen; Entwickler und KI-Agenten finden die nötigen Prüfschritte.
