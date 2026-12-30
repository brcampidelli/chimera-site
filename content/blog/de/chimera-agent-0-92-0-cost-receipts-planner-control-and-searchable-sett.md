---
title: "Chimera Agent 0.92.0: Kostenbelege, Planner-Steuerung und durchsuchbare Einstellungen"
date: 2026-12-30
category: update
summary: "Runs außerhalb von serve zeigen jetzt akkurate Kosten pro Modell, der Planner lässt sich pro Lane oder API-Call deaktivieren, und die Desktop-Suche findet die Routing-Tabelle."
version: "0.92.0"
---

## Was du zahlst, ist was du siehst

Die Kostenerfassung für Runs außerhalb von `serve` war geraten. Das System zog Preise aus einem generischen Katalogeintrag, wodurch verschiedene Modellvarianten oft identische, falsche Kosten anzeigten. Ein feingetuntes 20B-Modell und seine Basisversion meldeten denselben Preis, selbst wenn Provider unterschiedliche Tarife berechneten. Der Beleg, den du nach einem Run gesehen hast, spiegelte nicht wider, was der Provider tatsächlich abgerechnet hat.

Version 0.92.0 behebt das, indem für alle Nicht-`serve`-Runs auf den öffentlichen Preisindex von OpenRouter umgestellt wird. Wenn du einen exakten Modell-Slug verwendest, zeigt der Beleg jetzt den Tarif genau dieses Modells. Strict Calls gehen weiter: Sie behalten das exakte Angebot bei, das zum Admission-Zeitpunkt verwendet wurde, sodass die Zahl auf dem Beleg mit der Zahl übereinstimmt, die den Call autorisiert hat. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert, um die aktuellen Preise abzubilden. Wenn du Belege für Abrechnung oder Kostenanalyse exportiert hast, sind die Daten jetzt verlässlich.

## Der Planner ist nicht mehr verpflichtend

Vor diesem Release lief jede Kanban-Lane, jeder API-Run und jeder Workflow-Solve-Step mit aktiviertem Planner. Es gab keine Möglichkeit, ihn abzuschalten. Für deterministische Pipelines, bei denen du genau weißt, was der nächste Schritt sein soll, verursachte der Planner Latenz und Token-Overhead ohne Nutzen. Du hast für Planung bezahlt, die du nicht brauchtest.

Jetzt kannst du `use_planner` auf einzelnen Kanban-Lanes, API-Run-Konfigurationen und Workflow-Solve-Steps setzen. Der Planner bleibt standardmäßig aktiviert, damit bestehende Setups unverändert weiterlaufen. Aber wenn eine Lane eine feste Abfolge von Tool-Calls ausführt oder ein Solve-Step eine einzige bekannte Aktion hat, kannst du die Planung deaktivieren und den zusätzlichen Reasoning-Durchlauf überspringen. Die Änderung gilt pro Scope: Du kannst den Planner für explorative Lanes aktiviert lassen und für repetitive ausschalten — alles innerhalb desselben Projekts.

## Desktop-Einstellungen, die du tatsächlich findest

Die Einstellungssuche in der Desktop-App ignorierte bisher die Routing-Tabelle nach Modell und Rolle. Du konntest nach "router" oder "routing" suchen und bekamst keine Treffer, obwohl die Tabelle im Einstellungsbereich existierte. Der einzige Weg dorthin war, manuell durch alle Einstellungsabschnitte zu scrollen. Für alle, die mehrere Rollen mit unterschiedlichen Modellzuweisungen verwalten, wurde aus einem schnellen Check eine Sucherei.

Die Suche indexiert jetzt die Routing-Tabelle. Gib einen Rollennamen, einen Modell-Slug oder "routing" ein, und der Einstellungsbereich bringt dich direkt zur Tabelle. Dasselbe Update behebt zwei Lokalisierungsprobleme: Routing-Labels und Belegtexte werden jetzt korrekt auf brasilianischem Portugiesisch angezeigt, statt auf englische Fragmente zurückzufallen. Indikatoren für neue Konversationen und Statusmeldungen für Answer-only-Turns sind ebenfalls klarer, sodass du auf einen Blick erkennen kannst, ob ein Turn wartet, streamt oder abgeschlossen ist.

## Was experimentell bleibt

Mehrere Experimente haben Updates erhalten, bleiben aber opt-in mit unveränderten Defaults. Der Benchmark zur Speicherextraktion war nicht aussagekräftig, daher bleiben das 6.000-Zeichen-Limit und das globale Modell bestehen. Du kannst dich für ein explizites Extraktionsmodell und einen deterministischen Vorfilter entscheiden, wenn du sie testen möchtest. Das Experiment zu Cron-Modellstufen zeigte volle Korrektheit bei sieben von acht synthetischen Jobs, aber synthetische Jobs sind keine Produktions-Workloads, und die Defaults ändern sich nicht. Das schlanke Design-Refinement und die Prompt-Proportionalitäts-Experimente bleiben ebenfalls standardmäßig deaktiviert.

## Release beziehen

Upgrade mit `pip install chimera-agent --upgrade` und setze `use_planner` auf den Lanes oder API-Runs, bei denen du die Planung überspringen möchtest. Desktop-Installer sind unsigniert und können beim ersten Start eine Warnung anzeigen; die App verifiziert Signaturen bei Updater-Bundles. Vollständige Release Notes unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
