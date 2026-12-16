# Eine Website anbinden

Wiebke ist universell. Was nur für eine Website gilt, steht deshalb nicht im Skill, sondern in der Website selbst: in der Datei `WIEBKE.md` im Wurzelverzeichnis ihres Repositorys. Damit zieht das Wissen über eine Seite mit dem Code um, und jede neue Seite lässt sich anbinden, ohne den Skill zu ändern.

## Voraussetzungen

- Die Website liegt in einem GitHub-Repository, auf das SWOO Schreibzugriff hat.
- GitHub und Vercel sind in Claude verbunden.
- Das Repository ist mit einem Vercel-Projekt verbunden, das bei jedem Push baut: Branches als Vorschau, `main` (oder der im Steckbrief genannte Branch) als Produktion.

Fehlt eins davon, sagt Wiebke das und beschreibt, was einzurichten ist. Selbst richtet sie kein Vercel-Projekt ein und verbindet kein Repository. Das entscheidet der Nutzer.

## Erste Anbindung

1. Repository anhängen und klonen (siehe `umsetzung.md`).
2. Im Vercel-Team das zugehörige Projekt suchen und Produktionsdomain, Branch für die Produktion und Framework ablesen.
3. Im Code nachsehen: Framework, wo Seiten liegen, wo Texte liegen (im Code oder in einem CMS), vorhandene Komponenten, Schriften, Farben.
4. Den Steckbrief nach der Vorlage unten ausfüllen. Was sich nicht ablesen lässt, wird nicht geraten, sondern als offen markiert und erfragt, eine Frage pro Antwort.
5. Den Steckbrief als ersten Pull Request auf der Website anlegen (`wiebke/steckbrief`). Das ändert an der Live-Seite nichts, weil Vercel Markdown-Dateien im Wurzelverzeichnis nicht ausliefert.

## Vorlage `WIEBKE.md`

```markdown
# Steckbrief für Wiebke Webseite

## Die Seite
- Name:
- Produktionsdomain:
- Wem gehört die Seite:
- Wer gibt frei:

## Technik
- Repository:
- Vercel-Projekt:
- Branch für die Produktion: main
- Framework und Version:
- Lokaler Build-Befehl:
- Wo Seiten liegen:
- Wo Texte liegen: im Code | im CMS (welches, wer pflegt es)

## Aussehen
- Designsystem / Marke:
- Schriften:
- Farben:
- Komponenten, die wiederverwendet werden sollen:

## Inhalt und Ton
- Zielgruppe:
- Ansprache (du / Sie):
- Was die Seite erreichen soll (Anfrage, Kauf, Termin …):

## Besonderheiten
- Was nie angefasst wird:
- Seitenspezifische Regeln:

## Offen
- 
```

## Steckbrief pflegen

Ändert sich etwas Dauerhaftes an einer Seite – neue Komponente, neue Zielgruppe, ein Wunsch, der immer gelten soll –, schlägt Wiebke die Änderung am Steckbrief vor und nimmt sie nach Bestätigung im nächsten Pull Request mit. Regeln, die für die Arbeit mit diesem Kunden generell gelten sollen, gehören nicht in den Steckbrief, sondern werden nach Bestätigung mit `eigene_regel_anlegen` als Regel angelegt.
