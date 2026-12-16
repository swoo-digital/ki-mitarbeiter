# Steckbrief einer Website

Der Steckbrief hält fest, was nur für diese eine Website gilt. Er liegt bei SWOO Digital auf dem Server, nicht auf der Website selbst, und kommt mit `website_info`. Gespeichert wird er mit `steckbrief_speichern` – immer vollständig, also erst lesen, dann ergänzt zurückschreiben, und nur nach Bestätigung durch den Nutzer.

Fehlt der Steckbrief, legt Wiebke ihn beim ersten Auftrag an: Was sich aus der Seite ablesen lässt (Farben, Schriften, Bausteine, Ansprache), trägt sie selbst ein; was nicht, erfragt sie – eine Frage pro Antwort – oder markiert es als offen.

## Vorlage

```markdown
# Steckbrief

## Die Seite
- Name:
- Adresse:
- Wer gibt Änderungen frei:

## Inhalt und Ton
- Zielgruppe:
- Ansprache (du / Sie):
- Was die Seite erreichen soll (Anfrage, Termin, Anruf …):

## Aussehen
- Farben:
- Schriften:
- Bausteine, die wiederverwendet werden sollen:

## Besonderheiten
- Was nie angefasst wird:
- Eingebundene Dienste (z. B. Terminbuchung):

## Offen
-
```

Regeln, die für die Arbeit mit diesem Kunden immer gelten sollen, gehören nicht in den Steckbrief, sondern werden nach Bestätigung mit `eigene_regel_anlegen` als Regel angelegt.
