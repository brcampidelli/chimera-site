---
title: "Chimera Agent 0.92.0: Klarere Kosten, konfigurierbare Planung und auffindbare Einstellungen"
date: 2026-12-28
category: update
summary: "Version 0.92.0 bringt transparentes Kosten-Tracking mit OpenRouters Preisindex, einen konfigurierbaren Planer für Runs und Lanes sowie ein durchsuchbares Einstellungs-Panel für das Modell-Routing."
version: "0.92.0"
---

Das Kosten-Tracking in Agent-Runs war eine ständige Reibungsfläche. Vor diesem Release verwendeten Runs außerhalb des `serve`-Befehls einen statischen, internen Preiskatalog. Dieser Katalog driftete von den aktuellen Provider-Preisen ab, sodass die Abrechnungen, die man nach einem Run sah, oft falsch waren. Wenn man einen exakten Model-Slug verwendete, der nicht im Katalog stand, griff das System auf einen generischen Tarif zurück oder zeigte gar nichts an. Strikte Admission-Calls – bei denen das Modell vor dem Run-Start festgelegt wird – bewahrten das bei der Zulassung verwendete Angebot nicht auf, was es unmöglich machte, die tatsächlichen Kosten mit den erwarteten abzugleichen.

Version 0.92.0 behebt dies, indem für alle Runs außerhalb von `serve` auf OpenRouters öffentlichen Preisindex umgestellt wird. Der Agent ruft jetzt Live-Preise ab, sodass die Abrechnungen widerspiegeln, was der Provider tatsächlich berechnet. Exakte Model-Slugs erhalten ihre eigenen Tarife statt eines unscharfen Matchings. Strikte Calls führen das bei der Zulassung verwendete Angebot bis zur Abrechnung mit, was eine klare, nachvollziehbare Linie von der Anfrage bis zu den Kosten schafft. Der `gpt-oss-20b`-Katalogeintrag wurde ebenfalls an die aktuelle Preisgestaltung angepasst. Wenn Sie Nicht-`serve`-Runs bisher gemieden haben, weil die Zahlen nicht stimmten, ist dieser Grund jetzt ausgeräumt.

## Planung wird zur Wahlmöglichkeit

Bisher war der Planer immer an. Jede Kanban-Lane, jeder API-Run, jeder Workflow-Solve-Schritt nutzte den Planer, ohne Möglichkeit, ihn abzuschalten. Das zwang Planungs-Overhead für Aufgaben auf, die ihn nicht brauchten – einfache, deterministische Schritte, bei denen der zusätzliche LLM-Aufruf Latenz und Kosten verursachte, ohne das Ergebnis zu verbessern.

Der Planer ist jetzt konfigurierbar. Sie können `use_planner` für einzelne Kanban-Lanes, API-Runs oder Workflow-Solve-Schritte setzen. Der Standardwert bleibt `true`, sodass bestehende Workflows ihr Verhalten nicht ändern. Aber wenn Sie wissen, dass ein Schritt nicht von der Planung profitiert, können Sie ihn auf `false` setzen und den Overhead überspringen. Das ist eine direkte Antwort auf Builder, die feinere Kontrolle über die Agent-Ausführung wünschten, ohne ihre Workflows umstrukturieren zu müssen.

## Einstellungen, die man tatsächlich findet

Das Einstellungs-Panel der Desktop-App hatte eine Suchleiste, die die Modell-nach-Rolle-Routing-Tabelle nicht durchsuchte. In dieser Tabelle weist man Modelle Rollen wie `default`, `vision` oder `long-context` zu. Wenn man sich nicht erinnern konnte, in welchem Menü sie sich befand, musste man sich durch jeden Abschnitt klicken. Jetzt indiziert die Suchleiste die Routing-Tabelle, sodass die Eingabe eines Modellnamens oder einer Rolle sie sofort anzeigt.

Zwei weitere Desktop-Korrekturen sind in diesem Release enthalten. Die Routing-Tabelle und die Abrechnungskopie werden jetzt korrekt in brasilianischem Portugiesisch gelesen – ein länderspezifischer Bug, bei dem Beschriftungen auf Englisch zurückfielen. Neue Konversationen und reine Antwort-Runden zeigen zudem klarere Statusindikatoren, sodass man weiß, ob der Agent denkt, streamt oder auf Eingaben wartet.

## Was im Labor steckt

Mehrere Experimente sind in diesem Release gelandet, alle opt-in und standardmäßig deaktiviert. Die Memory-Extraktion erhielt eine explizite Extraktionsmodell-Option und einen deterministischen Vorfilter, aber der Benchmark war nicht schlüssig, sodass die 6.000-Zeichen-Grenze und das globale Modell die Standards bleiben. Cron-Modell-Stufen wurden an synthetischen Jobs getestet – die günstigere Stufe war bei sieben von acht vollständig korrekt –, aber Produktionsjobs wurden nicht gemessen, sodass die Standardwerte unverändert sind. Die Experimente zur schlanken Design-Verfeinerung und Prompt-Proportionalität bleiben ebenfalls standardmäßig deaktiviert.

Diese Experimente stehen Ihnen zum Testen zur Verfügung, aber sie ändern nicht das Standardverhalten von Chimera Agent.

## Bezug des Release

Upgrade mit `pip install --upgrade chimera-agent==0.92.0`. Desktop-Installer sind unsigniert und können beim ersten Start eine Warnung anzeigen; die App verifiziert Signaturen bei Updater-Bundles. Vollständige Release Notes finden Sie unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
