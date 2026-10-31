# Mein Glückselixier

**Ich mach mich glücklich? – eine Werkstatt der Tugenden nach al-Ghazālīs „Elixier der Glückseligkeit“**

Eine Web-App für den Philosophie- und Ethikunterricht in der Sekundarstufe I, auf Deutsch und Englisch. Schülerinnen und
Schüler brauen aus 32 Glückszutaten ihr persönliches Glückselixier. Sie haben nur 15 Einheiten und
müssen abwägen. Anschließend vergleichen sie ihr Elixier mit der Klasse und mit al-Ghazālīs
Unterscheidung zwischen äußeren Gütern und inneren Schätzen, die man nur üben kann.

- **Ausprobieren:** [glueckselixier.de](https://glueckselixier.de) – auf Englisch: [glueckselixier.de/?lang=en](https://glueckselixier.de/?lang=en)
- **Fachbeitrag mit Unterrichtsmaterial:** *Praxis Philosophie & Ethik* (Angaben folgen)

## Was im Paket steckt

| Datei | Inhalt |
|---|---|
| `index.html` | die ganze App in einer Datei (HTML, CSS und JavaScript, ohne Framework) |
| `kimiya.jpg`, Icons, `manifest.webmanifest` | Bild und App-Symbole |
| `firebase-regeln.json` | Regeln für eine eigene Datenbank (optional) |
| `ANLEITUNG-datenbank.md` | Schritt für Schritt: eigene Datenbank für den Klassenvergleich |

## Eigene Kopie veröffentlichen

1. Alle Dateien auf einen Webspace laden (oder GitHub Pages, Netlify o. Ä.). Ein Build ist nicht nötig.
2. In `index.html` **Impressum und Datenschutzhinweis** mit den eigenen Angaben füllen,
   auch die englische Fassung des Datenschutzhinweises. Die Stellen sind mit `ANPASSEN` markiert.
3. Ohne Datenbank funktioniert alles außer dem Vergleich „So haben andere gebraut“.
   Es wird dann nichts gesendet. Für den Klassenvergleich: `ANLEITUNG-datenbank.md`.

Die App setzt keine Cookies, lädt keine externen Skripte oder Schriften und speichert den Namen
der Schülerinnen und Schüler nur auf dem eigenen Gerät.

## Sprachen

Deutsch ist die Quelle: Die deutschen Texte stehen in `index.html` unter `REGALE` und im HTML.
Übersetzungen stehen im Abschnitt `SPRACHEN` (`TEXTE`, `REGAL_NAMEN`, `ZUTATEN_TX`, `GHAZALI_TX`).
Für eine neue Sprache dort je einen Block ergänzen und die Sprache in `SPRACHEN` eintragen.
Fehlt ein Text, erscheint die deutsche Fassung. Mit `?lang=en` in der Adresse startet die App
direkt in einer Sprache.

## Zutaten ändern

Die Zutaten stehen in `index.html` unter `REGALE` (Name, Beschreibung, Wirkung, Frage) und
`REIHENFOLGE`, die Übersetzungen unter `ZUTATEN_TX`. Wer eine Datenbank nutzt, muss neue Kennungen auch in `firebase-regeln.json`
eintragen (siehe Anleitung).

## Lizenz

Code: MIT (`LICENSE`). Texte: CC BY 4.0 (`LIZENZ-INHALTE.md`).
Namensnennung: „Glückselixier – Eymen Khamassi, CC BY 4.0“.
