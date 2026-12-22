---
title: "Chimera Agent 0.92.0: klarere Kosten, konfigurierbare Planung"
date: 2026-12-22
category: update
summary: "Kostenbelege nutzen jetzt öffentliche Preise, der Planner lässt sich pro Lane oder Run setzen, und die Desktop-Einstellungssuche findet das Model-Routing."
version: "0.92.0"
---

## Kostenbelege, die du tatsächlich abgleichen kannst

Vor 0.92.0 konnten Runs außerhalb von `serve` Belege erzeugen, die nicht dem erwarteten Preis entsprachen. Das Framework hatte seine eigene Sicht auf Modellkosten, und wenn ein Model-Slug nicht erkannt wurde, fiel der Beleg auf etwas Generisches zurück. Das machte es schwer, die Kosten eines Runs sich selbst oder jemandem zu erklären, der eine Rechnung prüft.

Dieses Release ändert, woher die Zahlen kommen. Runs außerhalb von `serve` nutzen jetzt den öffentlichen Preisindex von OpenRouter. Exakte Model-Slugs erhalten ihre eigenen Tarife, statt einen Fallback zu erben. Strict Calls behalten das bei der Zulassung verwendete Angebot bei, sodass der Beleg den Preis widerspiegelt, der für den Run tatsächlich akzeptiert wurde. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert.

Der praktische Effekt ist kleiner: Wenn du dir einen Beleg ansiehst, stammen die Modellzeile und die Tarifzeile jetzt aus derselben Quelle. Wer eine lokale Preistabelle gepflegt oder Belege nachträglich gepatcht hat, spart sich diesen Schritt für die abgedeckten Pfade.

## Planner-Steuerung dort, wo die Arbeit definiert wird

Der Planner war bisher ein globales Verhalten. Man konnte nicht sagen „diese Lane plant, diese nicht", ohne das gesamte Setup zu ändern. Das zwang dazu, zwischen Planungs-Overhead überall oder nirgends zu wählen.

Mit 0.92.0 ist `use_planner` eine Einstellung auf Kanban-Lanes, API-Runs und Workflow-Solve-Steps. Der Planner bleibt standardmäßig aktiviert, sodass sich bestehendes Verhalten nicht verschiebt. Aber jetzt kannst du ihn für eine Lane ausschalten, die eine feste Abfolge von Tool-Calls ausführt, oder ihn für einen einzelnen API-Run einschalten, bei dem die Aufgabe von einem Plan vor der Ausführung profitiert.

Das ist wichtig, weil Planung nicht kostenlos ist. Sie fügt einen Schritt hinzu, bevor der Agent handelt. Für deterministische Arbeit ist dieser Schritt reiner Overhead. Für offene Arbeit kann er den Unterschied zwischen einem fokussierten und einem abschweifenden Run ausmachen. Die Möglichkeit, dies pro Lane oder pro Run zu setzen, bedeutet, dass die Entscheidung bei der Arbeit liegt und nicht in einer globalen Config-Datei.

## Desktop-Einstellungen, die leichter zu finden sind

Die Einstellungssuche findet jetzt die Routing-Tabelle nach Modellrolle. Diese Tabelle existierte schon vorher, aber wenn man ihren exakten Namen nicht kannte, tauchte sie in der Suche nicht auf. Jetzt tut sie das.

Es gibt außerdem Korrekturen für brasilianisch-portugiesische Leser. Routing- und Belegtexte werden in dieser Locale korrekt angezeigt. Neue Konversationen und Answer-only-Turns zeigen einen klareren Status, sodass die Desktop-App nicht mehr raten lässt, ob ein Turn noch läuft oder bereits abgeschlossen ist.

## Was jetzt zu tun ist

Upgrade auf 0.92.0 und prüfe zwei Dinge. Erstens: Führe eine Aufgabe außerhalb von `serve` aus und sieh dir den Beleg an. Bestätige, dass Model-Slug und Tarif dem entsprechen, was du vom öffentlichen Preisindex erwartest. Zweitens: Öffne eine Lane oder einen API-Run, bei dem Planung unnötig ist, und setze `use_planner` auf false. Wenn das Verhalten gleich bleibt und der Run schneller ist, lass es dort ausgeschaltet.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
