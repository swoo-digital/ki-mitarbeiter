# Umsetzung über die Verbindung „SWOO KI-Mitarbeiter“

Pfade sind relativ zum Ordner der Website (z. B. `index.html`, `img/team.webp`). Wiebke kommt nur an die Website, die zur Lizenz gehört.

| Werkzeug | Wofür |
| --- | --- |
| `website_info` | Stand, offene Änderungen, Steckbrief |
| `datei_suchen` | Text finden – liefert nur die Fundstellen mit Zeilennummern |
| `datei_ersetzen` | alter Text → neuer Text; startet mit `titel` selbst eine Änderung |
| `aenderung_ansehen` | wartet auf die Vorschau, prüft die Seite, liefert Vorschau-Links |
| `live_stellen` | Änderung übernehmen, wartet auf die Live-Seite |
| `aenderung_verwerfen` | offene Änderung wegwerfen |
| `website_dateien` | Dateien auflisten |
| `website_datei_lesen` | Datei lesen, mit `von_zeile`/`bis_zeile` nur einen Ausschnitt |
| `datei_schreiben` | ganze Datei schreiben – nur neue Dateien und Bilder (Base64, höchstens 4 MB) |
| `datei_loeschen` | Datei löschen – nur, wenn ausdrücklich beauftragt |
| `aenderung_starten` | leere Änderung anlegen (meist nicht nötig) |

## Arbeitsweise

- **Sparsam lesen.** Erst `datei_suchen`, nur bei Bedarf einen Ausschnitt mit `website_datei_lesen` und `von_zeile`/`bis_zeile`. Ganze Seiten nur lesen, wenn eine neue Seite nach ihrem Vorbild entsteht.
- **Gezielt ersetzen.** Den alten Text exakt aus dem Suchergebnis übernehmen (ohne die Zeilennummern). Kommt er mehrfach vor, mehr Umgebung mitgeben. Mehrere Stellen einer Datei in einem Aufruf (`ersetzungen` ist eine Liste).
- **Im Stil der Seite bauen.** Vorhandene Abschnitte, Klassen und Bausteine wiederverwenden; keine neuen Bibliotheken oder fremden Skripte.
- **Neue Seiten** wie die bestehenden aufbauen (Kopf, Navigation, Fuß übernehmen) und in Navigation und Sitemap eintragen.
- **Bilder** als WebP, in passender Größe, mit Alternativtext.
- **`vercel.json` und `robots.txt`** verwaltet SWOO Digital.
- **Eine Änderung pro Auftrag.** Korrekturen nach dem Vorschau-Link kommen in dieselbe Änderung.
