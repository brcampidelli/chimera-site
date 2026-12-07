---
title: "Chimera Agent 0.92.0: Abrechnung, Planer-Steuerung und durchsuchbare Einstellungen"
date: 2026-12-07
category: update
summary: "Transparente Kostenabrechnung über den öffentlichen Preisindex von OpenRouter, konfigurierbarer Planer pro Lane oder Run und auffindbare Desktop-Einstellungen mit korrigierten Locale-Strings."
version: "0.92.0"
---

## Was sich für Agent-Entwickler tatsächlich geändert hat

Drei Dinge in diesem Release beseitigen Reibungspunkte, die man leicht übersieht – bis sie Zeit oder Geld kosten.

Erstens: Die Kostenabrechnung ist keine Blackbox mehr. Vor 0.92.0 nutzten Runs außerhalb von `serve` eine mitgelieferte Preistabelle, die von der echten Preisgestaltung abwich. Man konnte einen Beleg nicht einfach mit den aktuellen Anbieterpreisen abgleichen, und strikte Zulassungsentscheidungen hielten nicht das exakte Angebot fest, das zum Entscheidungszeitpunkt galt. Jetzt bezieht das Framework die Daten aus dem öffentlichen Preisindex von OpenRouter. Exakte Modell-Slugs erhalten ihre eigenen Raten, statt auf einen unscharfen Match zurückzufallen. Strikte Aufrufe bewahren das Angebot, das bei der Zulassung gültig war – der Beleg stimmt also mit der Entscheidung überein. Der Katalogeintrag für `gpt-oss-20b` wurde ebenfalls aktualisiert. Wer bisher die Kostenlogik überschreiben musste, um in Multi-Modell-Pipelines korrekt abzurechnen, braucht diesen Workaround nicht mehr.

Zweitens: Der Planer ist dort konfigurierbar, wo es darauf ankommt. Bisher war `use_planner` ein globaler Schalter. Wollte man Planung für eine bestimmte Kanban-Lane, aber nicht für eine andere, oder für einen API-Run, aber nicht für den nächsten, musste man Aufrufe außerhalb des Frameworks mit Bedingungslogik versehen. Das brach die deklarative Struktur von Lane- und Run-Definitionen auf. Jetzt ist `use_planner` eine Eigenschaft, die man direkt an einer Kanban-Lane, einem API-Run oder einem Workflow-Solve-Step setzt. Der Standardwert bleibt an, bestehende Pipelines verhalten sich also unverändert. Der Unterschied ist, dass man den Planer pro Lane für schnelle, deterministische Schritte abschalten kann, ohne Lanes zu beeinflussen, die den Reasoning-Overhead des Planers benötigen.

Drittens: Desktop-Einstellungen sind auffindbar und lesbar. Die Routing-Tabelle nach Modell-Rolle war bereits vorhanden, aber für die Einstellungssuche unsichtbar. Wer sich erinnerte, dass sie existiert, konnte dorthin navigieren. Wer das nicht tat, nahm an, das Feature fehle. Die Einstellungssuche zeigt sie jetzt an. Unabhängig davon wurden Routing-Beschriftungen und die Belegdarstellung in brasilianischem Portugiesisch falsch dargestellt, und die Status-Strings für neue Konversationen sowie reine Antwort-Runden waren mehrdeutig. Diese Strings sind korrigiert. Die Änderung ist klein, aber falsche Locale-Strings in einer Routing-UI führen zu Fehlkonfigurationen, die schwer zu debuggen sind, weil sie absichtlich aussehen.

## Was die Experimente uns sagen (und was nicht)

Drei Experimente sind gelandet, und alle drei bleiben opt-in mit unveränderten Standardwerten. Das ist die Kernaussage.

Die Speicherextraktion hat ein explizites Extraktionsmodell und einen deterministischen Vorfilter erhalten, beides opt-in. Der Benchmark war nicht schlüssig, daher bleiben die 6.000-Zeichen-Grenze und das globale Modell bestehen. Wer Extraktion auf langen Kontexten ausführt, kann jetzt ein separates Modell für diesen Schritt festlegen und den Vorfilter aktivieren, um Rauschen vor der Extraktion zu reduzieren. Ob das dem eigenen Workload hilft, ist nicht gemessen.

Cron-Modellstufen wurden mit synthetischen Jobs getestet. Die günstigere Stufe war in sieben von acht Fällen vollständig korrekt. Der Benchmark berührte keine Produktions-Workloads, daher bleiben die Standardwerte unverändert. Wer Cron-Pipelines betreibt, bei denen Kosten dominieren und das in synthetischen Tests beobachtete Fehlerprofil tolerierbar ist, dem steht die günstigere Stufe zur Verfügung. Man muss aktiv opt-in erklären.

Design-Verfeinerung und Prompt-Proportionalitäts-Experimente bleiben standardmäßig deaktiviert. Über sie werden keine neuen Aussagen getroffen.

## Was jetzt zu tun ist

Wer außerhalb von `serve` arbeitet, sollte den nächsten Beleg prüfen. Die Einzelposten sollten mit den öffentlichen Raten von OpenRouter für den exakten aufgerufenen Modell-Slug übereinstimmen. Bei Nutzung der strikten Zulassung ist das auf dem Beleg ausgewiesene Angebot dasjenige, das verwendet wurde.

Wer Lanes hat, die keine Planung benötigen, sollte auf diesen Lanes `use_planner: false` setzen. Der Planer-Overhead entfällt für diese Schritte, ohne den Rest der Pipeline zu beeinflussen.

Wer die Desktop-Version in brasilianischem Portugiesisch nutzt, sieht jetzt die Routing-Tabelle und Belege korrekt. Die Routing-Tabelle nach Modell-Rolle findet man jetzt über die Suchleiste der Einstellungen, statt dorthin navigieren zu müssen.

Release Notes mit der vollständigen Liste der Änderungen: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
