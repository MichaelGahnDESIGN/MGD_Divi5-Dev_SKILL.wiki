# DSGVO und Fonts

## Das Google-Fonts-Problem

Wenn eine Website Fonts von `fonts.googleapis.com` lädt, wird die IP-Adresse des Besuchers an Google-Server in den USA gesendet. Das Landgericht München I urteilte im Januar 2022, dass dies gegen die DSGVO verstößt (IP-Adresse = personenbezogenes Datum, Drittlandtransfer ohne Einwilligung).

Websites haben seit 2022 Abmahnungen und Bußgelder erhalten.

## Lösung 1: Fonts lokal hosten (empfohlen)

### Fonts herunterladen

[google-webfonts-helper.herokuapp.com](https://google-webfonts-helper.herokuapp.com/) lädt WOFF2 und WOFF-Dateien für jede Google-Font herunter — ohne Internetzugang zu Google. Einfach Font wählen, Stärken auswählen, ZIP herunterladen.

### Im Child-Theme ablegen

```
themes/mein-child-theme/
└── fonts/
    ├── open-sans-v36-latin-regular.woff2
    ├── open-sans-v36-latin-regular.woff
    ├── open-sans-v36-latin-700.woff2
    └── open-sans-v36-latin-700.woff
```

### @font-face in CSS

```css
/* themes/mein-child-theme/css/fonts.css */

@font-face {
    font-family: 'Open Sans';
    font-style: normal;
    font-weight: 400;
    font-display: swap;
    src: local(''),
         url('../fonts/open-sans-v36-latin-regular.woff2') format('woff2'),
         url('../fonts/open-sans-v36-latin-regular.woff')  format('woff');
}

@font-face {
    font-family: 'Open Sans';
    font-style: normal;
    font-weight: 700;
    font-display: swap;
    src: local(''),
         url('../fonts/open-sans-v36-latin-700.woff2') format('woff2'),
         url('../fonts/open-sans-v36-latin-700.woff')  format('woff');
}
```

### Divi Google Fonts deaktivieren!

In **Divi → Theme Options → General → Google Fonts** auf **deaktiviert** stellen. Sonst lädt Divi die Fonts trotzdem von Google, auch wenn das Child-Theme sie lokal bereitstellt.

---

## Lösung 2: Bunny Fonts (EU-CDN)

Bunny Fonts (BunnyWay d.o.o., Slowenien) ist ein 1:1-Ersatz für die Google Fonts API:
- Keine IP-Protokollierung
- Kein Tracking
- Server ausschließlich in der EU
- Kostenlos, kein Account nötig

**URL-Schema:** Einfach `googleapis.com` durch `bunny.net` ersetzen.

```css
/* Statt Google Fonts: */
/* @import url('https://fonts.googleapis.com/css2?family=Open+Sans'); */

/* Bunny Fonts (DSGVO-konform): */
@import url('https://fonts.bunny.net/css?family=open-sans:400,700&display=swap');
```

**Divi Plugin:** [bunny-fonts-for-divi](https://wordpress.org/plugins/bunny-fonts-for-divi/) — ersetzt automatisch alle Google-Font-Aufrufe in Divi durch Bunny-Fonts-Äquivalente.

---

## DSGVO-Checkliste für WordPress/Divi

- [ ] **Google Fonts** in Divi Theme Options deaktiviert
- [ ] **Fonts** lokal oder via Bunny Fonts gehostet
- [ ] **Kein externes CDN** für Scripts und Styles (alles lokal)
- [ ] **Cookiebanner** wenn Tracking, Analytics oder Cookies verwendet werden
- [ ] **Consent Mode v2** wenn Google Analytics/GTM eingesetzt wird
- [ ] **Datenschutzerklärung** enthält alle verwendeten Dienste und Verarbeitungszwecke
- [ ] **SSL** aktiv, alle HTTP-Anfragen zu HTTPS umgeleitet
- [ ] **Kontaktformulare** speichern nur was nötig, mit Einwilligung
- [ ] **wp-config.php** enthält keine personenbezogenen Daten (DB-Zugangsdaten sind technische Daten, ok)
- [ ] **Debug-Log** (`debug.log`) enthält keine personenbezogenen Daten

---

## Empfohlene Plugins für DSGVO-Konformität

| Plugin | Zweck | Kosten |
|--------|-------|--------|
| Borlabs Cookie | Professioneller Cookie-Consent | Kostenpflichtig |
| Complianz | DSGVO-Compliance Suite | Kostenlos + Pro |
| OMGF | Google Fonts lokal hosten | Kostenlos |
| BunnyFonts for Divi | Google Fonts durch Bunny Fonts ersetzen | Kostenlos |
| Wordfence Security | Sicherheit und Firewall | Kostenlos + Pro |
