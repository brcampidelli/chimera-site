---
title: "Chimera Agent 0.92.0: Abrechnungskontrolle, Planer-Steuerung und schärfere Einstellungen"
date: 2026-12-27
category: update
summary: "Präzisere Kostenbelege durch Live-Preisdaten, ein konfigurierbarer Planer für Kanban- und API-Runs und eine durchsuchbare Modell-Routing-Tabelle in den Desktop-Einstellungen."
version: "0.92.0"
---

## Was sich für Agent-Entwickler tatsächlich geändert hat

Drei Änderungen in 0.92.0 betreffen die Art und Weise, wie ihr Kosten, Planung und Konfiguration steuert. Der Rest des Releases strafft bestehende Standardeinstellungen.

**Kostenbelege spiegeln jetzt reale Preise wider.** Vor diesem Release verwendeten Runs außerhalb von `serve` einen statischen Katalog, der von den tatsächlichen Anbieterpreisen abwich. Man konnte sich nicht darauf verlassen, dass die Abrechnung dem entsprach, was OpenRouter berechnete. Der Agent zieht jetzt zur Laufzeit den öffentlichen Preisindex von OpenRouter heran. Exakte Modell-Slugs erhalten ihre eigenen Raten, anstatt auf einen Fuzzy-Match oder einen Familiendurchschnitt zurückzufallen. Strict-Calls – bei denen eine bestimmte Modellversion festgelegt wird – behalten das exakte Angebot bei, das bei der Zulassung verwendet wurde, sodass der Beleg eine Aufzeichnung der vom Agenten getroffenen Entscheidung ist und keine nachträgliche Schätzung. Der Eintrag `gpt-oss-20b` wurde ebenfalls aktualisiert, da seine alte Preisgestaltung keinen verfügbaren Endpunkt mehr widerspiegelte. Wenn ihr Kosten pro Run verfolgt oder die Nutzung weiterberechnet, sind diese Belege jetzt ohne manuelle Korrektur verwendbar.

**Der Planer ist nicht mehr ständig aktiv.** Der Planer war zuvor eine globale, unsichtbare Standardeinstellung. Man konnte ihn für eine Kanban-Lane nicht deaktivieren, ohne den gesamten Workspace zu beeinflussen, und API-Runs planten immer, unabhängig von der Aufgabe. Das erzwang Planungsschritte bei einfachen, deterministischen Workflows, wo sie Latenz und Token-Kosten ohne Nutzen verursachten. Jetzt ist `use_planner` ein Flag pro Kontext. Setzt es auf einer Kanban-Lane, übergebt es in einem API-Run oder schaltet es in einem Workflow-Lösungsschritt um. Der Standard bleibt aktiv, sodass sich das bestehende Verhalten nicht ändert, es sei denn, ihr entscheidet euch dagegen. Wenn ihr Lanes habt, die Karten durch eine feste Sequenz bewegen, könnt ihr die Planung dort deaktivieren und für ergebnisoffene Research-Lanes aktiviert lassen.

**Desktop-Einstellungen sind durchsuchbar.** Die Modell-nach-Rolle-Routing-Tabelle war in einem Panel vergraben, das nicht auf die Suchleiste der Einstellungen reagierte. Man musste wissen, wo sie sich befindet, und sich durchklicken. Jetzt erscheint sie in den Suchergebnissen. Derselbe Einstellungsbereich erhielt auch Korrekturen für brasilianisch-portugiesische Leser: Routing-Beschriftungen und Belegtexte wurden falsch übersetzt oder abgeschnitten und werden jetzt korrekt angezeigt. Neue Konversationen und reine Antwort-Runden zeigen klareren Statustext, sodass man nicht auf einen mehrdeutigen Spinner starrt.

## Was gleich geblieben ist – und warum

Mehrere Experimente sind gelandet, ohne die Standardeinstellungen zu ändern. Die Speicherextraktion wurde mit einer Obergrenze von 6.000 Zeichen und dem globalen Modell getestet, und die Ergebnisse waren nicht schlüssig. Ihr könnt euch für ein explizites Extraktionsmodell und einen deterministischen Vorfilter entscheiden, aber das Team ist noch nicht sicher genug, um alle umzustellen. Das Experiment zu den Cron-Modellstufen testete ein günstigeres Modell für synthetische Jobs. Es war in sieben von acht Fällen vollständig korrekt, aber synthetische Jobs sind keine Produktions-Workloads, daher bleibt die Standard-Modellstufe unverändert. Experimente zur Designverfeinerung und Prompt-Proportionalität sind weiterhin standardmäßig deaktiviert, da ihre Interaktion mit anderen Subsystemen nicht über genügend Konfigurationen hinweg gemessen wurde.

Das ist das Muster: Das Release gibt euch Stellschrauben für Dinge, die noch evaluiert werden, aber es dreht sie nicht für euch. Wenn ihr eine Cron-Pipeline mit hohem Volumen betreibt und die günstigere Stufe testen wollt, ist das Flag da. Wenn ihr mit der Speicherextraktion bei einem bestimmten Agenten experimentieren wollt, könnt ihr das tun. Nichts geht kaputt, wenn ihr sie ignoriert.

## Was jetzt zu tun ist

Aktualisiert mit `pip install chimera-agent --upgrade` und startet eure Desktop-App neu. Das Installationsprogramm ist unsigniert und fordert möglicherweise beim ersten Start auf; die App verifiziert danach Signaturen bei Updater-Bundles. Überprüft eure Kanban-Lanes und API-Runs auf Stellen, an denen die Planung keinen Mehrwert bietet, und setzt `use_planner: false`. Öffnet die Einstellungen, sucht nach einer Modellrolle und bestätigt, dass die Routing-Tabelle erscheint. Vollständige Release Notes gibt es unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
