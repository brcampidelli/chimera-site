---
title: "Chimera Agent 0.92.0: Abrechnungskontrolle, Planner-Steuerung und durchsuchbare Einstellungen"
date: 2026-12-23
category: update
summary: "Runs außerhalb von serve zeigen jetzt präzise OpenRouter-Kosten an, der Planner lässt sich pro Run ein- und ausschalten, und die Desktop-Einstellungssuche findet die Routing-Tabelle."
version: "0.92.0"
---

## Was du bezahlst, siehst du auch

Die Kostenerfassung für Runs außerhalb von `serve` war auf eine bestimmte Weise fehlerhaft: Sie stützte sich auf einen veralteten internen Katalog. Wenn du einen Model-Slug verwendet hast, den OpenRouter zu einem anderen Tarif abrechnet als den generischen Eintrag, war die Abrechnung falsch. Ohne Abgleich mit dem Provider-Dashboard konntest du den Zahlen nicht trauen. Diese Reibung machte kostenbewusste Entwicklung unnötig umständlich.

Version 0.92.0 stellt für diese Runs auf den öffentlichen Preisindex von OpenRouter um. Übergibst du einen exakten Model-Slug, verwendet die Abrechnung den tatsächlichen Tarif dieses Modells. Bei einem strikten Aufruf behält die Abrechnung das zum Zeitpunkt der Annahme gültige Angebot bei – sodass die angezeigte Zahl mit der übereinstimmt, anhand derer über die Ausführung entschieden wurde. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert und spiegelt nun die aktuellen Preise wider.

Das ist relevant, weil Agent-Entwickler ständig außerhalb von `serve` an Prompts und Modellauswahlen feilen. Präzises Kosten-Feedback zu erhalten, ohne das Terminal zu verlassen, entfernt einen Schritt aus der Schleife. Du führst aus, siehst die echten Kosten, passt an. Kein Dashboard-Tab nötig.

## Planner-Steuerung genau dort, wo du sie brauchst

Vor diesem Release war der Planner ein globaler Schalter. Man schaltete ihn für alles ein oder aus. Das erzeugte ein Spannungsfeld: Manche Workflows profitieren von der Planung, andere leiden darunter, wenn der Planner Latenz und Token-Overhead für eine Aufgabe hinzufügt, die keine Zerlegung braucht. Man musste sich für einen Modus entscheiden und mit dem Kompromiss leben.

Jetzt ist `use_planner` eine Einstellung pro Kontext. Du kannst sie auf einer Kanban-Lane setzen, in einem API-Run übergeben oder in einem Workflow-Lösungsschritt konfigurieren. Der Planner bleibt standardmäßig aktiv, sodass sich bestehendes Verhalten nur ändert, wenn du dich explizit dagegen entscheidest. Der Unterschied ist, dass du das gezielt tun kannst. Eine Lane, die einfache Klassifikationsaufgaben bearbeitet, kann die Planung überspringen, während die benachbarte Lane für mehrstufige Recherchen sie beibehält. API-Runs, die ein einzelnes Tool mit einer klaren Anweisung aufrufen, können den Overhead deaktivieren. Workflow-Schritte, die bereits zerlegt sind, bezahlen nicht erneut für die Zerlegung.

Das ist eine Steuerungsmöglichkeit, kein Leistungsversprechen. Der Planner macht weiterhin, was er gemacht hat. Du entscheidest nur, wo er läuft.

## Desktop-Einstellungen, die du finden kannst

Die Einstellungssuche in der Desktop-App hat bisher die Modell-nach-Rolle-Routing-Tabelle übersehen. Wenn du „Routing" oder einen Rollennamen ins Suchfeld eingegeben hast, bekamst du nichts. Du musstest wissen, wo die Tabelle sich befindet, und manuell dorthin navigieren. Das ist behoben. Die Suche indexiert jetzt die Routing-Tabelle, sodass du zu ihr genauso springen kannst wie zu jeder anderen Einstellung.

Zwei Lokalisierungskorrekturen wurden gleich mit ausgeliefert. Die Routing-Tabelle und die Abrechnungstexte werden jetzt auf brasilianischem Portugiesisch korrekt dargestellt. Neue Konversationen und reine Antwort-Runden zeigen zudem klarere Statusindikatoren, sodass du nicht raten musst, ob der Agent denkt oder festhängt.

## Was jetzt zu tun ist

Upgrade mit `pip install chimera-agent --upgrade` und prüfe deine Version mit `chimera --version`. Wenn du die Desktop-Version nutzt, lade den aktuellen Installer von der Releases-Seite herunter. Die Installer sind unsigniert und können beim ersten Start eine Warnung auslösen; danach verifiziert die App Signaturen bei Updater-Paketen.

Vollständige Release Notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
