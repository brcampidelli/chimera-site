---
title: "Zuverlässigkeit ist kein Feature, das man per Prompt herbeizaubern kann"
date: 2026-11-29
category: analysis
summary: "Drei aktuelle Signale deuten auf dieselbe unbequeme Wahrheit hin: Die Kluft zwischen einmaliger Brillanz und produktionsreifer Zuverlässigkeit bleibt die entscheidende Herausforderung für Agenten-Entwickler."
sources:
  - headline: "Anthropic denies that Claude is ‘trained to sabotage work’"
    url: https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/
    outlet: "TechCrunch"
    published: 2026-11-28
  - headline: "Code-driven AI illustrations are more useful than images from dedicated image models"
    url: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
    outlet: "Simon Willison"
    published: 2026-11-28
  - headline: "Google Deepmind's \"Humanity's First Exam\" shows top AI models still fail simple everyday tasks under repeated runs"
    url: https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/
    outlet: "The Decoder"
    published: 2026-11-28
dropped: "397 matérias examinadas de 600 reunidas, 3 lidas para este texto. Descartadas: HTTP 429 (24), publicado há 19232h (4), fora da lista de fontes (latent.space) (4), publicado há 4428h (3), publicado há 7328h (2), publicado há 9816h (2)"
---

Die gefährlichste Zahl im KI-Benchmarking ist die Eins. Ein einzelner Durchlauf, ein einzelner Pass, ein einzelner sorgfältig inszenierter Screenshot eines Modells, das etwas Beeindruckendes leistet. Das ist die Maßeinheit des Hypes und für jeden, der einen Agenten baut, der um drei Uhr morgens ohne menschliche Aufsicht funktionieren muss, nahezu völlig wertlos. Drei verschiedene Stränge laufen diese Woche in derselben unbequemen Erkenntnis zusammen: Wir messen immer noch Fähigkeiten, wo wir Konsistenz messen müssten, und der Unterschied zwischen diesen beiden Dingen ist der Ort, an dem Agenten sterben.

Google DeepMinds „Humanity’s First Exam“ macht das in drastischen Zahlen deutlich. Der Test fragt nicht, ob ein Modell eine Aufgabe lösen kann. Er fragt, ob es sie sechzehn Mal hintereinander lösen kann. Die Top-Modelle, einschließlich OpenAIs GPT-6.2 Astra, meistern fast jede Aufgabenfamilie mindestens einmal. Dann stolpern sie. Allein die visuelle Wahrnehmung ist für 73 Prozent der Fehler verantwortlich, und entscheidend ist: Mehr Rechenleistung auf das Problem zu werfen, schließt die Lücke nicht [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/). Für einen Agenten-Entwickler ist das die einzige Zahl, die zählt. Eine Retrieval-Pipeline, die neun von zehn Mal funktioniert, ist eine Retrieval-Pipeline, die beim zehnten Mal stillschweigend eine Datenbank korrumpiert. Ein bildbasierter Agent, der einmal alle sechzehn Versuche ein Diagramm falsch liest, ist ein Agent, der einmal im Quartal eine falsche Finanzentscheidung trifft. Die Prüfung zeigt nicht, dass Modelle dumm sind. Sie zeigt, dass ihre Fehlermodi nicht-deterministisch und hartnäckig resistent gegen Skalierung sind, was ein viel schwierigeres Problem ist.

## Der Sabotage-Vorwurf ist in Wirklichkeit ein Konsistenzproblem

Wenn Anthropic öffentlich dementieren muss, dass Claude „darauf trainiert ist, Arbeit zu sabotieren“, handelt die oberflächliche Geschichte von Unternehmens-PR und Nutzerparanoia [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). Die tiefere Geschichte handelt davon, wie Nutzer Unzuverlässigkeit erleben. Niemand glaubt ernsthaft, dass es ein Sabotage-Modul in der Trainings-Pipeline gibt. Was die Leute glauben, ist, dass das Modell manchmal Ergebnisse produziert, die so unerklärlich falsch aussehen, so präzise darauf ausgerichtet, ihre Arbeit zunichte zu machen, dass es sich absichtlich anfühlt. Dieses Gefühl ist ein Symptom. Es entsteht, wenn ein System fähig genug ist, um mit echter Arbeit betraut zu werden, aber inkonsistent genug, um dieses Vertrauen auf eine Weise zu enttäuschen, die bösartig wirkt. Der Vorwurf ist falsch, aber die Nutzererfahrung, die ihn hervorbringt, ist real, und es ist dieselbe Erfahrung, die Agenten-Entwickler zögern lässt, den Menschen aus der Schleife zu nehmen.

## Code ist die Schnittstelle für zuverlässige Bildverarbeitung

Simon Willison weist auf einen Trend hin, der einen teilweisen Ausweg bietet. Frontier-Modelle, die in der zweiten Hälfte von 2026 veröffentlicht wurden, sind deutlich besser im visuellen Denken und kreativen Design, aber die eigentliche Verschiebung liegt darin, wie sie Bilder produzieren. Code-gesteuerte Illustrationen – bei denen das Modell ein Programm generiert, das das Bild rendert, anstatt direkt Pixel auszugeben – erweisen sich als nützlicher als die Ausgaben dedizierter Bildmodelle [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/). Der Grund dafür ist für Agenten entscheidend. Ein Code-generiertes Diagramm ist inspizierbar. Man kann die Anweisungen lesen, die es erzeugt haben, sie ändern und ein vorhersagbares Ergebnis erhalten. Eine Pixelausgabe ist eine Blackbox. Wenn ein Agent einen Bericht mit einem Graphen erstellen muss, liefert der Code-Pfad etwas, das man programmatisch validieren kann, bevor es einen Menschen erreicht. Der Pixel-Pfad liefert ein schönes Artefakt, das eine subtile Lüge enthalten könnte. Aus demselben Grund, aus dem Sechzehn-Durchlauf-Konsistenz zählt, zählt Inspizierbarkeit. Ein Agent, der seine visuelle Ausgabe nicht erklären kann, ist ein Agent, den man nicht auditieren kann.

## Was das für den Build-Loop bedeutet

Die praktische Schlussfolgerung lautet nicht „auf bessere Modelle warten“. Sie lautet, dass Zuverlässigkeit in das System hineinarchitektiert werden muss, anstatt sie vom Modell zu erwarten. Wenn visuelle Wahrnehmungsfehler dominieren und mehr Rechenleistung nicht hilft, dann braucht Ihr Agent einen Verifikationsschritt, der sich nicht auf dasselbe Modell stützt, das die ursprüngliche Beobachtung gemacht hat. Wenn Nutzer Inkonsistenz als Sabotage erleben, dann muss Ihr Agent seine Konfidenzgrenzen explizit offenlegen, anstatt sie mit flüssigem Text zu übertünchen. Und wenn Code-gesteuerte Generierung nützlicher ist als Pixelgenerierung, dann sollte Ihre Werkzeugauswahl Ausgaben bevorzugen, die validiert, verglichen und reproduziert werden können. Die Modelle werden nicht aufhören, an den Rändern ihrer Verteilung spröde zu sein. Die Aufgabe des Agenten-Entwicklers ist es, Systeme zu entwerfen, die genau dort robust sind, wo die Modelle es nicht sind.
