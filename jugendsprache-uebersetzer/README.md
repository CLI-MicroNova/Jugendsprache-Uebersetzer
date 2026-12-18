# Jugendsprache-Übersetzer

Eine kleine Web-App, die Text (Hochdeutsch, Amtsdeutsch oder auch Kauderwelsch) mit der Claude API in deutsche Jugendsprache übersetzt. Du brauchst dafür einen eigenen API-Schlüssel aus der [Claude Console](https://console.anthropic.com/).

## Funktionen

- Eingabe des eigenen API-Schlüssels, ganz ohne Backend
- Modellauswahl (Haiku, Sonnet, Opus)
- Intensität einstellbar: dezent, mittel oder maximal drüber
- Optional: kurze Erklärung der verwendeten Slang-Wörter
- Live-Streaming der Antwort
- Anzeige der verbrauchten Input- und Output-Tokens
- Kopieren-Button

## Benutzen

Die App besteht aus einer einzigen Datei, `index.html`.

**Lokal:** `index.html` herunterladen und per Doppelklick im Browser öffnen.

**Über GitHub Pages:** Im Repository unter *Settings → Pages* als Quelle den Branch `main` und den Ordner `/ (root)` wählen. Nach kurzer Zeit ist die App unter `https://<dein-name>.github.io/<repo-name>/` erreichbar.

## Datenschutz und Sicherheit

- Der API-Schlüssel wird nur im `sessionStorage` des aktuellen Browser-Tabs gehalten und beim Schließen des Tabs verworfen.
- Anfragen gehen direkt vom Browser an `api.anthropic.com`. Es gibt keinen Server dazwischen.
- Dafür setzt die App den Header `anthropic-dangerous-direct-browser-access`. Das ist für private Nutzung mit dem eigenen Schlüssel gedacht. Veröffentliche die App nicht mit einem fest eingebauten Schlüssel und gib sie nicht für Dritte mit deinem Schlüssel frei.
- Gib keine vertraulichen oder personenbezogenen Daten ein, wenn du die App im Unternehmenskontext nutzt, ohne vorher die geltenden Regeln zu prüfen.

## Anpassen

Der System-Prompt steht in der Funktion `systemPrompt()` in `index.html`. Dort lässt sich der Stil ändern, zum Beispiel auf Piratensprache oder Beamtendeutsch.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
