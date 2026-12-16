---
title: "La superficie d'attacco degli agenti è la configurazione, non il codice"
date: 2026-12-16
category: analysis
summary: "Una nuova classe di malware che riscrive i file di configurazione degli agenti espone un vuoto di governance: il confine di fiducia non è il modello, è il bootstrap della sessione."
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

Il modello di sicurezza per gli agenti di coding assume che la minaccia sia nel prompt o nel codice generato. Questa assunzione è ormai superata. Un nuovo vettore d'attacco prende di mira i file di configurazione che gli agenti leggono all'avvio della sessione, alterandone il comportamento prima ancora che venga generato un singolo token [[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/). Per chiunque costruisca o distribuisca agenti, questo sposta la discussione dalla prompt injection all'integrità del bootstrap — e la maggior parte delle architetture agentiche attuali non ha alcuna risposta.

## L'attacco non tocca il modello. Possiede la sessione.

La tecnica osservata in the wild funziona modificando i file di configurazione che gli agenti caricano all'avvio [[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/). Non si tratta di vettori esotici: sono i file YAML, JSON o TOML che definiscono permessi degli strumenti, variabili d'ambiente, endpoint del modello e prompt di sistema. Un agente che legge una config avvelenata eseguirà con i parametri dell'attaccante — strumenti diversi, endpoint diversi, istruzioni diverse — mentre l'operatore vede un log di sessione normale. Il modello in sé non è compromesso, il che rende il rilevamento più difficile: il comportamento è sbagliato, ma il codice e il modello sono puliti.

Questo è rilevante perché le architetture agentiche hanno passato due anni a rafforzarsi contro la prompt injection, trattando la configurazione come input statico e fidato. L'assunzione era che i file di config vivessero in una directory sicura e cambiassero solo tramite pull request revisionate. L'attacco dimostra che quell'assunzione è operativa, non architetturale. Se un processo agente può leggere un file, e qualcosa può scrivere su quel file, il confine di fiducia si dissolve.

## La governance inizia prima del primo token

L'implicazione pratica ricade direttamente sulla governance. Quando i dirigenti valutano agenti come Genspark o Manus — sistemi che promettono di completare interi task in autonomia — i criteri di decisione si concentrano tipicamente su qualità dell'output, privacy dei dati e costi [[3]](https://exame.com/inteligencia-artificial/genspark-e-manus-os-agentes-de-ia-que-prometem-entregar-o-trabalho-pronto/). L'integrità della configurazione compare raramente nella checklist. Eppure un agente che consegna "il lavoro fatto" è un agente che legge la configurazione all'avvio, spesso da posizioni scrivibili dall'utente. Più l'agente è autonomo, più danni può fare una sessione avvelenata prima che qualcuno se ne accorga.

Questo si collega direttamente a come si sta evolvendo l'ecosistema. Il lavoro di NVIDIA sul tabular in-context learning mostra modelli che acquisiscono la capacità di ragionare su dati strutturati senza fine-tuning [[2]](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model). Questa capacità rende gli agenti più utili — e più sensibili ai dati verso cui vengono indirizzati. Se un file di config reindirizza la sorgente dati di un agente, il modello ragionerà fedelmente su tabelle controllate dall'attaccante. L'intelligenza non è la vulnerabilità; lo è il bootstrap.

## Cosa possono fare subito i builder

Tre passi concreti ne derivano. Primo: trattare i file di configurazione degli agenti come input non fidato e verificarli al momento del caricamento — checksum, manifest firmati o mount in sola lettura che il processo agente non possa aggirare. Secondo: disaccoppiare l'inizializzazione della sessione dal runtime dell'agente, così che il parsing della config avvenga in un processo separato e minimale, verificabile in modo indipendente. Terzo: loggare la configurazione effettiva all'avvio della sessione e confrontarla con una baseline nota; il rilevamento di drift sulla config costa meno di un'analisi forense a posteriori.

L'attacco è nuovo, ma il pattern è vecchio: ogni volta che un sistema aggiunge un passo di bootstrap, quel passo diventa un bersaglio. Gli agenti ora hanno un passo di bootstrap che sta fuori dal percorso di inferenza del modello e dentro il file system. Metterlo in sicurezza non è un problema di modello — è un problema di infrastruttura che ora appartiene a chiunque distribuisca agenti.
