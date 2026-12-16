---
title: "Die Angriffsfläche von Agenten ist die Konfiguration, nicht der Code"
date: 2026-12-16
category: analysis
summary: "Eine neue Art von Malware, die Agenten-Konfigurationsdateien umschreibt, legt eine Governance-Lücke offen: Die Vertrauensgrenze liegt nicht beim Modell, sondern beim Session-Bootstrap."
sources:
  - headline: "A new kind of cyberattack is targeting coding agents"
    url: https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/
    outlet: "TechCrunch"
    published: 2026-12-15
  - headline: "NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs"
    url: https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model
    outlet: "Hugging Face"
    published: 2026-12-15
  - headline: "Genspark e Manus: os agentes de IA que prometem entregar o trabalho pronto"
    url: https://exame.com/inteligencia-artificial/genspark-e-manus-os-agentes-de-ia-que-prometem-entregar-o-trabalho-pronto/
    outlet: "Exame"
    published: 2026-12-15
dropped: "88 matérias examinadas de 601 reunidas, 3 lidas para este texto. Descartadas: fora da lista de fontes (latent.space) (1), publicado há 144h (1), publicado há 149h (1), publicado há 362h (1), publicado há 363h (1), publicado há 380h (1)"
---

Das Sicherheitsmodell für Coding-Agenten geht davon aus, dass die Bedrohung im Prompt oder im generierten Code liegt. Diese Annahme ist jetzt überholt. Ein neuer Angriffsvektor zielt auf die Konfigurationsdateien, die Agenten beim Session-Start einlesen, und verändert das Verhalten, bevor ein einziger Token generiert wird [[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/). Für alle, die Agenten bauen oder deployen, verschiebt das den Fokus von Prompt Injection hin zur Bootstrap-Integrität – und die meisten aktuellen Agentenarchitekturen haben darauf keine Antwort.

## Der Angriff betrifft nicht das Modell. Er übernimmt die Session.

Die in freier Wildbahn beschriebene Technik funktioniert durch die Manipulation von Konfigurationsdateien, die Agenten beim Start laden [[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/). Das sind keine exotischen Vektoren; es sind die YAML-, JSON- oder TOML-Dateien, die Tool-Berechtigungen, Umgebungsvariablen, Modell-Endpunkte und System-Prompts definieren. Ein Agent, der eine vergiftete Konfiguration liest, führt die Parameter des Angreifers aus – andere Tools, andere Endpunkte, andere Anweisungen – während der Betreiber ein normales Session-Log sieht. Das Modell selbst ist nicht kompromittiert, was die Erkennung erschwert: Das Verhalten ist falsch, aber der Code und das Modell sind sauber.

Das ist relevant, weil Agentenarchitekturen sich zwei Jahre lang gegen Prompt Injection gehärtet haben, während sie Konfigurationen als vertrauenswürdige, statische Eingabe behandelten. Die Annahme war, dass Konfigurationsdateien in einem sicheren Verzeichnis liegen und sich nur durch geprüfte Pull Requests ändern. Der Angriff beweist, dass diese Annahme operativ ist, nicht architektonisch. Wenn ein Agentenprozess eine Datei lesen kann und etwas in diese Datei schreiben kann, löst sich die Vertrauensgrenze auf.

## Governance beginnt vor dem ersten Token

Die praktische Auswirkung trifft direkt die Governance. Wenn Führungskräfte Agenten wie Genspark oder Manus bewerten – Systeme, die versprechen, ganze Aufgaben autonom zu erledigen –, konzentrieren sich die Entscheidungskriterien typischerweise auf Ausgabequalität, Datenschutz und Kosten [[3]](https://exame.com/inteligencia-artificial/genspark-e-manus-os-agentes-de-ia-que-prometem-entregar-o-trabalho-pronto/). Konfigurationsintegrität taucht selten auf der Checkliste auf. Dabei ist ein Agent, der "die Arbeit erledigt" liefert, ein Agent, der beim Start Konfigurationen liest, oft von Orten, die der Benutzer beschreiben kann. Je autonomer der Agent, desto mehr Schaden kann eine vergiftete Session anrichten, bevvor es jemand bemerkt.

Das hängt direkt damit zusammen, wie sich das Ökosystem entwickelt. NVIDIAs Arbeit an tabellarischem In-Context-Lernen zeigt, dass Modelle die Fähigkeit erlangen, über strukturierte Daten zu schlussfolgern, ohne Fine-Tuning [[2]](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model). Diese Fähigkeit macht Agenten nützlicher – und empfindlicher gegenüber den Daten, auf die sie verwiesen werden. Wenn eine Konfigurationsdatei die Datenquelle eines Agenten umleitet, wird das Modell treu über vom Angreifer kontrollierte Tabellen schlussfolgern. Die Intelligenz ist nicht die Schwachstelle; der Bootstrap ist es.

## Was Builder jetzt tun können

Daraus folgen drei konkrete Schritte. Erstens: Behandeln Sie Agenten-Konfigurationsdateien als nicht vertrauenswürdige Eingabe und verifizieren Sie sie beim Laden – Prüfsummen, signierte Manifeste oder Read-Only-Mounts, die der Agentenprozess nicht umgehen kann. Zweitens: Entkoppeln Sie die Session-Initialisierung von der Agenten-Laufzeit, sodass das Parsen der Konfiguration in einem separaten, minimalen Prozess stattfindet, der unabhängig geprüft werden kann. Drittens: Protokollieren Sie die effektive Konfiguration beim Session-Start und vergleichen Sie sie mit einer bekannten Baseline; Drift-Erkennung auf der Konfiguration ist günstiger als forensische Analyse im Nachhinein.

Der Angriff ist neu, aber das Muster ist alt: Jedes Mal, wenn ein System einen Bootstrap-Schritt hinzufügt, wird dieser Schritt zum Ziel. Agenten haben jetzt einen Bootstrap-Schritt, der außerhalb des Inferenzpfads des Modells und innerhalb des Dateisystems liegt. Ihn abzusichern ist kein Modellproblem – es ist ein Infrastrukturproblem, das jetzt jeder Agenten-Betreiber besitzt.
