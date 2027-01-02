---
title: "Chimera Agent 0.92.0: Kosten klarer, Einstellungen schärfer und ein konfigurierbarer Planer"
date: 2027-01-02
category: update
summary: "Dieses Release bringt transparente Kostenverfolgung mit dem Preisindex von OpenRouter, eine durchsuchbare Modell-Routing-Tabelle in den Desktop-Einstellungen und einen optionalen Planer für Kanban-Lanes und API-Runs."
version: "0.92.0"
---

## Kostenbelege, denen du vertrauen kannst

Frühere Versionen ließen dich raten, was ein Run tatsächlich gekostet hat. Der Agent nutzte einen lokalen, statischen Preiskatalog, der von der Realität abwich. Modell-Slugs waren unscharf, sodass eine Anfrage an eine bestimmte Anbieter-Variante stillschweigend auf einen generischen Tarif zurückfallen konnte. Strikte Aufrufe – bei denen du ein Modell festgelegt und einen Fixpreis erwartet hast – behielten das bei der Zulassung verwendete Angebot nicht bei. Du sahst eine Zahl, konntest sie aber nicht zu einer Quelle zurückverfolgen.

Version 0.92.0 behebt das. Runs außerhalb von `serve` ziehen die Tarife jetzt direkt aus dem öffentlichen Preisindex von OpenRouter. Wenn du einen exakten Modell-Slug angibst, schlägt der Agent den Tarif genau dieses Slugs nach, statt auf die nächstgelegene Familie zu runden. Strikte Aufrufe tragen das Angebot durch den gesamten Lebenszyklus, sodass der Beleg mit der Entscheidung übereinstimmt, die bei der Zulassung des Aufrufs getroffen wurde. Der Eintrag für `gpt-oss-20b` im Katalog wurde aktualisiert, um die aktuellen Preise widerzuspiegeln. Das Ergebnis ist ein Beleg, den du abgleichen kannst, ohne eine separate Preisseite zu öffnen.

## Desktop-Einstellungen, die sich selbst finden

Die Modell-nach-Rolle-Routing-Tabelle zu finden, erforderte früher Klicks durch verschachtelte Panels. Wenn du nicht bereits wusstest, wo sie wohnt, hast du gescrollt. Die Einstellungssuche indizierte allgemeine Präferenzen, übersprang aber die Routing-Tabelle komplett. Leser mit brasilianischem Portugiesisch stießen ebenfalls an eine Wand: Routing-Beschriftungen und Belegtexte waren maschinell übersetzte Strings, die sich wie gebrochenes Englisch lasen, durch ein Wörterbuch gezwängt.

Jetzt erscheint die Routing-Tabelle in den Ergebnissen der Einstellungssuche. Tippe "Routing" oder einen Rollennamen ein, und die Tabelle taucht sofort auf. Die Übersetzungen für brasilianisches Portugiesisch wurden überarbeitet, sodass Routing- und Belegtexte natürlich klingen. Neue Konversationen und reine Antwort-Züge zeigen zudem klarere Statusindikatoren, sodass du weißt, ob der Agent auf Eingaben wartet oder einen Zug verarbeitet, ohne das Log inspizieren zu müssen.

## Einen Planer, den du ein- oder ausschalten kannst

Der Planer war immer an, und genau das war das Problem. Für schnelle Kanban-Lane-Schritte oder API-Runs, bei denen du die Sequenz bereits kanntest, fügte der Planer Latenz und Token-Overhead ohne Nutzen hinzu. Du konntest ihn weder pro Lane noch pro Run deaktivieren. Der einzige Workaround war, das Feature komplett zu vermeiden, indem man auf einem älteren Codepfad blieb.

Release 0.92.0 legt `use_planner` als Konfigurationsflag offen. Setze es auf einzelnen Kanban-Lanes, übergib es in API-Run-Parametern oder schalte es in Workflow-Solve-Schritten um. Der Planer bleibt standardmäßig aktiv, sodass bestehende Workflows ihr Verhalten nicht ändern. Wenn du weißt, dass eine Aufgabe deterministisch ist – ein einzelner Tool-Aufruf, eine feste Kette – schaltest du ihn aus und sparst dir den Roundtrip.

## Was experimentell bleibt

Mehrere Experimente erhielten Aufmerksamkeit, änderten aber keine Standards. Die Speicherextraktion bietet jetzt ein explizites Extraktionsmodell und einen deterministischen Vorfilter als Opt-in-Flags; der Benchmark war nicht schlüssig, daher bleiben die 6.000-Zeichen-Grenze und das globale Modell. Cron-Modell-Stufen wurden mit synthetischen Jobs getestet, und die günstigere Stufe bewältigte sieben von acht korrekt, aber Produktions-Workloads wurden nicht gemessen, daher bleiben die Standards unverändert. Die Experimente zur schlanken Design-Verfeinerung und Prompt-Proportionalität sind weiterhin standardmäßig deaktiviert und warten auf mehr Signal.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent --upgrade` und starte deine Desktop-App neu. Wenn du strikte Modellaufrufe verwendest, gleiche deinen nächsten Beleg mit dem OpenRouter-Preisindex ab – die Zahlen sollten übereinstimmen. Um den Planer-Toggle auszuprobieren, füge `use_planner: false` zu einer Kanban-Lane-Definition oder einem API-Run-Payload hinzu. Die vollständigen Release Notes findest du unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
