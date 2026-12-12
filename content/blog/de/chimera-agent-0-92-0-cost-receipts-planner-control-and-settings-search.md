---
title: "Chimera Agent 0.92.0: Kostenbelege, Planersteuerung und durchsuchbare Einstellungen"
date: 2026-12-12
category: update
summary: "Kostenbelege nutzen jetzt den Live-Preisindex von OpenRouter für exakte Modellpreise. Der Planer ist pro Lane, API-Run oder Solve-Step konfigurierbar. Die Desktop-Einstellungssuche findet die Routing-Tabelle."
version: "0.92.0"
---

## Was sich beim Cost-Tracking ändert

Vor 0.92.0 basierten Kostenbelege außerhalb von `serve` auf einem statischen Katalog, der von der Live-Preisgestaltung abwich. Wenn man ein Modell mit einem exakten Slug ausführte – etwa eine bestimmte Quantisierung oder Provider-Variante – zeigte der Beleg oft den generischen Familienpreis oder, schlimmer noch, eine Nullkosten-Zeile, die die Ausgabenverfolgung unbrauchbar machte. Strict-Admission-Calls protokollierten, was der Router vermutete, nicht das, was zum Zeitpunkt der Zulassung tatsächlich angeboten wurde.

Dieses Release wechselt für Runs außerhalb von `serve` zum öffentlichen Preisindex von OpenRouter. Exakte Modell-Slugs werden jetzt mit ihren eigenen Preisen aufgelöst, statt auf einen Familienstandard zurückzufallen. Strict-Calls erfassen das bei der Zulassung verwendete Angebot, sodass der Beleg mit der Entscheidung des Routers übereinstimmt. Der `gpt-oss-20b`-Katalogeintrag wurde ebenfalls aktualisiert, um die aktuelle Preisgestaltung widerzuspiegeln. Wer Kosten pro Run auditiert oder interne Nutzer abrechnet, sieht jetzt Zahlen, die mit dem übereinstimmen, was OpenRouter tatsächlich berechnet hat.

Die Änderung ist wichtig, weil Kostenbelege der einzige Papierpfad für Non-Serve-Runs sind. Wenn Belege falsch waren, bedeutete das Debuggen einer Budgetüberschreitung, OpenRouter's Dashboard von Hand abzugleichen. Jetzt ist der Beleg die Quelle der Wahrheit.

## Planersteuerung verlässt das globale Flag

Der Planer war ein binärer globaler Schalter: an für alles oder aus für alles. Das funktionierte für frühe Experimente, brach aber zusammen, sobald Teams heterogene Workloads ausführten. Eine Kanban-Lane, die strukturiertes JSON verarbeitet, braucht keinen Planer; ein Solve-Step, der mit mehrdeutiger natürlicher Sprache umgeht, schon. Dieselbe Einstellung für beide zu erzwingen, bedeutete entweder Tokens für triviale Aufgaben zu verschwenden oder bei komplexen nicht zu planen.

Version 0.92.0 macht `use_planner` pro Kanban-Lane, pro API-Run und pro Workflow-Solve-Step konfigurierbar. Der Planer bleibt standardmäßig an, sodass bestehende Workflows ihr Verhalten nicht ändern. Man deaktiviert ihn dort, wo er stört. Die Einstellung befindet sich neben den anderen Konfigurationen pro Lane und Step, nicht in einem separaten Schalter, der in einem anderen Bildschirm vergraben ist.

Das ist eine schmale Änderung mit breiter Wirkung. Teams, die gemischte Workloads ausführen, können den Planer jetzt auf deterministischen Lanes stummschalten, ohne ihn bei logikintensiven Steps zu verlieren. Die API-Oberfläche akzeptiert das Flag direkt, sodass automatisierte Runs kein separates Konfigurationsprofil benötigen, nur um die Planung zu deaktivieren.

## Desktop-Einstellungen, die tatsächlich auffindbar sind

Die Modell-nach-Rolle-Routingtabelle existierte vor 0.92.0, aber die Einstellungssuche indexierte sie nicht. Man musste wissen, wo sie sich befand, und sich durch drei Ebenen verschachtelter Panels klicken. Neue Nutzer nahmen an, die Funktion existiere nicht; erfahrene Nutzer setzten ein Lesezeichen auf das Panel. Der Suchindex umfasst jetzt die Routingtabelle, sodass die Eingabe von "Routing" oder einem Rollennamen sie direkt herforbringt.

Zwei Lokalisierungsfikes werden im selben Update ausgeliefert. Routing- und Belegtexte werden jetzt korrekt in brasilianischem Portugiesisch angezeigt, wo zuvor abgeschnittene Zeichenketten das Layout zerbrachen. Anzeigen für neue Konversationen und der Status "nur Antwort"- Turns sind ebenfalls klarer – die UI verwendet nicht mehr denselben Spinner für Zustände, die unterschiedliche Dinge bedauten.

## Experimentelle Features: was opt-in ist und was unverändert bleibt

Mehrere Experimente sind hinter Feature-Flags gelandet, und keines ändert die Standards. Die Speicherextraktion akzeptiert jetzt ein explizites Extraktionsmodell und einen deterministischen Vorfilter, beides opt-in. Der Benchmark war nicht schlüssig, daher bleibn die 6.000-Zeichen-Grenze und das globale Modell die Standards. Eine günstigere Cron-Modellstufe war bei siben von acht synthetischen Jobs vollständig korrekt, aber der Benchmark maß keine Produktionsworkloads; die Standards sind unverändert. Die schlanken Design-Verfeinerungs- und Prompt-Proportionalitätsexperimente bleibn ebenfals standardmäßig aus.

Diese sind verfugbar, wenn man sie testen möchte, aber nichts verschiebt sich unter bestehenden Workflows.

## Was jetzt zu tun ist

Upgraden mit `pip install chimera-agent==0.92.0`. Wer Kosten außerhalb von `serve` verfolgt, sollte ein paar Belege gegen OpenRouter's Dashboard stichproben, um zu bestätigen, dass der neue Preisindex zu den Modell-Slugs passt. Um den Planer auf einer bestimmten Lane zu deaktivieren, `use_planner: false` zu deren Konfiguration hinzufügen. Desktop-Nutzer unter macOS oder Windows solltn beim ersten Start mit einem unsignierten Installer-Prompt rechnen; die App verifziert danach Signaturn auf Updater-Bundles.

Vollständige Release-Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
