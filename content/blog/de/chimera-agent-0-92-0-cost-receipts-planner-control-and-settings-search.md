---
title: "Chimera Agent 0.92.0: Kostenbelege, Planer-Steuerung und Einstellungssuche"
date: 2026-12-02
category: update
summary: "Runs außerhalb von serve zeigen jetzt akkurate Kosten pro Modell, der Planer ist für Lanes und API-Runs konfigurierbar, und die Desktop-Einstellungssuche findet die Routing-Tabelle."
version: "0.92.0"
---

## Was du zahlst, siehst du auch

Die Kostenerfassung für Runs außerhalb von `serve` war auf subtile Weise fehlerhaft. Das System nutzte einen generischen Preis-Fallback, der das konkret aufgerufene Modell ignorierte. Wenn du einen Workflow mit einem festen Model-Slug ausgeführt hast, zeigte der Beleg oft einen Misch- oder Standardtarif statt der echten Kosten für genau dieses Modell. Für alle, die Ausgaben pro Task tracken oder Anbieter vergleichen, waren die Zahlen irreführend.

Version 0.92.0 behebt das, indem die Preise direkt aus dem öffentlichen Preisindex von OpenRouter gezogen werden. Wenn dein Run auf einen exakten Model-Slug abzielt, spiegelt der Beleg jetzt den Tarif für diesen Slug wider. Strict Calls – bei denen das Modell fest zugewiesen ist und nicht umgeleitet werden kann – behalten den zum Zeitpunkt der Zulassung gültigen Preis bei. Du bekommst einen Beleg, der den tatsächlichen Kosten deines Calls entspricht, nicht einer Näherung.

Der Katalogeintrag `gpt-oss-20b` hat ebenfalls eine Auffrischung erhalten. Falls du diesen Eintrag genutzt und veraltete Preise bemerkt hast, sollte der aktualisierte Index ihn nun an die aktuellen Tarife angleichen.

## Der Planer ist nicht mehr immer an

Vor diesem Release lief der Planer auf jeder Kanban-Lane, jedem per API eingereichten Run und jedem Workflow-Solve-Step. Es gab keine Möglichkeit, ihn abzuschalten. Für deterministische Pipelines oder einfache Chains, bei denen Planung nur Latenz hinzufügt, ohne das Ergebnis zu verbessern, war dieser erzwungene Overhead frustrierend. Man konnte nicht aussteigen.

Jetzt ist `use_planner` ein explizites Konfigurations-Flag. Setze es pro Lane in Kanban-Boards, übergib es in API-Run-Parametern oder schalte es für einzelne Solve-Steps innerhalb eines Workflows um. Der Standardwert bleibt `true`, sodass bestehende Setups sich weiterhin wie gewohnt verhalten. Aber wenn du eine Lane hast, die eine feste Sequenz von Tool-Calls ausführt, kannst du den Planer deaktivieren und den Reasoning-Pass komplett überspringen. Diese Änderung gibt dir die Kontrolle darüber, wo Reasoning-Zeit investiert wird, ohne die Abwärtskompatibilität zu brechen.

## Desktop-Einstellungen, die nichts verstecken

Zwei Verbesserungen der Lebensqualität sind für Desktop-Nutzer gelandet. Erstens indexiert die Einstellungssuche jetzt die Modell-nach-Rolle-Routing-Tabelle. Bisher wurden Routing-Einträge bei der Suche nach einem Modellnamen oder einer Rolle übersehen, sodass du durch die gesamte Liste scrollen musstest, um die Zuordnung zu finden, die du ändern wolltest. Die Suchleiste liefert jetzt Routing-Treffer, sodass du direkt zum Eintrag springen kannst.

Zweitens waren die Übersetzungen für Routing-Labels und Belegtexte ins brasilianische Portugiesisch fehlerhaft. Die Strings lasen sich wie maschinell übersetzte Fragmente, die die UI verwirrten. Sie lesen sich jetzt korrekt im Kontext. Neue Konversationsindikatoren und Answer-Only-Turn-Status werden ebenfalls mit klareren Labels angezeigt, wodurch die Mehrdeutigkeit beseitigt wird, ob ein Turn wartet, streamt oder abgeschlossen ist.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent==0.92.0`. Wenn du Workflows außerhalb von `serve` ausführst, prüfe deine Kostenbelege – sie sollten jetzt die Preise pro Modell aus dem OpenRouter-Index widerspiegeln. Falls du Kanban-Lanes oder API-Runs hast, die keine Planung benötigen, füge `use_planner: false` zu ihrer Konfiguration hinzu. Desktop-Nutzer unter macOS oder Windows sollten beachten, dass die Installer weiterhin unsigniert sind und beim ersten Start eine Warnung auslösen können; die App verifiziert Signaturen bei Updater-Bundles nach der Installation.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
