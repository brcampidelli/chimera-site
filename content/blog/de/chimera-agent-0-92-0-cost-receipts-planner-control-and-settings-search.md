---
title: "Chimera Agent 0.92.0: Kostenbelege, Planer-Steuerung und durchsuchbare Einstellungen"
date: 2026-12-29
category: update
summary: "Klarere OpenRouter-Kostenbelege, ein konfigurierbarer Planer, durchsuchbare Desktop-Einstellungen und mehrere optionale Experimente landen in 0.92.0."
version: "0.92.0"
---

## Was du zahlst, siehst du jetzt auch

Vor 0.92.0 basierte die Kostenerfassung außerhalb von `serve` auf einer statischen, internen Preistabelle, die von der Realität abwich. Wenn du einen bestimmten Model-Slug verwendet hast – besonders einen Fine-Tune oder eine weniger gängige Variante – zeigte der Beleg oft einen generischen oder veralteten Tarif. Das machte die Kostenzuordnung unzuverlässig. Man konnte den Zahlen nicht trauen, ohne die aktuelle Preisliste des Anbieters gegenzuchecken.

Dieses Release stellt Läufe außerhalb von `serve` auf den öffentlichen Preisindex von OpenRouter um. Wenn dein Agent ein Modell aufruft, gleicht das System den exakten Slug mit diesem Index ab. Strikt-Aufrufe behalten nun den zum Zeitpunkt der Annahme erfassten Kostenvoranschlag, sodass der Beleg dem entspricht, was der Anbieter für diese Anfrage tatsächlich berechnet hat. Der `gpt-oss-20b`-Katalogeintrag wurde ebenfalls aktualisiert, um die aktuellen Preise widerzuspiegeln.

Die Änderung erfolgt automatisch. Kein Konfigurations-Flag steuert sie. Wenn du Agenten außerhalb von `serve` ausführst und Belege prüfst, spiegeln die Zahlen jetzt die Echtzeit-Anbieterpreise wider, statt einer veralteten Nachschlagetabelle. Der Unterschied ist am deutlichsten, wenn du Modelle mischst oder Slugs verwendest, die zuvor auf einen Standardtarif zurückfielen.

## Der Planer ist nicht mehr immer an

Bislang lief der Planer bedingungslos. Jede Kanban-Lane, jeder API-getriggerte Lauf, jeder Workflow-Solve-Schritt aktivierte ihn. Es gab keine Möglichkeit, ihn für Aufgaben zu deaktivieren, bei denen die Planung Latenz hinzufügte, ohne das Ergebnis zu verbessern. Man zahlte die Token- und Zeitkosten, unabhängig davon, ob die Aufgabe von einer expliziten Zerlegung profitierte.

Version 0.92.0 macht `use_planner` als Konfigurationsschalter verfügbar. Setze ihn auf Kanban-Lanes, API-Läufen oder Workflow-Solve-Schritten. Der Standardwert bleibt `true`, sodass sich das bestehende Verhalten nicht ändert, es sei denn, du entscheidest dich aktiv dagegen. Der Schalter ist in zwei Szenarien am wichtigsten: einfache, einstufige Aufgaben, bei denen die Planung eine wortreiche, aber nutzlose Gliederung produziert, und latenzempfindliche Pipelines, bei denen der zusätzliche Roundtrip den Durchsatz beeinträchtigt. Schalte ihn in diesen Fällen aus und der Agent geht direkt zur Ausführung über.

## Desktop-Einstellungen sind jetzt durchsuchbar

Die Routing-Tabelle für Modelle nach Rolle in Desktop zu finden, erforderte bisher das Durchklicken verschachtelter Panels. Die Einstellungssuche ignorierte sie. Wenn man den genauen Pfad nicht kannte, scrollte man. Dieses Release indiziert die Routing-Tabelle, sodass sie in den Suchergebnissen erscheint. Die Korrektur behebt auch Routing- und Belegtexte in brasilianischem Portugiesisch, wo abgeschnittene Labels die Benutzeroberfläche irreführend machten. Neue Konversationen und reine Antwort-Runden zeigen jetzt klareren Statustext und beseitigen die Unklarheit, ob der Agent denkt oder festhängt.

## Experimente, die opt-in bleiben

Mehrere Experimente sind mit unveränderten Standardwerten gelandet. Die Speicherextraktion erhielt eine explizite Extraktionsmodell-Option und einen deterministischen Vorfilter, beide opt-in. Der Benchmark war nicht schlüssig, daher bleiben die 6.000-Zeichen-Grenze und das globale Modell bestehen. Cron-Modellstufen wurden mit synthetischen Jobs getestet – die günstigere Stufe war in sieben von acht Fällen vollständig korrekt – aber Produktions-Workloads wurden nicht gemessen, also bleiben die Standardwerte. Auch die Experimente zur Lean-Design-Verfeinerung und Prompt-Proportionalität bleiben standardmäßig deaktiviert.

Diese sind verfügbar, wenn du sie testen möchtest, aber nichts ändert sich automatisch unter dir.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent==0.92.0`. Wenn du Agenten außerhalb von `serve` ausführst, prüfe deinen nächsten Beleg – die Zahlen kommen jetzt vom Live-Index von OpenRouter. Wenn du latenzempfindliche Pipelines hast, überprüfe, wo der Planer keinen Mehrwert bringt, und setze `use_planner: false` für diese Schritte. Desktop-Nutzer unter macOS oder Windows sollten beachten, dass die Installer weiterhin unsigniert sind und beim ersten Start eine Warnung auslösen können; die App verifiziert danach Signaturen bei Updater-Bundles.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
