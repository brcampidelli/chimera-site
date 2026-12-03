---
title: "Chimera Agent 0.92.0: Kosten klar ausgewiesen, Planung konfigurierbar"
date: 2026-12-03
category: update
summary: "Version 0.92.0 bringt transparente Kostenbelege, einen konfigurierbaren Planer und Korrekturen für die Desktop-Einstellungen."
version: "0.92.0"
---

## Kostenbelege, die man tatsächlich lesen kann

Vor diesem Release ließen Runs außerhalb von `serve` einen oft raten, was ein Request kosten würde. Das System nutzte einen Preisindex, der nicht immer zum aufgerufenen Modell passte. Wenn dein Agent einen bestimmten Model-Slug verwendete, bekamst du unter Umständen einen generischen Tarif angezeigt. Wurde ein strikter Call zu einem Preis zugelassen, konnte der Beleg hinterher einen anderen ausweisen. Das machte es schwer, einen Run nachzuvollziehen oder eine Rechnung zu erklären.

Version 0.92.0 ändert das. Runs außerhalb von `serve` nutzen jetzt den öffentlichen Preisindex von OpenRouter. Exakte Model-Slugs erhalten ihre eigenen Tarife, sodass der Beleg das tatsächlich verwendete Modell widerspiegelt. Strikte Calls behalten den bei Zulassung gültigen Kostenvoranschlag bei – das heißt, die Zahl, die du vor dem Call gesehen hast, ist dieselbe, die du danach siehst. Der Katalogeintrag `gpt-oss-20b` wurde ebenfalls aktualisiert. Wer kostenbewusste Agents baut, wird damit eine Quelle stiller Abweichungen zwischen Erwartung und tatsächlichen Kosten los.

## Planung genau dort, wo du sie brauchst

Der Planer war bisher ein globales Verhalten. Man konnte ihn nicht für eine Kanban-Lane einschalten und für eine andere ausschalten oder ihn pro API-Run oder Workflow-Solve-Step steuern. Das erzwang einen Kompromiss: entweder Planung überall akzeptieren oder ganz darauf verzichten. Für Agents, die schnelle, deterministische Schritte mit längeren Reasoning-Aufgaben mischen, war das die falsche Form.

Jetzt ist `use_planner` auf Kanban-Lanes, API-Runs und Workflow-Solve-Steps konfigurierbar. Der Planer bleibt standardmäßig aktiv, sodass sich bestehendes Verhalten nur ändert, wenn du explizit abwählst. Das ist wichtig, weil Planung Kosten verursacht. Eine Lane, die nur Daten zwischen Tools verschiebt, braucht nicht denselben Overhead wie eine Lane, die eine mehrschrittige Aufgabe zerlegt. Mit diesem Release kannst du das Planungsverhalten auf die Arbeit abstimmen, nicht auf die gesamte Anwendung.

## Desktop-Korrekturen, die Reibung reduzieren

Die Einstellungssuche findet jetzt die Routing-Tabelle für Model-by-Role. Bisher konnte man wissen, dass die Einstellung existiert, und sie über die Suche trotzdem nicht finden. Das ist behoben. Routing- und Belegtexte werden in brasilianischem Portugiesisch korrekt dargestellt, was in früheren Builds fehlerhaft war. Neue Konversationen und reine Antwort-Runden zeigen einen klareren Status, sodass die UI nicht länger im Unklaren lässt, ob ein Turn gerade läuft oder bereits abgeschlossen ist.

## Was jetzt zu tun ist

Aktualisiere auf 0.92.0 und prüfe die Stellen, an denen Kosten- oder Planungsverhalten für dich relevant sind. Wenn du Agents außerhalb von `serve` ausführst, sieh dir einen Beleg für einen exakten Model-Slug und einen strikten Call an. Wenn du Kanban-Lanes oder API-Runs verwendest, setze `use_planner` dort, wo du ihn brauchst, und belasse den Standard überall sonst. Die vollständigen Release Notes sind hier verlinkt: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
