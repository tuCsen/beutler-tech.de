# Beutler Tech Website

Website von [Beutler Tech](https://beutler-tech.de): KI-Beratung und KI-Einführung für kleine und mittelständische Unternehmen am Bodensee.

## Aufbau

| Datei | Inhalt |
|-------|--------|
| `index.html` | Startseite (inkl. SEO-Metadaten, strukturierte Daten und FAQ) |
| `ki-beratung.html`, `ki-schulung.html`, `prozessautomatisierung.html`, `cloud-digitalisierung.html` | Leistungsseiten mit Paketen und Preisen |
| `preise.html` | Alle Pakete und Preise, KI-Sparring, Konditionen |
| `ratgeber.html`, `ratgeber-*.html` | Ratgeber (Blog): Übersicht und Artikel. Neue Artikel in der Übersicht und in `sitemap.xml` eintragen |
| `ueber-mich.html` | Über-mich-Seite (Foto: `assets/img/david-beutler.jpg`) |
| `impressum.html`, `datenschutz.html` | Pflichtangaben |
| `404.html` | Fehlerseite für GitHub Pages |
| `assets/css/style.css` | Gemeinsames Stylesheet |
| `assets/css/animation.css`, `assets/js/animation.js` | Animation „Warum Beutler Tech?“ auf der Startseite (Abschnitt `#warum`) |
| `assets/fonts/` | Lokal gehostete Schriften (Inter, Outfit, SIL OFL) |
| `assets/img/` | Social-Media-Vorschaubild, Apple-Touch-Icon |
| `logo-icon.svg`, `favicon.ico`, `favicon.png`, `robots.txt`, `sitemap.xml` | Icon und Dateien für Suchmaschinen |

Die Seite lädt keine externen Ressourcen (keine Google Fonts, kein CDN, kein Tracking). Die Icons stammen von [Lucide](https://lucide.dev) (ISC) und sind als SVG direkt im HTML eingebettet.

## Vor dem Livegang

- Mit goneo einen Vertrag zur Auftragsverarbeitung (AVV) abschließen, falls noch nicht geschehen.
- Bei Inhaltsänderungen das Datum `lastmod` in `sitemap.xml` aktualisieren.

## GitHub Pages Deployment

Die Seite wird über GitHub Pages mit der eigenen Domain **beutler-tech.de** ausgeliefert (`CNAME`).

## DNS Setup

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | tuCsen.github.io |
