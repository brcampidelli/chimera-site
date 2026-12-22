---
title: "Lo stack agentico si sta spaccando, e la governance è la linea di demarcazione"
date: 2026-12-22
category: analysis
summary: "Tre storie in un solo giorno mettono a nudo un cambiamento strutturale: i modelli di frontiera stanno diventando meno accessibili, non di più, e chi costruisce agenti e vuole sopravvivere dovrà fare i conti con catene di fornitura frammentate e incentivi in conflitto."
sources:
  - headline: "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you"
    url: https://simonwillison.net/2026/Dec/21/claude-5-6/
    outlet: "Simon Willison"
    published: 2026-12-21
  - headline: "Nvidia scandal propels Congress to crack down on chip exports"
    url: https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia
    outlet: "The Verge"
    published: 2026-12-21
  - headline: "Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it"
    url: https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/
    outlet: "TechCrunch"
    published: 2026-12-21
dropped: "9 matérias examinadas de 312 reunidas, 3 lidas para este texto."
---

L'assunto che modelli sempre migliori arrivino con regolarità a chi li usa sta crollando. Non perché i lab abbiano smesso di rilasciare — Anthropic ha appena fatto uscire due nuovi modelli prima della pausa natalizia [[1]](https://simonwillison.net/2026/Dec/21/claude-5-6/) — ma perché le condizioni che circondano quei modelli si stanno restringendo per ragioni che non hanno nulla a che fare con la latenza delle API o il prezzo dei token. Il vero vincolo per gli agenti sta diventando politico, e ieri la cosa è diventata evidente in tre modi distinti.

Anthropic ha rilasciato Claude Sonnet 5.6 e Claude Opus 5.6, mantenendo i prezzi invariati rispetto ai predecessori [[1]](https://simonwillison.net/2026/Dec/21/claude-5-6/). In superficie, è un normale ciclo di aggiornamento. Ma il lancio cade in una settimana in cui il Congresso ha approvato tre leggi che limitano l'esportazione di chip avanzati verso paesi avversari [[2]](https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia), e il CEO di Microsoft ha pubblicato un saggio in cui accusa i lab di IA di fabbricare una crisi di cybersecurity per poi venderne la soluzione [[3]](https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/). Non sono storie separate. Sono la stessa storia: l'infrastruttura che produce i modelli di frontiera è contesa, e i lab che li forniscono sono accusati di lucrare sull'instabilità che loro stessi creano.

Per chiunque costruisca agenti, questo cambia l'equazione del procurement. Un nuovo modello non è più solo un artefatto tecnico da valutare su un benchmark. È un artefatto politico con una data di scadenza, un'impronta giurisdizionale e un insieme di dipendenze che possono essere troncate da una legge o da controlli all'esportazione. Quando le restrizioni sui chip si stringono, il prossimo modello potrebbe non arrivare con la stessa cadenza. Quando un lab viene accusato pubblicamente di monetizzare le vulnerabilità che i suoi stessi modelli introducono, l'affidabilità di quel modello come componente in un sistema governato diventa una questione aperta.

## Il vincolo sui chip è un vincolo sui modelli

Le leggi approvate dal Congresso colpiscono l'esportazione di chip verso avversari stranieri [[2]](https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia), ma l'effetto a valle è più ampio. I chip avanzati sono il substrato per i training run. Se i controlli all'esportazione riducono il pool totale di calcolo disponibile, i lab si trovano davanti a una scelta: dare priorità alla ricerca interna, ai clienti enterprise con contratti pluriennali, oppure rallentare il ciclo di rilascio. Nessuna di queste opzioni favorisce il builder indipendente che conta su un flusso costante di modelli via via migliori.

Le architetture agentiche che assumono un singolo provider o una singola famiglia di modelli sono fragili in queste condizioni. La risposta pratica è progettare da subito per la fungibilità del modello — non come fallback, ma come decisione architetturale di primo livello. Se il tuo agente ragiona bene solo con l'ultimo modello di un singolo lab, non stai costruendo un prodotto; stai detenendo una posizione nella catena di fornitura di qualcun altro.

## Quando il vendor è anche il vettore di minaccia

Il saggio di Satya Nadella va oltre la critica standard del settore. Sostiene che i lab di IA non si limitano a creare problemi di sicurezza per negligenza, ma incassano attivamente sulle crisi che loro stessi generano [[3]](https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/). Che si accetti o meno questa lettura, emerge una tensione di cui chi costruisce agenti deve tenere conto: l'entità che ti fornisce il modello può avere incentivi disallineati rispetto alla sicurezza e all'affidabilità dei sistemi che metti in produzione.

È qui che la governance smette di essere una casella di compliance e diventa una disciplina ingegneristica. Se non puoi fidarti degli incentivi di un fornitore di modelli, ti servono pipeline di valutazione indipendenti dalle dichiarazioni di sicurezza del fornitore stesso. Ti serve osservabilità sul comportamento del modello che non dipenda dalle dashboard del lab. E ti serve la capacità di scambiare modelli senza riscrivere la logica decisionale del tuo agente. Governance non significa scrivere policy; significa costruire sistemi che restano coerenti quando il terreno trema.

## Cosa sopravvive alla spaccatura

Lo stack agentico si sta dividendo in due strati. Lo strato inferiore — training ed erogazione dei modelli — si sta consolidando sotto la pressione di regolamentazione, scarsità di calcolo e scrutinio pubblico. Lo strato superiore — orchestrazione, uso di strumenti, memoria, valutazione — resta aperto e contendibile. I builder che prospereranno saranno quelli che tratteranno lo strato inferiore come inaffidabile e lo strato superiore come la propria competenza distintiva.

In concreto, questo significa tre cose. Primo, investire in harness di valutazione model-agnostic che producano segnale onesto indipendentemente da quale provider si nasconda dietro le API. Secondo, costruire logica agentica portabile tra famiglie di modelli, con template di prompt e definizioni di strumenti che degradano con grazia quando un modello cambia o scompare. Terzo, trattare la strumentazione di governance — audit trail, log delle decisioni, punti di enforcement delle policy — come parte del runtime dell'agente, non come un ripensamento appiccicato per vendere agli enterprise.

I modelli continueranno ad arrivare. Il rilascio di Anthropic lo dimostra [[1]](https://simonwillison.net/2026/Dec/21/claude-5-6/). Ma le condizioni in cui arrivano vengono riscritte dal Congresso [[2]](https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia) e messe in discussione dalle piattaforme che li ospitano [[3]](https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/). I builder di agenti che leggeranno quelle condizioni con chiarezza, e costruiranno di conseguenza, saranno quelli che continueranno a rilasciare quando la catena di fornitura si spezzerà.
