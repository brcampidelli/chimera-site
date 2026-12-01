---
title: "Chimera Agent 0.92.0: Kostenbelege, Planer-Steuerung und Einstellungssuche"
date: 2026-12-01
category: update
summary: "Kostenbelege nutzen jetzt öffentliche Preisdaten, der Planer lässt sich pro Lane konfigurieren und die Desktop-Einstellungssuche findet die Routing-Tabelle."
version: "0.92.0"
---

## Was sich bei den Kostenbelegen ändert

Vor 0.92.0 basierte das Kosten-Tracking außerhalb von `serve` auf einer statischen, internen Preisliste, die von den echten Provider-Raten abwich. Man konnte den Zahlen im Beleg nicht trauen, besonders bei exakten Model-Slugs oder strikten Admission-Calls. Der Beleg war eine grobe Schätzung, keine belastbare Aufzeichnung.

Dieses Release stellt Läufe außerhalb von `serve` auf den öffentlichen Preisindex von OpenRouter um. Exakte Model-Slugs werden jetzt mit ihren eigenen Raten aufgelöst, statt auf einen unscharfen Match zurückzufallen. Strikte Calls behalten den Kostenvoranschlag, den sie bei der Zulassung erhalten haben, sodass der Beleg genau den Kosten entspricht, die vor dem Start des Laufs angezeigt wurden. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert und spiegelt nun die aktuellen Preise wider.

Für alle, die Agents gegen kostenpflichtige Endpunkte betreiben, entfällt damit eine Quelle für Budgetabweichungen. Man muss Belege nicht mehr manuell mit Provider-Dashboards abgleichen, um zu verstehen, was ein Lauf tatsächlich gekostet hat. Die Zahl auf dem Beleg ist die Zahl, die zählt.

## Planer-Steuerung genau dort, wo sie gebraucht wird

Der Planer war bisher immer und überall an. Wer eine schnelle Lane ohne Planung oder einen API-Lauf mit direkter Ausführung wollte, konnte das nicht konfigurieren. Der Planer-Schalter existierte nur in den globalen Einstellungen und erzwang eine Alles-oder-Nichts-Entscheidung für jede Lane, jeden API-Call und jeden Workflow-Solve-Step.

Version 0.92.0 führt `use_planner` als kontextbezogene Einstellung ein. Sie lässt sich für einzelne Kanban-Lanes, API-Läufe und Workflow-Solve-Steps setzen. Der Planer bleibt standardmäßig aktiv, sodass bestehende Setups ihr Verhalten nicht ändern. Aber jetzt kann man ihn dort abschalten, wo er nur Latenz ohne Mehrwert erzeugt – bei einfachen Retrieval-Lanes, deterministischen Tool-Chains oder generell Pfaden, in denen das Modell nicht von einer expliziten Planungsphase profitiert.

Das ist relevant, weil Planung reale Kosten in Tokens und Zeit verursacht. Eine Lane, die ein Dokument abruft und zusammenfasst, braucht keinen Plan. Eine Lane, die fünf Werkzeuge über drei Reasoning-Runden orchestriert, sehr wohl. Bisher hat man die Planungs-Steuer auf beide gezahlt. Jetzt entscheidet man selbst.

## Desktop-Einstellungen werden auffindbar

Die Einstellungssuche in der Desktop-App ignorierte bisher die Routing-Tabelle für die Modell-nach-Rolle-Zuordnung. Man konnte nach "Routing" oder einem Rollennamen suchen und bekam keine Treffer, obwohl die Tabelle im Einstellungsbereich existierte. Man musste wissen, wohin man scrollen muss.

Die Suche indexiert jetzt die Routing-Tabelle. Die Eingabe eines Rollennamens oder von "Routing" bringt einen direkt zu den Zuordnungseinstellungen. Das ist eine kleine Änderung im Code, aber eine echte Reduzierung von Reibung für alle, die mehrere Modelle über Rollen hinweg verwalten.

Dasselbe Desktop-Update behebt zwei Lokalisierungsprobleme. Routing-Labels und Belegtexte werden jetzt korrekt in brasilianischem Portugiesisch angezeigt, wo sie zuvor auf Englisch zurückfielen oder fehlerhafte Strings zeigten. Neue Konversationsindikatoren und Antwortstatus für reine Antwort-Turns sind ebenfalls klarer und beseitigen Unklarheiten darüber, ob ein Turn noch läuft oder bereits abgeschlossen ist.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent --upgrade` und starte die Desktop-App neu, falls du sie verwendest. Überprüfe deine Kanban-Lanes und API-Läufe auf Stellen, an denen Planung Kosten ohne Nutzen verursacht – du kannst jetzt `use_planner: false` in diesen Kontexten setzen. Gleiche deine Kostenbelege mit den neuen öffentlichen Preisen ab; sie sollten ohne manuelle Anpassung übereinstimmen.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
