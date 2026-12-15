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

`fachblatt;teilkompetenz;jahrgang;ki;thema;material;kernmodul`

- Zeile `#meta`: Fachblatt, gewählte Jahrgänge, Jahrgangsteam, Stand
- Zeilen mit `#nu`: Jahrgang wird im Fach nicht unterrichtet
- `ki` = 1, wenn der KI-Aspekt der Teilkompetenz bearbeitet wurde (Eintrag „KI:“)

## Veröffentlichung

GitHub Pages aus dem Zweig `main`, Ordner `/`.

## Stand

12/2026. Verantwortlich: Marc-William Becks, Koordinator für Digitale Bildung und Künstliche Intelligenz, Max-Schmeling-Stadtteilschule Hamburg.
