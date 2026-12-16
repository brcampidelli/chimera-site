---
title: "Chimera Agent 0.92.0: Kostenkontrolle und konfigurierbare Planung"
date: 2026-12-16
category: update
summary: "Kostenbelege nutzen jetzt Echtzeit-Preise, der Planer ist pro Task konfigurierbar und die Desktop-Einstellungssuche deckt Routing-Tabellen ab."
version: "0.92.0"
---

## Was du zahlst, siehst du auch

Die Kostenerfassung hatte einen blinden Fleck. Wenn ein Run außerhalb von `serve` stattfand, nutzte der Beleg eine veraltete, hartkodierte Preistabelle. Man konnte Tokens für ein Modell verbrauchen, dessen Preis sich geändert hatte, und der Beleg spiegelte das nicht wider. Die Zahl auf dem Bildschirm war geraten.

Version 0.92.0 behebt das, indem sie zur Laufzeit den öffentlichen Preisindex von OpenRouter abruft. Exakte Modell-Slugs erhalten ihre eigenen Raten, statt auf einen unscharfen Match oder einen Katalog-Durchschnitt zurückzufallen. Strikte Zulassungsprüfungen behalten jetzt das exakte Angebot, das bei Annahme des Runs galt, sodass der Beleg zur Entscheidung passt. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert, um falsche Kostenmeldungen für diese Familie zu unterbinden. Wenn du außerhalb von `serve` läufst, bedeutet der Beleg jetzt etwas.

## Der Planer ist kein globaler Schalter mehr

Vor diesem Release war der Planer eine binäre Einstellung. Man schaltete ihn für alles ein oder für alles aus. Das erzwang einen Kompromiss: Entweder man akzeptierte den Overhead bei einfachen Tasks, wo Planung Latenz hinzufügt, oder man verlor die Struktur bei komplexen Tasks, wo sie Abdriften verhindert.

Jetzt ist `use_planner` ein Parameter, den du dort setzt, wo die Arbeit passiert. Übergib ihn an eine Kanban-Lane, um nur der Spalte, die es braucht, strukturierte Ausführung zu geben. Übergib ihn an einen API-Run, um den Default für einen einzelnen Call zu überschreiben. Übergib ihn an einen Workflow-Solve-Step, um die Planungsgranularität zu steuern, ohne den Rest der Pipeline anzufassen. Der Default bleibt an, sodass bestehendes Verhalten sich nicht ändert. Der Unterschied ist: Du kannst ihn abschalten, wo er stört, und anlassen, wo er nützt.

## Desktop-Einstellungen, die du tatsächlich findest

Die Einstellungssuche hat früher die Modell-nach-Rolle-Routing-Tabelle übersprungen. Man konnte den Namen einer Rolle eintippen und bekam nichts, obwohl das Mapping einen Tab weiter existierte. Das ist behoben. Die Suche indexiert jetzt die Routing-Tabelle, sodass das Finden, welches Modell `coder` oder `reviewer` bedient, so funktioniert, wie es sollte.

Zwei Lokalisierungsfehler wurden ebenfalls bereinigt. Die Routing-Tabelle und die Belegtexte werden jetzt korrekt auf brasilianischem Portugiesisch angezeigt. Indikatoren für neue Konversationen und der Status "nur Antwort"-Turn waren in der UI mehrdeutig; sie zeigen jetzt klarere Zustände.

## Was experimentell blieb

Mehrere Experimente liefen, und die Ergebnisse rechtfertigten keine Änderung der Defaults. Der Benchmark zur Speicherextraktion war nicht schlüssig, daher bleiben das 6.000-Zeichen-Limit und das globale Modell. Du kannst explizit ein Extraktionsmodell und einen deterministischen Vorfilter aktivieren, wenn du sie selbst testen willst.

Das Cron-Modell-Tiers-Experiment testete ein günstigeres Modell für synthetische Jobs. Es war bei sieben von acht vollständig korrekt, aber synthetische Jobs sind keine Produktions-Workloads. Die Defaults bleiben unverändert. Die Experimente zur schlanken Design-Verfeinerung und zur Prompt-Proportionalität bleiben ebenfalls standardmäßig deaktiviert.

## Installation

Update mit `pip install chimera-agent --upgrade` oder pull das neueste Image. Desktop-Installer sind unsigniert und können beim ersten Start eine Warnung anzeigen; die App verifiziert Signaturen bei Updater-Paketen. Vollständige Notizen unter [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
