# Laktatschwellen – eigene Web-App

Die App läuft komplett im Browser. Es gibt keinen Server, keine Datenbank und keine laufenden Kosten. Schriften und PDF-Modul liegen im Ordner, es wird nichts von fremden Servern geladen.

## Vor dem Hochladen

In `impressum.html` die Platzhalter in eckigen Klammern ersetzen: Straße, PLZ, Ort und Telefonnummer. Eine Postfachadresse reicht nicht. Statt Telefon geht auch ein anderer schneller Kontaktweg, nur die E-Mail allein reicht nicht.

## Online stellen mit GitHub Pages (kostenlos)

1. Auf github.com ein kostenloses Konto anlegen. Der Benutzername steckt später in der Adresse, z. B. `svenschreiber` → `https://svenschreiber.github.io/laktat/`.
2. Oben rechts „+“ → „New repository“. Name: `laktat`, Sichtbarkeit „Public“, anlegen.
3. Im neuen Repository „uploading an existing file“ bzw. „Add file → Upload files“ wählen. Den **Inhalt** dieses Ordners (nicht den Ordner selbst) hineinziehen, also `index.html`, `sw.js`, die Ordner `fonts`, `icons`, `lib` usw. Unten „Commit changes“.
4. „Settings“ → „Pages“. Bei „Source“: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`, „Save“.
5. Nach ein bis zwei Minuten ist die App unter `https://BENUTZERNAME.github.io/laktat/` erreichbar.

## Auf dem Handy installieren

- iPhone (Safari): Teilen-Symbol → „Zum Home-Bildschirm“.
- Android (Chrome): Menü → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

Danach startet die App wie eine normale App und funktioniert auch ohne Netz.

## Updates

Geänderte Dateien im Repository wieder über „Add file → Upload files“ hochladen (gleichnamige Dateien werden ersetzt). Bei jedem Update in `sw.js` die Versionsnummer erhöhen, z. B. `laktat-v1` → `laktat-v2`. Sonst zeigen installierte Apps eventuell noch die alte Version.

## Hinweise

- Gespeicherte Tests liegen nur im Browser des jeweiligen Geräts. Tests aus der Claude-Version werden nicht übernommen.
- Impressum und Datenschutz sind bewusst kurz gehalten. Vor dem Livegang einmal gegenlesen lassen oder mit einem Generator (z. B. e-recht24) abgleichen.
- Wer GitHub nicht nutzen möchte: Der Ordner funktioniert auch bei anderen Anbietern für statische Seiten. Dann muss der Abschnitt „Hosting“ in `datenschutz.html` angepasst werden.
- Schriften: Mona Sans und Roboto Condensed, beide unter SIL Open Font License (Lizenztexte im Ordner `fonts`).
