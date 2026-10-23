# Fast-dev und Release-Abschluss für Divi

Seit [v1.6.0](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL/releases/tag/v1.6.0)
liefert das Divi-Repository den eigenständigen Begleit-Skill
[fast-dev/SKILL.md](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL/blob/main/fast-dev/SKILL.md)
mit MIT-Lizenz und Befehlsvorlagen für Claude Code und Codex mit.

## Installation

Nach dem Klonen den Ordner `fast-dev/` zusätzlich als eigenen Skill in den
Skill-Pfad kopieren, etwa `~/.codex/skills/fast-dev` beziehungsweise
`~/.claude/skills/fast-dev`. Claude-Code-Commands wie in der README verlinken;
`fast-dev.md` ist enthalten. In Codex `$fast-dev` nutzen; `.codex/commands`
ist nur eine Vorlage für Umgebungen mit entsprechender Unterstützung.
Vor Updates lokale Anpassungen sichern. Eine gleichnamige Fast-dev-Kopie aus
dem DEV-Repository nicht ein zweites Mal installieren.

[Installationsanleitung in der README](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL#schnell-umsetzen-mit-fast-dev--ab-v160)

## Beispiel und Arbeitsweise

```text
/fast-dev setze die beauftragte Divi-Seite um. Nutze native Module und für
den Footer den Theme Builder. Halte ein kurzes Playbook fest und prüfe
die betroffene Oberfläche. Wartungsmodus bleibt aktiv.
```

Der Begleiter steuert kurze lieferbare Schritte; der Divi-Skill liefert die
Fachregeln. Native Module, Presets und Theme Builder zuerst. Eigene Plugins nur
für Funktionslücken. Bestehende globale Vorlagen nur verändern, wenn beauftragt.
Backup, Shield/PIN, Wartungsmodus und Datenschutz bleiben verbindlich.

## `/divi-release` und `/dev`

Ein beauftragter Release umfasst die richtige Versionsquelle (Theme, Plugin oder
Skill), Changelog, freigegebenen Commit, geprüftes Paket, neuen Tag und einen
wirklich veröffentlichten GitHub-Release. Pakete enthalten nur ausgewählte
Produktdateien samt Lizenzen und benötigten Begleit-Skills. Secrets, Sicherungen
und Testdaten sind ausgeschlossen. Nach dem Upload Tag/Commit und Paket-Hash
prüfen; bei unklarem API-Ergebnis erst nach dem bestehenden Release sehen.

Der ergänzte [DEV-Skill](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL)
beschreibt den [vollständigen Release-Abschluss](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/wiki/Workflow-Release-Erstellen).
Er ist ein optionaler Begleiter; die Divi-Release-Anleitung funktioniert auch allein.
Der alte Verweis `skill/DIVI5-SKILL.md` in den Release-Befehlsvorlagen wurde auf
den tatsächlichen Einstieg `SKILL.md` korrigiert.

Ein Release veröffentlicht kein WordPress-Deployment. Nur bei zusätzlichem
Deploy-Auftrag die Live-Sicherung prüfen, kontrolliert ausrollen und die
betroffenen Seiten sichtbar prüfen. Bei reinem Skill-Release ist der vorherige
Git-/Release-Stand der Rückweg. Ohne Veröffentlichungsauftrag einen fertigen
Entwurf vorbereiten. Vorhandene Freigaben nicht erneut abfragen.
