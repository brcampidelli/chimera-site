---
title: "Chimera Agent 0.92.0: Cost Receipts, Planner Control und Desktop-Feinschliff"
date: 2026-12-13
category: update
summary: "Klarere Kostenbelege, konfigurierbarer Planner und eine Desktop-Einstellungssuche kommen mit 0.92.0, zusammen mit optionalen Experimenten für Memory Extraction und Cron-Modellstufen."
version: "0.92.0"
---

## Was sich für Agent-Builder ändert

Das Cost-Tracking war verrauscht. Läufe außerhalb von `serve` zogen Raten aus OpenRouters öffentlichem Preisindex, aber das Mapping war unscharf. Ein Modell-Slug, der leicht vom Katalogeintrag abwich, konnte auf eine generische Rate zurückfallen und Builder mit Belegen zurücklassen, die nicht zur tatsächlich genutzten Rechenleistung passten. Version 0.92.0 zieht das an. Exakte Modell-Slugs bekommen jetzt ihre eigenen Raten. Wenn ein Lauf strikte Zulassung verwendet, behält der Beleg das bei der Zulassung akzeptierte Angebot – die Zahl, die du siehst, ist also die, die den Call bestimmt hat. Der `gpt-oss-20b`-Katalogeintrag wurde ebenfalls aktualisiert, um die aktuelle Preisgestaltung widerzuspiegeln. Wenn du Kosten prüfst oder an ein nachgelagertes System durchreichst, sind diese Belege jetzt direkt auf das von dir angeforderte Modell zurückverfolgbar.

Die Planner-Steuerung war bisher ein globaler Schalter. Man schaltete ihn für alles ein oder aus, was einen Trade-off erzwang: den Overhead des Planners bei einfachen Aufgaben in Kauf nehmen oder seine Struktur bei komplexen verlieren. Das `use_planner`-Flag ist jetzt auf Kanban-Lanes, API-Runs und Workflow-Solve-Steps verfügbar. Der Planner bleibt standardmäßig an, sodass sich bestehendes Verhalten nicht ändert. Du kannst ihn aber jetzt auf einer Lane deaktivieren, die deterministische Transformationen abwickelt, oder ihn auf einem bestimmten Solve-Step aktivieren, wo er standardmäßig aus war. Das verschiebt die Entscheidung von der Framework-Ebene auf die Workflow-Ebene, wo die Person, die den Agenten baut, die Aufgabe versteht.

Die Desktop-Einstellungssuche war unvollständig. Die Model-by-Role-Routing-Tabelle – wo du dem Planner, Coder und Reviewer unterschiedliche Modelle zuweist – tauchte nicht in den Suchergebnissen auf. Builder mussten durch das Einstellungsfeld scrollen, um sie zu finden. Diese Tabelle ist jetzt indiziert, sodass die Eingabe eines Modellnamens oder einer Rolle in die Suchleiste die Routing-Konfiguration anzeigt. Dasselbe Release behebt zwei länderspezifische Bugs: Routing-Labels und Belegkopien werden jetzt korrekt in brasilianischem Portugiesisch angezeigt, und Statusmeldungen für neue Konversationen und Nur-Antwort-Turns zeigen den tatsächlichen Zustand statt eines generischen Labels.

## Experimente, die opt-in bleiben

Drei Experimente sind in diesem Release gelandet, alle standardmäßig deaktiviert. Memory Extraction bekam einen Benchmark, der nicht schlüssig war – das 6.000-Zeichen-Limit und das globale Modell bleiben die Standards. Ein explizites Extraktionsmodell und ein deterministischer Vorfilter sind als Opt-in-Flags verfügbar, wenn du sie auf deinen eigenen Workloads testen willst. Cron-Modellstufen wurden auf synthetischen Jobs gebenchmarkt: die günstigere Stufe war bei sieben von acht vollständig korrekt. Der Benchmark maß keine Produktionsjobs, und die Standards sind unveränert, also must du dich aktiv entscheiden, um zu bewerten, ob die günstigere Stufe unter deinen Zeitplänen hält. Design-Verfeinerung und Prompt-Proportionalitäts-Experimente bleiben standardmäßig deaktiviert, ohne Verhaltensänderung, solange du sie nicht aktiverst.

## Was jetzt zu tun ist

Update mit `pip install chimera-agent==0.92.0`. Wenn du außerhalb von `serve` läufst, gleiche deine Kostenbelege mit den Modellen ab, die du tatsächlich aufrufst – das strengere Slug-Mapping könnte eine andere Rate anzeigen, als du bisher gesehen hast. Wenn du den Planner verwendest, überprüfe deine Kanban-Lanes und Solve-Steps auf Stelen, wo `use_planner: false` unnötigen Overhead entfernen würde. Desktop-Nutzer auf macOS oder Windows solten beachten, dass Instaler unsigniert sind und beim ersten Start möglicherweise eine Warnung anzeigen; die App verifziert Signaturn auf Updater-Bundles, sodass nachfolgende Updates geprüft werden. Volständige Release-Notes gibt es unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
