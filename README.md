# krise-ki-prompt: Vorsorge-Check

Statische Seite ohne Build. Live: https://krise-ki-prompt.vercel.app (Vercel deployt bei Push auf `main`).

| Datei | Zweck |
|---|---|
| `index.html` | Seite mit Lage, Terminen, Quellen. Lädt den Check per `fetch` aus `prio-widget.html`. |
| `prio-widget.html` | Der Check. Funktioniert auch als einzelne Seite. Enthält Fragen, Regeln und das Lagebriefing für den KI-Text. |
| `fonts/` | Schibsted Grotesk und Source Serif 4, selbst gehostet, OFL. |
| `scripts/og-image.html` | Vorlage für `og-image.png` (1200 × 630, mit einem Browser abfotografieren). |
| `api/claude.js` | Früherer KI-Endpunkt. Wird von der Seite seit 29.12.2026 nicht mehr aufgerufen. |

## Wie der Check arbeitet

Die Empfehlungen entstehen im Browser aus den Listen `SCHRITTE` und `BEISEITE` in `prio-widget.html`.
Kein API-Schlüssel, keine Kosten, Antworten verlassen die Seite nicht. Vorher rief der Check `/api/claude`
auf und endete ohne `ANTHROPIC_API_KEY` immer in einer Fehlermeldung.

Karten haben eine Frist und können mit `bis` und `ab` (ISO-Datum) von selbst verschwinden oder erscheinen.
Beispiel: "Noch einmal volltanken" nur bis 31. Dezember.

## Bei einem Update

1. `prio-widget.html`: Stand (`data-stand`, Zeile unter der Überschrift, E-Mail-Text), `SCHRITTE`, `BEISEITE`,
   Lagebriefing (`#pf-briefing`, gleicher Text wie `KRISEN_KONTEXT` in prepperapp-gleichgesinnte) und `#pf-horizonte`.
2. `index.html`: Stand, Werte, Termine, `dateModified`.
3. `llms.txt`, `sitemap.xml`.
4. Lokal prüfen: `python3 -m http.server` im Ordner, Check einmal durchklicken.
