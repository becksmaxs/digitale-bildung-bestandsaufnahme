# Digitale Bildung im Unterricht: Bestandsaufnahme nach dem KMK-Kompetenzrahmen 2026

Eine einzelne Webseite, auf der Fachschaften und Jahrgangsteams eintragen, in welchen Unterrichtseinheiten sie die Kompetenzen des KMK-Rahmens „Bildung in der digitalen Welt“ (Aktualisierung vom 16.10.2026) bereits bearbeiten. Mit Arbeitsdefinition, wann eine Einheit als „digital“ zählt, Prüfhilfe, Kompetenzdetails und Abgabe als CSV-Datei. Eingetragen wird von der Unterrichtseinheit aus: Thema eingeben, zwei Prüffragen beantworten, passende Kompetenzen über Leitfragen in Alltagssprache ankreuzen.

**Keine Datenspeicherung auf einem Server.** Einträge bleiben im Browser des genutzten Geräts. Abgegeben wird eine CSV-Datei, die die Koordination zusammenführt.

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Seite und Programmcode, schulunabhängig |
| `daten/kmk-rahmen.js` | 22 Teilkompetenzen, Unterkompetenzen (sinngemäß), KI-Bezug |
| `daten/schule.js` | Alles Schulspezifische: Name, Kontakt, Termine, Ablageort, Fächer, vorbefüllte Kernmodule |
| `assets/fonts.css` | Schrift Figtree, lokal eingebettet (SIL OFL 1.1) |

Für eine andere Schule genügt es, `daten/schule.js` anzupassen.

## Abgabeformat (CSV, Semikolon, UTF-8)

`fachblatt;teilkompetenz;jahrgang;ki;thema;material;kernmodul;beschreibung`

- Zeile `#meta`: Fachblatt, gewählte Jahrgänge, Jahrgangsteam, Stand
- Zeilen mit `#nu`: Jahrgang wird im Fach nicht unterrichtet
- Teilkompetenz `1.1` bis `6.2`: vom Team bestätigte Zuordnung
- Teilkompetenz `B1` bis `B6`: nur der Bereich ist gewählt, die Koordination ordnet anhand der Beschreibung zu
- `ki` = 1, wenn das Team angegeben hat, dass es auch um KI geht (bei Teilkompetenzen nur, wenn diese einen KI-Bezug hat)
- `beschreibung`: der Pflichtsatz „Was tun die Schüler*innen dabei?“

## Eintragen

1. Einheit: Thema, Jahrgang, Material, zwei Prüffragen (Weg A Gegenstand, Weg B Werkzeug).
2. Was passiert: Bereich(e) antippen, einen Satz schreiben, KI ja/nein. Die Seite schlägt anhand von Stichworten passende Teilkompetenzen vor (`kw` in `daten/kmk-rahmen.js`); Antippen bestätigt.

## Veröffentlichung

GitHub Pages aus dem Zweig `main`, Ordner `/`.

## Stand

12/2026. Verantwortlich: Marc-William Becks, Koordinator für Digitale Bildung und Künstliche Intelligenz, Max-Schmeling-Stadtteilschule Hamburg.
