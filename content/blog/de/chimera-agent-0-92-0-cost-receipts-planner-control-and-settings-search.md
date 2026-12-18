---
title: "Chimera Agent 0.92.0: Kostenbelege, Planersteuerung und Einstellungssuche"
date: 2026-12-18
category: update
summary: "Kostenbelege nutzen jetzt den öffentlichen Preisindex von OpenRouter für akkurate Raten. Der Planer lässt sich pro Lane oder API-Run abschalten, und die Einstellungssuche in Desktop findet die Routing-Tabelle."
version: "0.92.0"
---

## Was du bezahlst, ist das, was du siehst

Die Kostenerfassung war irreführend. Läufe außerhalb von `serve` basierten auf einem statischen Katalog, der von den tatsächlichen Anbieterpreisen abwich. Man konnte ein Modell ausführen, den Beleg prüfen und eine Zahl sehen, die nicht mit dem übereinstimmte, was der Anbieter berechnete. Bei exakten Modell-Slugs war die Diskrepanz noch größer – sie fielen auf eine generische Rate zurück oder zeigten gar nichts an. Strikte Aufrufe hatten dasselbe Problem: Der bei der Zulassung angezeigte Kostenvoranschlag verschwand, sobald der Beleg erschien, sodass man nicht verifizieren konnte, ob der Lauf innerhalb des genehmigten Limits blieb.

Version 0.92.0 behebt dies, indem die Raten aus dem öffentlichen Preisindex von OpenRouter gezogen werden. Exakte Modell-Slugs werden nun mit ihren eigenen Raten aufgelöst, anstatt einen Familienstandard zu erben. Strikte Aufrufe bewahren den Kostenvoranschlag von der Zulassung bis zum endgültigen Beleg, sodass die genehmigte Zahl auch die ist, die du prüfen kannst. Der Katalogeintrag für `gpt-oss-20b` wurde ebenfalls aktualisiert, um die aktuellen Preise widerzuspiegeln. Wenn du Modelle außerhalb von `serve` ausführst, spiegeln deine Belege jetzt wider, was die Anbieter tatsächlich berechnen, und nicht, was der alte Katalog geschätzt hat.

## Planersteuerung genau dort, wo du sie brauchst

Der Planer war immer an. Jede Kanban-Lane, jeder API-Lauf, jeder Workflow-Solve-Schritt nutzte ihn, und es gab keine Möglichkeit, ihn für Fälle abzuschalten, in denen die Planung Latenz hinzufügte, ohne die Ausgabe zu verbessern. Man konnte die Planung nicht für eine Lane überspringen, die einfache, deterministische Aufgaben abarbeitet, noch konnte man sie für einen API-Aufruf deaktivieren, bei dem man bereits einen detaillierten Ausführungsplan mitgeliefert hat.

Jetzt ist `use_planner` ein konfigurierbares Flag. Setze es auf einer Kanban-Lane, damit diese Lane ohne Planungsphase läuft. Übergib es in einem API-Lauf, um die Planung zu überspringen, wenn dein Prompt bereits jeden Schritt vorgibt. Verwende es in einem Workflow-Solve-Schritt, wenn der Solver nicht neu planen muss, was der vorherige Schritt bereits entschieden hat. Der Planer bleibt standardmäßig aktiv, sodass bestehende Konfigurationen ihr Verhalten nicht ändern. Du deaktivierst ihn nur dort, wo es sinnvoll ist.

## Einstellungen, die du finden kannst

Die Desktop-Einstellungen hatten ein Suchfeld, das die Modell-nach-Rolle-Routing-Tabelle ignorierte. Man konnte nach einem Modellnamen suchen, keine Ergebnisse sehen und annehmen, dass die Routing-Tabelle nicht existiert – oder sich durch jedes Einstellungspanel graben, um sie zu finden. Der Suchindex umfasst jetzt Routing-Einträge, sodass die Eingabe eines Modellnamens die Tabelle direkt anzeigt.

Zwei Lokalisierungsfehler wurden ebenfalls behoben. Routing-Beschriftungen und Belegtexte in brasilianischem Portugiesisch waren defekt – sie zeigten verstümmelten Text oder fielen auf Englisch zurück. Sie werden jetzt korrekt dargestellt. Neue Konversationen und reine Antwort-Züge zeigen zudem klarere Statusmeldungen, sodass du weißt, ob der Agent auf Eingaben wartet, verarbeitet oder fertig ist.

## Experimente, die experimentell blieben

Mehrere Experimente wurden ohne Änderung der Standardeinstellungen ausgeliefert. Die Speicherextraktion wurde einem Benchmark unterzogen und als nicht schlüssig befunden; die 6.000-Zeichen-Grenze und das globale Modell bleiben bestehen. Ein explizites Extraktionsmodell und ein deterministischer Vorfilter sind als Opt-in-Flags verfügbar, wenn du sie testen möchtest. Eine günstigere Cron-Modell-Stufe erreichte sieben von acht Punkten bei synthetischen Jobs, aber der Benchmark deckte keine Produktions-Workloads ab, sodass die Standardeinstellungen unverändert sind. Experimente zur Designverfeinerung und Prompt-Proportionalität bleiben ebenfalls standardmäßig deaktiviert.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent==0.92.0`. Wenn du Modelle außerhalb von `serve` ausführst, prüfe deine Belege – sie nutzen jetzt Live-Raten von OpenRouter. Wenn du Lanes oder API-Läufe hast, die keine Planung benötigen, füge `use_planner: false` zu ihrer Konfiguration hinzu. Wenn du Desktop verwendest, öffne die Einstellungen und suche nach einem Modellnamen, um zu bestätigen, dass die Routing-Tabelle erscheint. Vollständige Release Notes gibt es unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
