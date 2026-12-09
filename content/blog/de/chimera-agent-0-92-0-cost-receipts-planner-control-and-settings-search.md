---
title: "Chimera Agent 0.92.0: Kostenbelege, Planner-Steuerung und durchsuchbare Einstellungen"
date: 2026-12-09
category: update
summary: "Runs außerhalb von serve nutzen jetzt die Live-Preise von OpenRouter für Kostenbelege, der Planner lässt sich pro Run konfigurieren und die Desktop-Einstellungssuche findet jetzt die Routing-Tabelle."
version: "0.92.0"
---

## Was sich bei den Kostenbelegen ändert

Vor 0.92.0 stützte sich die Kostenerfassung für Runs außerhalb von `serve` auf einen statischen Katalog, der von den Live-Preisen der Provider abwich. Der Beleg, den man nach einem Run sah, konnte falsch sein – manchmal nur geringfügig, manchmal so sehr, dass Kapazitätsplanung unzuverlässig wurde. Das System hatte keine Möglichkeit zu wissen, dass ein Provider gestern seine Preise geändert hatte.

Dieses Release verbindet diese Runs mit dem öffentlichen Preisindex von OpenRouter. Wenn du einen exakten Model-Slug verwendest, spiegelt der Beleg jetzt den Tarif für genau dieses Modell zum Zeitpunkt des Aufrufs wider. Strict Calls – also solche, bei denen du einen bestimmten Provider oder eine Konfiguration festgelegt hast – behalten das Angebot bei, das zum Zeitpunkt der Annahme des Runs aktiv war. Du bekommst einen Beleg, der dem entspricht, was der Provider tatsächlich berechnet hat, und nicht dem, was der Katalog zu berechnen glaubte.

Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert. Wenn du diesen Eintrag genutzt und Unstimmigkeiten bemerkt hast, sollten diese jetzt verschwunden sein.

## Der Planner ist nicht mehr dauerhaft aktiv

Der Planner war ein globaler Standard ohne Ausschalter. Wenn du einen Workflow-Solve-Step, eine Kanban-Lane oder einen API-Call ausgeführt hast, wurde der Planner aktiviert, ob du es wolltest oder nicht. Für deterministische Pipelines, in denen Planung Latenz hinzufügt, ohne das Ergebnis zu verbessern, war das eine Reibung, die du nicht beseitigen konntest.

Du kannst jetzt `use_planner` für Kanban-Lanes, API-Runs und Workflow-Solve-Steps setzen. Der Standard bleibt an – bestehendes Verhalten ändert sich nur, wenn du explizit deaktivierst. Aber wenn du eine Lane hast, die eine bekannte Abfolge von Tool-Aufrufen ausführt, oder einen Solve-Step, bei dem der Pfad bereits klar ist, kannst du die Planung deaktivieren und den Overhead überspringen.

Das ist vor allem in Produktions-Pipelines entscheidend, wo Latenz Teil eines Service-Level-Ziels ist. Planung kann Sekunden zu einem Run hinzufügen. Wenn diese Sekunden dir kein besseres Ergebnis bringen, hast du jetzt die Kontrolle, sie zu entfernen.

## Desktop-Einstellungen, die man tatsächlich findet

Die Modell-nach-Rolle-Routing-Tabelle existierte in den Einstellungen, tauchte aber nicht in den Suchergebnissen auf. Man musste wissen, wo sie ist, und manuell dorthin navigieren. Wenn du prüfen wolltest, welches Modell Zusammenfassungen im Vergleich zur Tool-Auswahl übernimmt, hast du durch eine flache Liste von Einstellungseinträgen gescrollt.

Die Einstellungssuche indexiert jetzt die Routing-Tabelle. Gib "Routing" oder einen Rollennamen ein, und die Tabelle erscheint. Dasselbe Update behebt das Kopieren von Routing und Belegen in brasilianischem Portugiesisch, wo Beschriftungen zuvor defekt waren. Neue Konversationen und reine Antwort-Runden zeigen jetzt klarere Statusindikatoren, sodass du ohne Raten erkennen kannst, ob ein Turn noch streamt oder bereits abgeschlossen ist.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent --upgrade` und starte alle laufenden `serve`-Instanzen neu. Wenn du Desktop nutzt, lade den neuesten Installer von der Releases-Seite herunter. Der Installer ist unsigniert und kann beim ersten Start eine Meldung auslösen; danach verifiziert die App Signaturen bei Updater-Bundles.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
