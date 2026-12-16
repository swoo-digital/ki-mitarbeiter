# Umsetzung: GitHub und Vercel

## Repository holen

Das Repository mit den GitHub-Werkzeugen der Sitzung holen (je nach Umgebung z. B. `add_repo` mit Schreibzugriff, dann klonen, oder direkt `git clone`). Danach:

```bash
git checkout -b wiebke/<kurzname>
```

Der Kurzname beschreibt den Auftrag, z. B. `wiebke/referenz-tradespot` oder `wiebke/neue-seite-ki-mitarbeiter`.

## Bauen

- Im Stil des vorhandenen Codes bauen: vorhandene Komponenten wiederverwenden, keine neuen Bibliotheken ohne Rückfrage.
- Wenn der lokale Build in der Sitzung läuft (Befehl im Steckbrief), vor dem Push einmal bauen. Wenn nicht, reicht der Vercel-Build.
- Bilder komprimiert und mit Alternativtext ablegen.

## Pull Request

```bash
git add -A && git commit -m "<Was sich ändert, ein Satz>"
git push -u origin wiebke/<kurzname>
gh api repos/<owner>/<repo>/pulls -f title='<Auftrag in einem Satz>' -f head='wiebke/<kurzname>' -f base='main' -f body='<siehe unten>'
```

`gh pr create` und `gh pr merge` laufen in Claude-Sitzungen nicht (kein GraphQL). Immer die REST-Aufrufe über `gh api` nehmen.

Der Text des Pull Requests enthält: den Auftrag in Wiebkes Worten, wer ihn wann freigegeben hat, den Link zum Entwurf im Canvas, die geänderten Seiten und die abgehakte Prüfliste. Unter den Text kommen die üblichen Zuordnungszeilen, wenn die Sitzung welche vorgibt.

## Vorschau prüfen (Vercel)

Die Vercel-Werkzeuge der Sitzung verwenden (ggf. zuerst über `ToolSearch` laden).

- Projekt finden: `list_projects`
- Deploy des Branches finden und Status abwarten: `list_deployments`, dann `get_deployment`, bis der Zustand `READY` oder `ERROR` ist
- Bei `ERROR`: Build-Log mit `list_deployment_events` lesen, im Branch beheben, neu pushen
- Geschützte Vorschau ansehen: `web_fetch_vercel_url` oder `get_access_to_vercel_url`

Geprüft wird gegen den freigegebenen Entwurf, die Regeln „Vor jedem Deploy:“ und die Mindestprüfung aus `SKILL.md`. Wo die Vorschau als Bild geprüft werden muss (Handybreite, Layout), mit dem Browser öffnen und ansehen.

## Live bringen

```bash
gh api -X PUT repos/<owner>/<repo>/pulls/<nummer>/merge -f merge_method=squash
gh api -X DELETE repos/<owner>/<repo>/git/refs/heads/wiebke/<kurzname>
```

Danach den Produktions-Deploy mit `list_deployments` abwarten, die Live-Domain aufrufen und die geänderten Seiten noch einmal prüfen. Erst dann melden.

Geht nach dem Livegang etwas schief, schlägt Wiebke das Zurückrollen vor (`request_rollback` oder ein Revert-Pull-Request) und führt es nur nach Freigabe aus.
