---
title: "Geschwindigkeit ohne Leitplanken ist nur schnellerer Schaden"
date: 2026-12-26
category: analysis
summary: "Drei Geschichten aus einer Woche zeigen den wahren Engpass in der Agentenentwicklung: nicht die Modellfähigkeiten, sondern die Kluft zwischen der Geschwindigkeit, mit der wir deployen können, und der Langsamkeit, mit der wir governen, was wir deployen."
sources:
  - headline: "2026 was the year AI pace-quitting became a thing"
    url: https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/
    outlet: "TechCrunch"
    published: 2026-12-25
  - headline: "Coreia do Sul investiga uso de IA em ataque que expôs dados de 860 mil viajantes"
    url: https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/
    outlet: "InfoMoney"
    published: 2026-12-25
  - headline: "FlashCUA is a fast, open-source alternative to OpenAI's Skydive for computer use"
    url: https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/
    outlet: "The Decoder"
    published: 2026-12-25
dropped: "9 matérias examinadas de 333 reunidas, 3 lidas para este texto."
---

Der Engpass in der Agentenentwicklung hat sich verschoben. Es geht nicht mehr um Modellintelligenz oder Inferenzgeschwindigkeit. Es geht um die Distanz zwischen Deployment-Geschwindigkeit und Governance-Reife – und diese Kluft weitet sich auf eine Weise, die darüber entscheiden wird, welche Agenten den Kontakt mit der realen Welt überleben.

Drei Signale aus derselben Woche machen das konkret. Forscher verlassen Labs nicht, weil die Arbeit schwer ist, sondern weil sie glauben, dass das Tempo der Fähigkeitsentwicklung die Strukturen überholt hat, die sie eindämmen sollen [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Währenddessen untersuchen südkoreanische Behörden einen KI-gestützten Cyberangriff, der persönliche Daten von 860.000 Reisenden offengelegt hat [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Und an der Carnegie Mellon hat ein Team gerade FlashCUA veröffentlicht, ein Open-Source-Toolkit, das offene Modelle in Echtzeit einen Computer bedienen lässt – etwa doppelt so schnell wie OpenAIs Skydive, mit Qwen4-35B-A3B, das in etwa 100 Millisekunden pro Schritt auf einer einzelnen B300-GPU antwortet [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/).

Keine dieser Geschichten handelt von Fähigkeitsgrenzen. Sie handeln von Geschwindigkeit und ihren Konsequenzen.

## Das Pace-Quitting-Signal

Der Begriff "Pace-Quitting" beschreibt etwas Spezifisches: Forscher, die aussteigen, nicht weil sie gegen KI-Entwicklung sind, sondern weil sie glauben, dass die Fortschrittsrate sinnvolle Sicherheitsarbeit unmöglich gemacht hat [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Das ist kein philosophischer Einwand. Es ist eine operative Diagnose. Wenn die Leute, die den Systemen am nächsten stehen, zu dem Schluss kommen, dass die Aufsicht nicht mithalten kann, sollte der Rest von uns das als Frühindikator behandeln, nicht als Fußnote.

Für Agentenentwickler ist die Implikation klar. Wenn die Forscher, die Frontier-Modelle bauen, signalisieren, dass die interne Governance unzureichend ist, dann ist es eine brüchige Strategie, sich allein auf Sicherheitsgarantien auf Modellebene zu verlassen. Die Agenten, die Sie heute deployen, werden in Umgebungen operieren, gegen die diese Garantien nie getestet wurden.

## Der Breach, der nicht nur ein Breach war

Die Untersuchung in Südkorea fügt Textur hinzu. Ein KI-gestützter Angriff kompromittierte Daten von 860.000 Reisenden [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Die Details der Angriffsmethode werden noch untersucht, aber das Muster zählt mehr als die Einzelheiten. KI-gestützte Angriffe sind nicht neu. Was sich ändert, ist die Asymmetrie: Angreifer können jetzt Aufklärung, Ausnutzung und Exfiltration mit Agenten verketten, die mit Maschinengeschwindigkeit arbeiten. Verteidiger hingegen sind immer noch weitgehend durch menschlich-langsame Genehmigungs-Workflows und statische Regelsätze eingeschränkt.

Das ist kein Argument gegen Agenten-Deployment. Es ist ein Argument dafür, Agenten mit Audit-Trails, Schritt-für-Schritt-Logging und der Fähigkeit zu deployen, Aktionen zu pausieren oder zurückzurollen, wenn das Verhalten von der Erwartung abweicht. Wenn Ihr Agenten-Framework diese Dinge nicht als First-Class-Primitives behandelt, bauen Sie auf Sand.

## Geschwindigkeit ist ein Multiplikator, kein Feature

FlashCUA ist wirklich interessant. Offene Modelle dazu zu bringen, einen Computer in Echtzeit zu bedienen – 100 Millisekunden pro Schritt – auf einer einzelnen GPU, ist eine Ingenieursleistung [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/). Es verschärft auch die Governance-Frage. Wenn die Hürde, schnelle, fähige Computer-Use-Agenten zu deployen, auf eine einzelne GPU und ein Open-Source-Toolkit fällt, wird die Zahl der Agenten, die ohne Aufsicht operieren, zunehmen. Nicht könnte zunehmen. Wird zunehmen.

Geschwindigkeit ist ein Multiplikator. Sie multipliziert die Governance, die Sie eingerichtet haben. Wenn Sie keine haben, multipliziert sie den Schadensradius. Wenn Sie Schritt-für-Schritt-Nachverfolgbarkeit, Human-in-the-Loop-Checkpoints und Modellevaluierung haben, die kontinuierlich läuft statt einmal vor dem Deployment, wird Geschwindigkeit zum Vorteil statt zur Belastung.

## Was für Entwickler hängen bleibt

Drei Dinge. Erstens: Behandeln Sie die Abwanderung von Forschern als Signal für systemisches Risiko, nicht als Personalproblem. Wenn Pace-Quitting zu einem benannten Phänomen wird, ist die Governance-Lücke real [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Zweitens: Gehen Sie davon aus, dass Ihre Agenten auf Weisen genutzt werden, die Sie nicht vorhergesehen haben – auch von Gegnern – und bauen Sie Logging- und Eingriffspunkte entsprechend ein [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Drittens: Open-Source-Geschwindigkeitsgewinne wie FlashCUA sind Infrastruktur-Gewinne, aber sie nützen Ihnen nur, wenn Ihre Evaluierungs- und Governance-Tooling mit dem Tempo mithalten kann [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/).

Die Agenten, die bestehen bleiben, werden nicht die schnellsten sein. Es werden die sein, deren Entwickler verstanden haben, dass Geschwindigkeit ohne Leitplanken nur schnellerer Schaden ist.
