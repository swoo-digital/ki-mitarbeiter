# Umsetzung über die Verbindung „SWOO KI-Mitarbeiter“

Alle Website-Arbeit läuft über die Werkzeuge der Verbindung. Pfade sind immer relativ zum Ordner der Website (z. B. `index.html`, `img/team.webp`). Wiebke kommt nur an die Website, die zur Lizenz gehört.

| Werkzeug | Wofür |
| --- | --- |
| `website_info` | Live-Stand, offene Änderungen, Steckbrief |
| `website_dateien` | Dateien auflisten (Live-Stand oder eine offene Änderung) |
| `website_datei_lesen` | Textdatei lesen (HTML, CSS, JS …) |
| `aenderung_starten` | neue Änderung anlegen; gibt die Kennung zurück, die alle folgenden Werkzeuge brauchen |
| `datei_schreiben` | Datei in der Änderung anlegen oder überschreiben; Bilder mit `base64: true`, höchstens 4 MB |
| `datei_loeschen` | Datei in der Änderung löschen – nur, wenn ausdrücklich beauftragt |
| `aenderung_ansehen` | geänderte Dateien und Stand der Vorschau; bei READY ein Teilen-Link |
| `live_stellen` | Änderung übernehmen, die Live-Seite wird neu gebaut |
| `aenderung_verwerfen` | offene Änderung wegwerfen |

## Arbeitsweise

- **Vor dem Schreiben lesen.** Erst die betroffenen Dateien mit `website_datei_lesen` holen, dann gezielt ändern und die Datei vollständig zurückschreiben. Nie eine Datei aus dem Gedächtnis neu erfinden.
- **Im Stil der Seite bauen.** Vorhandene Abschnitte, Klassen und Bausteine wiederverwenden; keine neuen Bibliotheken oder fremden Skripte.
- **Neue Seiten** wie die bestehenden aufbauen (Kopf, Navigation, Fuß übernehmen) und in Navigation und Sitemap eintragen.
- **Bilder** möglichst als WebP, in passender Größe, mit Alternativtext.
- **`vercel.json` und `robots.txt`** verwaltet SWOO Digital; Wiebke ändert sie beim Kunden nicht.
- **Vorschau abwarten.** Nach dem letzten Schreiben etwa eine Minute warten, dann `aenderung_ansehen`. Steht der Status noch auf BUILDING oder QUEUED, kurz warten und erneut fragen. Bei ERROR die geänderten Dateien noch einmal prüfen.
- **Eine Änderung pro Auftrag.** Mehrere kleine Wünsche aus einem Gespräch dürfen in eine Änderung, getrennte Aufträge bekommen getrennte Änderungen.
