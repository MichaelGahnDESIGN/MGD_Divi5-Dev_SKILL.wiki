# Divi AI sicher einsetzen

Divi AI ist ein Werkzeug innerhalb des Divi-Ökosystems, das Entwürfe beschleunigen kann. Es unterstützt laut Elegant Themes beim Erzeugen von Seiten und Layouts, Texten, Bildern und Code. Die erzeugten Layouts bleiben anschließend im Divi Visual Builder bearbeitbar. [Offizielle Produktseite von Divi AI](https://www.elegantthemes.com/ai/)

> **Grundregel:** Divi AI liefert einen Entwurf, keine veröffentlichungsfertige Wahrheit. Menschliche Prüfung, Gestaltung und Verantwortung bleiben unverzichtbar.

## Für Nutzer: Wofür Divi AI sinnvoll ist

### Gute Einsatzfelder

- einen ersten Seitenaufbau oder eine Layout-Idee entwickeln,
- Textentwürfe strukturieren oder sprachlich verbessern,
- Bildideen als Platzhalter und visuelle Richtung erstellen,
- Varianten für Überschriften, Einleitungen oder Handlungsaufforderungen vergleichen,
- kleine Code-Ansätze vorbereiten, wenn ein nativer Divi-Weg nicht ausreicht.

Der Vorteil: Layout, Text und Bilder lassen sich nach der Erstellung direkt im gewohnten Builder weiterentwickeln. Damit bleibt das Ergebnis kein starrer KI-Entwurf, sondern Teil des normalen Divi-Workflows.

### Was bewusst nicht automatisiert werden sollte

Lass keine Markenpositionierung, rechtliche Aussagen, Preise, Produktversprechen, Referenzen oder Fachinhalte ungeprüft veröffentlichen. Diese Inhalte brauchen eine verantwortliche Person, die Fakten, Tonalität, Rechte und Aktualität prüft.

## Sicherer Ablauf: von der Idee zur Veröffentlichung

1. **Ziel klären:** Seite, Zielgruppe, gewünschte Handlung und vorhandene Markenrichtlinien festlegen.
2. **Sicheren Prompt schreiben:** Nur die Informationen verwenden, die für den Entwurf nötig und freigegeben sind.
3. **Entwurf erzeugen:** Zuerst Layout und Inhalte im Builder prüfen; native Divi-Module haben Vorrang.
4. **Gestaltung veredeln:** Inhalte, Bilder, Abstände, Typografie und mobile Darstellung individuell anpassen.
5. **Qualität prüfen:** Die Checkliste am Ende dieser Seite vollständig durchgehen.
6. **Erst dann veröffentlichen:** Vor einer größeren Änderung ein geprüftes Backup anlegen und den Rückfallweg kennen.

## Datenschutz und vertrauliche Inhalte

Divi AI ist ein externer KI-Dienst. Daraus folgt als vorsichtige Arbeitsregel: Was in Prompts, Kontext oder Bildreferenzen eingegeben wird, darf nicht einfach als intern oder lokal behandelt werden. Diese Regel ist eine Sicherheits- und Datenschutzvorsorge, kein pauschales rechtliches Urteil über den Dienst.

Ohne ausdrückliche rechtliche und organisatorische Prüfung gehören insbesondere nicht in Prompts oder Referenzen:

- personenbezogene Daten von Kunden, Interessenten oder Mitarbeitenden,
- Zugangsdaten, API-Schlüssel, Tokens oder andere Secrets,
- nicht veröffentlichte Geschäfts-, Angebots- oder Projektdaten,
- vertrauliche Kundenbilder, interne Screenshots oder geschützte Dokumente.

Vor einem Einsatz für ein Kundenprojekt sollten Verantwortliche Zweck, Freigabe, Datenminimierung und gegebenenfalls vertragliche bzw. datenschutzrechtliche Anforderungen klären. Bei Unsicherheit wird mit anonymisierten Platzhaltern gearbeitet oder auf Divi AI verzichtet.

## Bilder und Kennzeichnung

KI-generierte oder KI-bearbeitete Bilder brauchen eine bewusste redaktionelle Entscheidung. Prüfe Bildrechte, Marken- und Persönlichkeitsrechte sowie die in deinem Einsatzfall erforderliche Kennzeichnung. Wenn eine Kennzeichnung erforderlich oder vereinbart ist, muss sie nachvollziehbar, barrierefrei und passend zum Bild umgesetzt werden.

Auch ein gutes KI-Bild ersetzt nicht den Bildcheck: Es darf keine irreführenden Details, ungewollten Marken, unplausiblen Produkte oder problematischen Darstellungen enthalten.

## Für Entwickler und KI-Agenten

### Reihenfolge der Umsetzung

1. Bestehende native Divi-Module und deren Einstellungen prüfen.
2. Erst danach Divi AI für Layout-, Text- oder Bildentwürfe einsetzen.
3. Erzeugte Layouts im Visual Builder überarbeiten, statt sie ungeprüft zu übernehmen.
4. Individuellen Code nur einsetzen, wenn ein natives Modul die Anforderung nicht erfüllt.
5. Code in einem sicheren Staging-System testen und erst nach Review übertragen.

Divi AI kann nach Herstellerangabe auch beim Erstellen von Code helfen. Das ist ein Ausgangspunkt, keine Freigabe. Insbesondere HTML, CSS und JavaScript müssen auf Sicherheit, Barrierefreiheit, Performance, Kompatibilität und Wartbarkeit geprüft werden. Keine Secrets in Code, Kommentare oder Builder-Felder eintragen.

### Prompt-Vorlage für einen sicheren Entwurf

```text
Erstelle einen ersten Layoutentwurf für eine [Seitentyp]-Seite.
Zielgruppe: [anonymisierte Zielgruppe].
Ziel: [gewünschte Handlung].
Verwende zuerst native Divi-Module und eine klare, zugängliche Struktur.
Keine personenbezogenen Daten, Zugangsdaten, Kundeninterna oder geschützten Bilder verwenden.
Liefere nur einen Entwurf, den ich anschließend im Visual Builder prüfe und bearbeite.
```

### Arbeitsauftrag für KI-Agenten

- Keine Freigabe für einen KI-Entwurf voraussetzen.
- Keine Inhalte oder Medien an Divi AI übergeben, wenn Herkunft, Rechte oder Vertraulichkeit ungeklärt sind.
- Keine globalen Layouts, Header, Footer, Menüs oder Datenschutzeinstellungen ohne ausdrücklichen Auftrag verändern.
- Änderungen in kleinen, nachvollziehbaren Schritten durchführen und vor dem Veröffentlichen eine Vorschau prüfen.
- Bei Rechts-, Datenschutz- oder Markenfragen an eine verantwortliche Person eskalieren, statt zu raten.

## Qualitäts- und Publikationscheck

- [ ] Fakten, Aussagen, Namen, Preise und Links sind redaktionell geprüft.
- [ ] Bild- und Nutzungsrechte sind geklärt; eine KI-Kennzeichnung ist umgesetzt, falls sie erforderlich oder vereinbart ist.
- [ ] Bilder haben passende Alternativtexte; dekorative Bilder werden korrekt als dekorativ behandelt.
- [ ] Kontrast, Lesbarkeit, Tastaturbedienung und sichtbare Fokuszustände sind geprüft.
- [ ] Die Seite ist auf Desktop, Tablet und Mobilgerät nachvollziehbar und nutzbar.
- [ ] Überschriftenstruktur, Seitentitel, Meta-Beschreibung, interne Links und weitere SEO-Felder sind gepflegt.
- [ ] Native Divi-Module und -Einstellungen wurden bevorzugt; zusätzlicher Code ist begründet und getestet.
- [ ] Ein aktuelles, getestetes Backup und ein klarer Rückfallweg sind vorhanden.

## Quelle und Pflegehinweis

Funktionsumfang und Bedienoberfläche von Divi AI können sich ändern. Vor einem neuen Projekt oder einer besonderen Funktion immer die [offizielle Divi-AI-Produktseite](https://www.elegantthemes.com/ai/) und bei Bedarf die aktuelle Elegant-Themes-Dokumentation prüfen.
