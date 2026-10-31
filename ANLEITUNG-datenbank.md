# Eigene Datenbank für den Klassenvergleich

Ohne Datenbank funktioniert die App vollständig, nur der Vergleich „So haben andere gebraut“
fehlt. Wer ihn möchte, legt eine kostenlose Firebase Realtime Database an (Spark-Tarif, kein
Zahlungsmittel nötig). Dauer: etwa 15 Minuten.

## 1. Datenbank anlegen

1. Auf [console.firebase.google.com](https://console.firebase.google.com) mit einem Google-Konto
   anmelden und **Projekt hinzufügen**. Google Analytics wird nicht gebraucht.
2. Im Projekt **Build → Realtime Database → Datenbank erstellen**.
3. Als Standort **Belgien (europe-west1)** wählen, damit die Daten in der EU liegen.
4. **Im gesperrten Modus starten**.

## 2. Regeln einfügen

1. Reiter **Regeln** öffnen, alles markieren und durch den Inhalt von `firebase-regeln.json`
   ersetzen. **Veröffentlichen**.
2. Die Regeln erlauben nur, was die App braucht: neue Elixiere anlegen und Zähler um genau die
   zulässigen Schritte erhöhen. Rohdaten kann niemand lesen, nichts kann überschrieben oder
   gelöscht werden, und unbekannte Zutaten, Zusatzfelder oder überlange Texte werden abgewiesen.
3. Ein Restrisiko bleibt: Jemand kann per Skript viele gültig aussehende Elixiere absenden und so
   die Statistik verfälschen. Schaden entsteht dabei keiner, die Zähler lassen sich zurücksetzen.

## 3. Adresse in die App eintragen

Die Adresse steht oben im Reiter **Daten**, etwa
`https://mein-projekt-default-rtdb.europe-west1.firebasedatabase.app`. Sie muss in `index.html`
an **zwei** Stellen stehen:

1. `const DATENBANK_URL = "…";` im Skriptteil
2. ganz oben im `Content-Security-Policy`-Eintrag: `connect-src 'none'` durch
   `connect-src https://mein-projekt-default-rtdb.europe-west1.firebasedatabase.app` ersetzen

Fehlt die zweite Stelle, blockiert der Browser die Verbindung.

Danach den **Datenschutzhinweis** in `index.html` anpassen (Stellen mit `ANPASSEN`, deutsch und englisch).

## 4. Prüfen

1. Ein Elixier mit dem Klassencode `TEST` brauen.
2. In der Konsole unter **Daten** müssen `statistik/global` (mit `gesamt: 1`) und
   `statistik/klassen/TEST` erscheinen.
3. Erscheint in der App „Zähler: HTTP 401“, stimmen die Regeln oder die Adresse nicht.

## Was gespeichert wird

```
ergebnisse/<id>     ein Eintrag je Elixier: Zeit, Zutaten mit Dosis, Regal-Summen,
                    ggf. Klassencode und Name einer eigenen Zutat (nicht lesbar)
statistik/global    Zähler über alle Elixiere: gesamt, einheiten, eigene,
                    kategorien/<regal>, zutaten/<id>/anzahl und /summe
statistik/klassen/<CODE>   dieselben Zähler je Klassencode
```

Namen der Schülerinnen und Schüler werden nie gesendet.

## Zutaten ändern

Neue Zutaten-Kennungen müssen in `firebase-regeln.json` überall ergänzt werden, wo die Liste der
Kennungen steht: als eigener Eintrag unter `ergebnisse/$eintrag/zutaten` und in **jedem**
`matches(/^(geld|…)$/)`-Muster (zurzeit vier). Sonst werden Elixiere mit der neuen Zutat abgewiesen.

## Zurücksetzen

Testdaten entfernen: in der Konsole **beide** Knoten löschen, `ergebnisse` und `statistik`.
