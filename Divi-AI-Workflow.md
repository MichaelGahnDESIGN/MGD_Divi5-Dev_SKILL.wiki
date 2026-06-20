# Divi AI Workflow

Divi AI richtig einsetzen — kombiniert mit Claude Code für maximale Qualität. DSGVO-Einschränkungen beachten.

## DSGVO — Das Wichtigste zuerst

**Divi AI sendet Daten an US-Server von Elegant Themes.**

Was das bedeutet:
- Inhalte die du in Divi AI eingibst verlassen die EU
- **Keine echten Kundendaten eingeben**: keine Namen, Adressen, Telefonnummern, E-Mails
- Im Website-Kontext nur generische Geschäftsbeschreibungen verwenden
- Wenn die Website für Kunden ist: im Impressum/Datenschutz auf Divi AI hinweisen wenn aktiv genutzt

Für sensible Projekte (Arztpraxen, Kanzleien, Finanzberatung): Divi AI **deaktivieren** oder nur für eigene Mockup-Seiten nutzen.

---

## Was Divi AI kann

### Layout-Generierung (stark)

```
Divi Visual Builder → Sektion hinzufügen → Mit KI erstellen

Beispiel-Prompts auf Deutsch:
"Hero-Bereich für eine Unternehmensberatung. Dunkler Hintergrund,
 große Headline, kurzer Untertitel, zwei Buttons, professionell."

"Preis-Tabelle mit drei Paketen: Basic, Pro, Enterprise.
 Mittleres Paket hervorgehoben. Primärfarbe Rot."

"Kundenbewertungen-Sektion mit 3 Testimonials, Sterne-Bewertung,
 Avatarbild links, modernes Grid-Layout."
```

### Text-Generierung (als Basis brauchbar)

```
Divi Text-Modul → KI-Symbol

Für: Platzhalter-Texte, erste Entwürfe, Ideen-Sammlung
Nicht für: finale Website-Texte ohne manuelle Überarbeitung
```

### Bild-Generierung (für Mockups)

```
Divi Image Modul → KI-Symbol → Bild generieren

Lizenz: ET-Nutzungsbedingungen gelten
Für Produktion: Adobe Firefly, Midjourney oder lizenzfreie Fotos bevorzugen
```

### Custom CSS (für Einfaches)

```
Divi Modul → Advanced → Custom CSS → KI-Symbol

Gut für: einfache Hover-Effekte, Farb-Anpassungen, Spacing
Besser Claude Code für: komplexe Animationen, responsive Logik, Komponenten-CSS
```

---

## Empfohlener Workflow

### Phase 1 — Schneller Entwurf mit Divi AI

Divi AI gibt das Tempo vor — schnell ausprobieren was funktioniert:

```
1. Neue Seite anlegen
2. Divi Visual Builder öffnen
3. Sektionen per KI generieren lassen
4. Varianten vergleichen und beste auswählen
5. Grobe Struktur festlegen (was wo steht)
```

### Phase 2 — Systematisieren mit Claude Code

```bash
# Claude Code übernimmt:
/divi-design-system
→ Farben, Typo, Spacing als CSS Custom Properties definieren
→ Divi Global Colors anlegen
→ Button-Presets als CSS-Klassen

/divi-childtheme
→ Child-Theme Struktur aufbauen
→ Fonts lokal hosten (kein Google Fonts CDN!)
→ CSS-Dateien organisieren
```

### Phase 3 — Qualität mit Claude Code

```bash
/divi-animations
→ GSAP, AOS oder Lenis lokal einbinden
→ Divi-spezifische Quirks beachten (window.load, et-fb Check)

/divi-optimize
→ Core Web Vitals prüfen
→ Static CSS aktivieren
→ Bilder optimieren

/divi-plugin
→ Custom Funktionalität als sicheres Plugin
→ Nie Divi AI für Plugin-Code nutzen!
```

### Phase 4 — Content überarbeiten (manuell oder Claude Code)

Divi AI-Texte sind Rohware. Finalisieren:

```
Claude Code → Prompt:
"Überarbeite diesen Websitetext für [Zielgruppe].
Tonalität: [professionell/locker/vertrauenswürdig].
Länge: max. 80 Wörter pro Absatz.
SEO-Keyword: [Keyword]."

→ Original-Text einfügen
→ Überarbeitung prüfen und freigeben
```

---

## Divi AI konfigurieren

### Website-Kontext (ohne persönliche Daten!)

```
Divi → AI → Einstellungen → Website-Kontext

Firmenname: [Generischer Name oder Platzhalter]
Branche: [z.B. "Dienstleistungsunternehmen"]
Zielgruppe: [z.B. "Unternehmen im Mittelstand"]
Tonalität: Professionell, klar, vertrauenswürdig
Sprache: Deutsch
Farben: [Primärfarbe als Hex]
```

### Spracheinstellung

Divi AI generiert standardmäßig auf Englisch. Für deutsche Inhalte:

```
Divi AI → Sprache → Deutsch
ODER im Prompt explizit: "Antworte auf Deutsch. Verwende Duzen/Siezen."
```

---

## Divi AI vs. Claude Code — Übersicht

| Aufgabe | Divi AI | Claude Code |
|---------|---------|-------------|
| Layout-Entwurf | ✅ Stark | Nicht vorgesehen |
| Seiten-Struktur | ✅ Gut | Nicht vorgesehen |
| Platzhalter-Text | ✅ Schnell | Für finale Texte besser |
| Bild-Mockup | ✅ Okay | Nicht vorgesehen |
| Einfaches CSS | ✅ Brauchbar | ✅ Für komplexes CSS |
| Plugin-Entwicklung | ❌ Nie verwenden | ✅ Immer |
| AJAX / REST API | ❌ | ✅ |
| Sicherheit (Nonces etc.) | ❌ | ✅ |
| DSGVO-konformer Code | ❌ | ✅ |
| Animationen (GSAP) | ❌ | ✅ |
| Deployment | ❌ | ✅ |
| Debugging | ❌ | ✅ |

---

## Typische Fehler mit Divi AI

**Zu viele Sektionen auf einmal generieren**
→ Besser: eine Sektion generieren, prüfen, anpassen — dann die nächste.

**KI-Text direkt veröffentlichen**
→ Immer manuell überarbeiten. Divi AI halluziniert Fakten, Preise, Firmendaten.

**KI-generierten Plugin-Code verwenden**
→ Divi AI erzeugt unsicheren PHP-Code ohne Nonces, Capability-Checks, Sanitization. Nie in Produktion.

**Kundendaten im Kontext eingeben**
→ DSGVO-Problem. Nur generische Beschreibungen.

**Freikontingent vergessen**
→ 100 freie Nutzungen pro Monat — danach kostenpflichtig. Strategisch einsetzen.

---

## Integration mit Claude Code Commands

Divi AI ist der Einstieg — Claude Code macht daraus ein echtes Produkt:

```
Divi AI → Entwurf    →  /divi-design-system  →  /divi-childtheme
                     →  /divi-animations      →  /divi-optimize
                     →  /divi-plugin          →  /divi-deploy
```

---

## Verwandte Wiki-Seiten

- [Divi Design System](Divi-Design-System) — Macht Divi AI Entwürfe konsistent
- [DSGVO und Fonts](DSGVO-und-Fonts) — DSGVO im Überblick
- [WordPress-Plugin entwickeln](WordPress-Plugin-entwickeln) — Für alles was Divi AI nicht kann
