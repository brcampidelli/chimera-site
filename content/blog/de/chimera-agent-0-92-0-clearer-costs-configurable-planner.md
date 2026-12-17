---
title: "Chimera Agent 0.92.0: Kosten klarer, Planer konfigurierbar"
date: 2026-12-17
category: update
summary: "Release 0.92.0 macht Run-Kosten besser prüfbar, legt den Planer als Option pro Lane offen und verbessert die Einstellungssuche in der Desktop-App."
version: "0.92.0"
---

## Kostenbelege, die sich tatsächlich abgleichen lassen

Runs außerhalb von `serve` haben ihre Preisdaten bisher aus einer Quelle bezogen, die von den tatsächlichen OpenRouter-Preisen abweichen konnte. Das machte Abrechnungen schwer vertrauenswürdig. Wenn ein Model-Slug nur ähnlich, aber nicht exakt war oder ein Strict Call das Angebot bei Annahme anpasste, konnte der Beleg eine Zahl ausweisen, die nicht den realen Kosten entsprach.

0.92.0 ändert das. Runs nutzen jetzt den öffentlichen Preisindex von OpenRouter. Exakte Model-Slugs erhalten ihre eigenen Raten, statt auf einen Fuzzy Match zurückzufallen. Strict Calls behalten das bei der Annahme gültige Angebot bei, sodass der Beleg die Entscheidung widerspiegelt, die das System zum jeweiligen Zeitpunkt getroffen hat – nicht eine spätere Neuberechnung. Der Katalogeintrag für `gpt-oss-20b` wurde ebenfalls auf die aktuelle Preisgestaltung aktualisiert.

Der praktische Effekt: Wenn du einen Run prüfst, gehen die Zahlen auf. Du kannst einen Beleg zum Modell, zur Rate und zum Annahmeangebot zurückverfolgen, ohne raten zu müssen, welche Preisquelle verwendet wurde. Das ist relevant für alle, die Kunden abrechnen, Experimentkosten tracken oder debuggen, warum ein Run teurer war als erwartet.

## Planer-Steuerung genau dort, wo du sie brauchst

Bisher war der Planer ein globales Verhalten. Man konnte ihn nicht für eine Kanban-Lane deaktivieren und für eine andere aktiv lassen oder ihn für einen bestimmten API-Run abschalten, ohne das gesamte Deployment zu ändern. Das erzwang einen Kompromiss: Entweder den Planer-Overhead überall in Kauf nehmen oder auf Planung dort verzichten, wo sie tatsächlich half.

`use_planner` ist jetzt auf Kanban-Lanes, API-Runs und Workflow-Solve-Steps konfigurierbar. Der Standard bleibt auf `true`, sodass sich bestehendes Verhalten nicht ändert, solange du nicht explizit abwählst. Du kannst das Flag jetzt aber pro Lane oder pro Run setzen. Das bedeutet, eine schnelle Lane, die bekannte Schritte ausführt, kann die Planung überspringen, während eine Research-Lane sie beibehält.

Das ist eine Änderung der Steuerungsebene, nicht der Modelle. Der Planer selbst ist derselbe. Geändert hat sich, wo du entscheiden kannst, ihn einzusetzen.

## Desktop-Einstellungen, die du findest

Die Einstellungssuche findet jetzt die Routing-Tabelle für Modelle nach Rolle. Vorher existierte die Tabelle, aber die Suche hat sie nicht angezeigt, sodass Nutzer wissen mussten, wo sie zu suchen hatten. Das ist behoben. Routing und das Kopieren von Belegen funktionieren jetzt auch korrekt auf brasilianischem Portugiesisch, und neue Konversationen sowie reine Antwort-Runden zeigen einen klareren Status an.

## Experimente bleiben Opt-in

Der Benchmark zur Speicherextraktion war nicht schlüssig, daher bleiben das 6.000-Zeichen-Limit und das globale Modell die Standardeinstellung. Ein explizites Extraktionsmodell und ein deterministischer Vorfilter sind als Opt-in-Flags verfügbar. Das Cron-Modellstufen-Experiment zeigte, dass die günstigere Stufe bei sieben von acht synthetischen Jobs vollständig korrekt war, aber der Benchmark hat keine Produktionsjobs gemessen, daher bleiben die Standardeinstellungen unverändert. Die Experimente zur schlanken Design-Verfeinerung und zur Prompt-Proportionalität bleiben standardmäßig deaktiviert.

Keines dieser Experimente ändert, was du out of the box bekommst. Es sind Flags, die du aktivieren kannst, wenn du das Verhalten in deinen eigenen Workloads testen möchtest.

## Was jetzt zu tun ist

Upgrade auf 0.92.0 und prüfe deine Belege für Runs außerhalb von `serve`. Wenn du Lanes hast, die keine Planung benötigen, setze `use_planner: false` auf diesen Lanes und vergleiche die Latenz. Desktop-Nutzer sollten in den Einstellungen nach der Routing-Tabelle suchen, um zu bestätigen, dass sie angezeigt wird. Alle Details stehen in den [Release Notes][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
