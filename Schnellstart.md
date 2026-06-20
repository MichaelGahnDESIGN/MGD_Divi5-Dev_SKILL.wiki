# Schnellstart

## Installation (Claude Code)

```bash
git clone https://github.com/MichaelGahnDESIGN/MGD-Divi5-Dev ~/.claude/skills/MGD-Divi5-Dev
```

## Installation (ChatGPT Codex)

```bash
git clone https://github.com/MichaelGahnDESIGN/MGD-Divi5-Dev ~/.codex/skills/MGD-Divi5-Dev
```

## Erste Schritte

### Neues WordPress/Divi-Projekt starten

```text
/divi-project-filesystem
Lege einen neuen Projektordner für ein Divi-Kundenprojekt an.
Projektname: "MeinKunde Shop"
```

### WordPress lokal installieren

```text
/divi-install
Installiere WordPress 7 + Divi 5 lokal.
PHP 8.3, MariaDB, WP-CLI verfügbar.
```

### Docker-Umgebung aufsetzen

```text
/divi-install-docker
Erstelle eine Docker-Entwicklungsumgebung für WordPress + Divi.
Projektpfad: /Users/ich/Projekte/meinprojekt
```

### Child-Theme erstellen

```text
/divi-childtheme
Erstelle ein Divi Child-Theme.
Theme-Name: "MeinKunde Child"
Primärfarbe: #ce1517
Schrift: Inter (lokal)
```

### Plugin entwickeln

```text
/divi-plugin
Erstelle ein WordPress-Plugin das Kontaktformular-Eingaben in
einer Custom-Tabelle speichert und per E-Mail sendet.
```

### Animationen einbinden

```text
/divi-animations
Binde GSAP + ScrollTrigger und AOS lokal ein.
Ich möchte Divi-Sektionen beim Scrollen einblenden.
```

## Wichtige Hinweise

Nach jedem Child-Theme-Setup:
- In **Divi → Theme Options → General → Google Fonts** deaktivieren
- Fonts sind lokal in `themes/mein-child/fonts/` abgelegt

Nach jeder Animation-Integration:
- Libraries müssen manuell heruntergeladen und in `js/libs/` abgelegt werden
- Der Skill gibt genaue Download-URLs und Dateinamen an
