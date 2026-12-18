# KI-Mitarbeiter von SWOO Digital

KI-Mitarbeiter, die in deinem eigenen Claude arbeiten. Jeder Mitarbeiter ist ein Plugin. Freigeschaltet wird er mit einem Lizenzschlüssel von SWOO Digital.

| KI-Mitarbeiter | Was er tut |
| --- | --- |
| **Wiebke Webseite** (`wiebke-webseite`) | Ändert und erweitert deine Website: Vorschau-Link im Browser ansehen, freigeben, live – ohne eigene technische Zugänge. |

## Einrichten

**1. Marketplace hinzufügen**

In Claude: Einstellungen → Plugins → *Add Marketplace* → *Add from a Repository*, dann `https://github.com/swoo-digital/ki-mitarbeiter` eintragen.

In Claude Code:

```bash
claude plugin marketplace add swoo-digital/ki-mitarbeiter
claude plugin install wiebke-webseite@swoo-ki-mitarbeiter
```

**2. Plugin installieren**, z. B. `wiebke-webseite`.

**3. Verbinden.** Beim ersten Aufruf („Wiebke, …“) verbindet Claude den Dienst „swoo-ki-mitarbeiter“. Es öffnet sich eine Seite von SWOO Digital, auf der du einmal deinen Lizenzschlüssel eingibst. Danach ist der KI-Mitarbeiter einsatzbereit.

Den Lizenzschlüssel bekommst du von SWOO Digital. Er gilt nur für dich und deine freigeschalteten KI-Mitarbeiter.

## Was wo liegt

- **Das Plugin** sagt nur, wer der KI-Mitarbeiter ist und dass er seine Regeln lädt.
- **Die Arbeitsweise und alle Regeln** liefert der Dienst von SWOO Digital, nur mit gültiger Lizenz. So wirken Änderungen sofort, ohne Plugin-Update.
- **Deine Website** betreibt SWOO Digital. Du brauchst keine eigenen Zugänge zu Hosting oder Code – nur Claude, das Plugin und deinen Lizenzschlüssel.

## Aufbau

```
.claude-plugin/marketplace.json            Katalog der KI-Mitarbeiter
plugins/<mitarbeiter>/.claude-plugin/      Manifest je Plugin
plugins/<mitarbeiter>/.mcp.json            Verbindung zum Dienst von SWOO Digital
plugins/<mitarbeiter>/skills/<name>/       SKILL.md: wer er ist, Regeln laden
```
