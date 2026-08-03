# WordPress 7: Grundlagen und Betrieb

> Stand: 3. August 2026 · Für Website-Verantwortliche, Entwickler und KI-Agenten

## Für Website-Verantwortliche

WordPress verwaltet Inhalte, Medien, Benutzer und Erweiterungen. Eine gute Website bleibt nur dann
langfristig wartbar, wenn WordPress, Theme und Plugins regelmäßig geprüft werden. Aktualisiere nicht
blind: Lege vorher einen getesteten Rückfallpunkt an und prüfe danach die wichtigsten Seiten,
Formulare und den Bestellprozess.

## Für Entwickler und KI-Agenten

- Den WordPress-Kern niemals direkt ändern; Anpassungen gehören in ein Child-Theme oder ein Plugin.
- Rollen nach dem Prinzip der geringsten Rechte vergeben. Administrationsrechte sind keine Standardrolle.
- Eingaben validieren und bereinigen; Ausgaben kontextabhängig escapen.
- REST API, Cron und Caches sind Teil des Betriebs. Änderungen an ihnen brauchen eine klare
  Rückfallstrategie und eine nachvollziehbare Prüfung.
- Medien mit sinnvollen Dateinamen und Alternativtexten pflegen; keine Kundendaten in öffentlich
  erreichbaren Uploads oder Beispielen ablegen.

## Sicherer Ablauf vor Änderungen

1. Ziel, Auswirkungen und verantwortliche Person klären.
2. Backup und Wiederherstellungsmöglichkeit prüfen.
3. Staging oder einen begrenzten, reversiblen Arbeitsschritt bevorzugen.
4. Änderung ausführen, Frontend und Backend prüfen, danach dokumentieren.

## Vertiefung und Quellen

- [WordPress Documentation](https://wordpress.org/documentation/)
- [WordPress Developer Resources](https://developer.wordpress.org/)
- [Updates und Wartung](https://wordpress.org/documentation/article/updating-wordpress/)
- [Quellen und Pflege](Quellen-und-Pflege)
