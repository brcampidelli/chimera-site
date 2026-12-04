---
title: "Chimera Agent 0.92.0: Kostenbelege, Planner-Steuerung und durchsuchbare Einstellungen"
date: 2026-12-04
category: update
summary: "Runs außerhalb von serve zeigen jetzt akkurate Kosten pro Modell, der Planner lässt sich pro Lane oder API-Call deaktivieren und die Desktop-Einstellungssuche findet die Routing-Tabelle."
version: "0.92.0"
---

## Was sich beim Cost-Tracking ändert

Vor 0.92.0 basierten Kostenbelege für Runs außerhalb von `serve` auf einer statischen Preistabelle, die von den Live-Preisen abwich. Wenn man einen spezifischen Model-Slug verwendet hat, der nicht in der Tabelle stand, zeigte der Beleg einen generischen Fallback-Tarif oder gar nichts. Strict-Admission-Calls haben zwar ein Angebot gespeichert, aber der Beleg hat es nicht ausgewiesen – man konnte also nicht nachvollziehen, was tatsächlich berechnet wurde.

Dieses Release stellt diese Runs auf den öffentlichen Preisindex von OpenRouter um. Exakte Model-Slugs werden jetzt mit ihren eigenen Tarifen aufgelöst, statt einen Familien-Durchschnitt zu erben. Wenn ein Call über Strict Admission läuft, behält der Beleg das zum Zeitpunkt der Admission gültige Angebot bei. Man erhält einen Einzelposten, der der Entscheidung des Systems entspricht, nicht einer nachträglichen Schätzung. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert, sodass diese Modellfamilie nun aktuelle Preise meldet.

Diese Änderung ist relevant, wenn man Agenten außerhalb des Served-Pfads ausführt – Batch-Evaluierungen, einmalige Skripte, CI-Pipelines. Man kann sich jetzt darauf verlassen, dass der Beleg das widerspiegelt, was der Provider abrechnen wird, ohne eine separate Preisliste gegenchecken zu müssen.

## Planner-Steuerung wandert dorthin, wo man Runs konfiguriert

Der Planner war immer an. Man konnte ihn nicht für eine bestimmte Kanban-Lane, einen per API eingereichten Run oder einen Workflow-Solve-Step deaktivieren. Wenn eine Lane deterministische Tool-Chains enthielt, die nicht von einem LLM-Planungsdurchlauf profitierten, hat man trotzdem für die Planning-Tokens bezahlt. Wenn man die API mit einer bereits vorstrukturierten Aufgabe aufrief, lief der Planner dennoch.

Version 0.92.0 führt `use_planner` als Konfigurationsfeld für Lanes, API-Runs und Solve-Steps ein. Setzt man es auf `false`, wird der Planner für diesen Scope übersprungen. Der Standardwert bleibt `true`, sodass bestehende Setups ihr Verhalten nicht ändern. Das Feld ist gescoped: Eine Lane kann die Planung deaktivieren, während der übergeordnete Workflow sie für andere Steps aktiviert lässt. Ein API-Call kann den Lane-Default überschreiben.

Das ist ein Hebel für Kosten und Latenz. Planung deaktivieren, wo der eigene Code die Aufgabe bereits strukturiert. Anlassen, wo der Agent mehrdeutige Anweisungen zerlegen muss. Die Kontrolle liegt jetzt bei einem selbst, nicht beim Framework.

## Desktop-Einstellungen werden auffindbar

Die Einstellungssuche hat bisher allgemeine Präferenzen indiziert, aber die Routing-Tabelle nach Modell und Rolle ausgelassen. Wenn man sich erinnerte, dass es die Tabelle gab, musste man durch das Einstellungs-Panel scrollen, um sie zu finden. Wenn man sich nicht erinnerte, fand man sie womöglich gar nicht. Nutzer mit brasilianischem Portugiesisch sahen zudem fehlerhafte Labels in der Routing- und Beleg-Kopieransicht.

Die Suche liefert jetzt die Routing-Tabelle zurück, wenn man einen Modellnamen oder eine Rolle eintippt. Die Routing-Oberfläche und die Belegkopie werden auf brasilianischem Portugiesisch korrekt dargestellt. Neue Konversations-Indikatoren und Statusmeldungen für reine Antwort-Turns sind klarer, sodass man erkennen kann, was der Agent während Single-Response-Turns tut.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent==0.92.0`. Wer Agenten außerhalb von `serve` ausführt, sollte den nächsten Beleg auf modellspezifische Einzelposten prüfen. Wer Lanes oder API-Calls hat, die keine Planung benötigen, fügt `use_planner: false` in deren Konfiguration ein. Desktop-Nutzer unter macOS oder Windows sollten beachten, dass die Installer weiterhin unsigniert sind und beim ersten Start eine Warnung auslösen können; die App verifiziert Signaturen danach bei Updater-Bundles.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
