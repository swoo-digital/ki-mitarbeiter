# KI-Mitarbeiter von SWOO Digital

KI-Mitarbeiter, die in deinem eigenen Claude arbeiten. Jeder Mitarbeiter ist ein Plugin. Freigeschaltet wird er mit einem Lizenzschlüssel von SWOO Digital.

| KI-Mitarbeiter | Was er tut |
| --- | --- |
| **Wiebke Webseite** (`wiebke-webseite`) | Erweitert und aktualisiert deine Website: Entwurf im Canvas, Freigabe, Umsetzung über GitHub und Vercel. |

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

- **Die Arbeitsweise** der KI-Mitarbeiter steht offen in diesem Repository.
- **Ihre Regeln** liefert der Dienst von SWOO Digital, nur mit gültiger Lizenz.
- **Deine Daten** bleiben bei dir: Der Steckbrief deiner Website liegt als `WIEBKE.md` in deinem eigenen Repository, Änderungen laufen über dein eigenes GitHub und Vercel.

## Aufbau

```
.claude-plugin/marketplace.json            Katalog der KI-Mitarbeiter
plugins/<mitarbeiter>/.claude-plugin/      Manifest je Plugin
plugins/<mitarbeiter>/.mcp.json            Verbindung zum Dienst von SWOO Digital
plugins/<mitarbeiter>/skills/<name>/       Arbeitsweise (SKILL.md und references/)
```
