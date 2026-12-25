---
title: "Die Infrastruktur-Steuer wird fällig"
date: 2026-12-25
category: analysis
summary: "Zwei gleichzeitige Belastungen – Exportkontrollen für Chips und KI-Modelle, die das offene Web aushungern – werden Agenten-Entwickler dazu zwingen, Infrastruktur als architektonische Randbedingung erster Klasse zu behandeln, nicht als Hintergrundannahme."
sources:
  - headline: "Trump diz que sancionará lei que restringe venda de chips de IA à China"
    url: https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/
    outlet: "Exame"
    published: 2026-12-24
  - headline: "Meta employees knew AI answers might ‘drive traffic away from publishers’"
    url: https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes
    outlet: "The Verge"
    published: 2026-12-24
  - headline: "Chip crunch expected to worsen in 2027 as Trump warns of “large-scale trade war”"
    url: https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/
    outlet: "Ars Technica"
    published: 2026-12-23
dropped: "38 matérias examinadas de 384 reunidas, 3 lidas para este texto. Descartadas: publicado há 83h (2), publicado há 146h (2), publicado há 78h (1), publicado há 192h (1), publicado há 198h (1), publicado há 203h (1)"
---

Die Annahme, dass Rechenleistung immer billiger wird und das Web deine Agenten weiterhin mit frischen Daten versorgt, war eine stille Subvention für jedes KI-Projekt der letzten drei Jahre. Diese Subvention wird jetzt von zwei Seiten gleichzeitig zurückgezogen – und die Ersten, die es spüren, sind nicht die Modellanbieter, sondern die Entwickler, die diese Modelle in Systeme einbauen, die tatsächlich laufen müssen.

Ein Gesetz, das KI-Chip-Verkäufe nach China einschränkt, hat den Kongress einstimmig passiert und liegt nun zur Unterschrift auf dem Schreibtisch des Präsidenten [[1]](https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/). Parallel dazu berichtet Ars Technica, dass sich der Chipmangel voraussichtlich bis 2027 verschärfen wird, während die Regierung vor einem groß angelegten Handelskrieg warnt, der chinesische Exportbeschränkungen für Seltene Erden auslösen könnte [[3]](https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/). Keines von beidem ist eine ferne politische Abstraktion. Zusammen beschreiben sie eine Lieferkette, die genau in dem Moment enger und teurer wird, in dem Agentenarchitekturen mehr Rechenleistung verbrauchen.

## Die versteckten Kosten der Modellfusion

Das trifft überproportional alle, die Multi-Modell-Setups betreiben. Der Chimera-Ansatz – Outputs mehrerer Modelle fusionieren, bewerten, zwischen ihnen routen – tauscht bereits Latenz und Rechenleistung gegen Zuverlässigkeit. Dieser Trade ergibt Sinn, wenn Inferenzkosten gegen null tendieren. Wenn das physische Substrat dieser Inferenz in einem geopolitischen Schraubstock steckt, ändert sich die Rechnung. Man hört nicht auf, Modelle zu fusionieren, aber man kümmert sich deutlich mehr darum, welche Modelle man fusioniert, wie oft man sie aufruft und ob die eigene Evaluierungsschicht leichtgewichtig genug ist, um ihre Existenz zu rechtfertigen.

Was das strukturell statt zyklisch macht, ist der zweite Druck. Eine ungeschwärzte Gerichtsakte aus der Klage des Entrepreneur-Magazins gegen Meta zeigt, dass das Unternehmen wusste, dass seine KI-generierten Antworten Traffic von Publishern abziehen könnten [[2]](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes). Es geht hier nicht speziell um Meta. Es ist die Bestätigung dessen, was Agenten-Entwickler bereits spüren: Das offene Web wird zu einer weniger zuverlässigen Quelle für Ground Truth – nicht weil die Informationen schlechter werden, sondern weil der wirtschaftliche Anreiz, sie zu produzieren, kollabiert. Wenn dein Agent aus dem Web abruft, um Behauptungen zu verifizieren oder Kontext zu sammeln, schöpft er aus einem Brunnen, den die Industrie aktiv leerpumpt.

## Was zuerst bricht

Die Kombination ist spezifisch. Ein engeres Chipangebot erhöht die Kosten, große Modelle lokal oder in großem Maßstab zu betreiben. Ein ausdünnendes offenes Web erhöht die Kosten, sich auf Retrieval-Augmented Generation als billigen Ersatz für tieferes Reasoning zu verlassen. Die Agenten-Pipeline, die vor sechs Monaten noch sinnvoll aussah – ein Frontier-Modell aufrufen, auf ein kleineres zurückfallen, gegen Live-Suchergebnisse verifizieren – zeigt jetzt an jeder Stelle Stress.

Was zuerst bricht, ist die Evaluierungsschicht. Wenn Rechenleistung im Überfluss vorhanden und Webdaten frisch sind, kann man sich einen großzügigen Evaluator leisten, der Outputs gegenprüft, Quellen vergleicht und bei Fehlern umleitet. Wenn beide Ressourcen knapper werden, ist die Evaluierung das Erste, was Teams streichen, weil ihr Wert indirekt ist. Genau das ist die falsche Stelle zum Kürzen. Ein Agent mit degradierter Evaluierungsschicht in einer Umgebung, in der Modelle teurer und Webdaten weniger vertrauenswürdig sind, ist ein Agent, der still und häufig versagt.

## Was man jetzt bauen sollte

Die praktische Antwort ist nicht, Hardware zu horten oder sich vom Retrieval zurückzuziehen. Es geht darum, Evaluierung billiger und Quellenbezug explizit zu machen. Das bedeutet Evaluierungsmodelle, die klein genug sind, um ohne GPU zu laufen, spezifisch für die Aufgabe feingetunt statt von einem universellen Checkpoint ausgeliehen. Es bedeutet, Retrieval-Ergebnisse mit einem Verständnis für Veralterung zu cachen, sodass dein Agent nicht nur weiß, was er abgerufen hat, sondern auch, wann diese Quelle zuletzt gesehen wurde und ob sie noch existiert. Es bedeutet, die Entscheidung, ein externes Modell aufzurufen, als kostenverursachendes Ereignis zu behandeln, das geloggt, auditiert und minimiert wird – nicht weil dir jemand pro Token eine Rechnung stellt, sondern weil die Kapazität selbst nicht mehr garantiert ist.

Agenten-Entwickler haben zwei Jahre lang für Fähigkeiten optimiert. Die nächste Phase optimiert für Resilienz unter Einschränkungen. Die Werkzeuge, die das ermöglichen – leichtgewichtige Evaluatoren, quellenbewusstes Retrieval, Modell-Routing, das ein Rechenbudget respektiert – sind genau die Komponenten, die ein Framework bereitstellen muss, statt sie als Übung für den Nutzer zu hinterlassen.
