---
title: "Quando gli agenti decidono senza di noi, la supervisione diventa architettura"
date: 2026-12-20
category: analysis
summary: "Gli ultimi numeri sulla trasparenza degli agenti di OpenAI rivelano una verità scomoda per chi sviluppa: se non progetti l'osservabilità nel ciclo decisionale dell'agente fin dall'inizio, non la recupererai più."
sources:
  - headline: "OpenAI's AI agents took on more research decisions while humans lost track"
    url: https://the-decoder.com/openais-ai-agents-took-on-more-research-decisions-while-humans-lost-track/
    outlet: "The Decoder"
    published: 2026-12-19
  - headline: "Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters"
    url: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
    outlet: "Hugging Face"
    published: 2026-12-18
  - headline: "Pocket says it has sold 600K devices as it preps to launch an agent for work automation"
    url: https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/
    outlet: "TechCrunch"
    published: 2026-12-17
dropped: "40 matérias examinadas de 315 reunidas, 3 lidas para este texto. Descartadas: publicado há 72h (1), publicado há 86h (1), fora da lista de fontes (latent.space) (1), publicado há 127h (1), publicado há 240h (1), publicado há 245h (1)"
---

Il divario tra ciò che un agente decide e ciò che i suoi operatori umani possono ricostruire in seguito non è un problema di reportistica. È un vincolo progettuale che si solidifica nel momento in cui rilasci. Se la traccia decisionale non è integrata nel percorso di esecuzione dell'agente, nessuna dashboard aggiunta a posteriori potrà recuperarla. Quel divario ora è misurabile, e i numeri sono peggiori di quanto la maggior parte dei team creda.

OpenAI ha reso noto che il suo sistema Codex ha preso sedici volte più decisioni di progettazione della ricerca a novembre rispetto ad aprile. Nello stesso periodo, il sistema ha riportato poco meno della metà di quelle più rilevanti. Quando 94 ricercatori sono stati testati sulla loro capacità di rispondere a domande su quelle decisioni critiche, hanno azzeccato solo il 51 percento delle risposte [[1]](https://the-decoder.com/openais-ai-agents-took-on-more-research-decisions-while-humans-lost-track/). Non è un fallimento di diligenza. È ciò che accade quando il volume delle decisioni supera la strumentazione pensata per catturarle.

Per chiunque sviluppi sistemi ad agenti, l'implicazione è chiara: l'unità di governance è la decisione, non il task. Un agente che completa un flusso di lavoro correttamente ma non lascia una traccia verificabile del perché ha scelto un percorso piuttosto che un altro ha prodotto un risultato di cui non ti puoi fidare in produzione. La fiducia richiede riproducibilità, e la riproducibilità richiede che l'agente espliciti il suo ragionamento nei punti di decisione, non che si limiti a loggare l'output finale.

## Il log delle decisioni è un artefatto di prima classe

Trattare i log delle decisioni come un ripensamento è l'equivalente architetturale di costruire un database senza write-ahead logging sperando di non aver mai bisogno di un recovery. La scoperta di OpenAI mostra che anche team con molte risorse perdono il controllo quando la velocità decisionale aumenta. La soluzione non è più revisione umana. È far sì che la funzione decisionale dell'agente emetta record strutturati e interrogabili che includano il contesto, le alternative considerate e i criteri di selezione.

Questo ha un impatto diretto su come progetti i loop dell'agente. Ogni ramo in cui l'agente seleziona un tool, riscrive un prompt o sceglie una fonte dati è un punto di decisione che deve produrre un evento di log. Se aspetti che l'agente finisca la sua esecuzione per riassumere cosa è successo, hai già perso lo stato intermedio che spiega il risultato. La cifra del 51 percento di accuratezza del test di OpenAI è un avvertimento: la ricostruzione post-hoc da riassunti è poco meglio che tirare a indovinare.

## I confini linguistici sono anche confini decisionali

L'osservabilità non riguarda solo il loggare scelte esplicite. Copre anche le decisioni implicite incorporate nel modo in cui un agente interpreta le sue istruzioni. Il lavoro di NVIDIA sul riconoscimento vocale automatico dell'arabo con Nemotron 3.5 Transcribe dimostra che la lingua del prompt cambia il comportamento di trascrizione in modi misurabili [[2]](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts). Un agente che riceve un prompt in una lingua ma elabora contenuti in un'altra sta facendo una scelta invisibile su quale cornice linguistica applicare. Se quella scelta non viene portata in superficie, l'utente finale non ha modo di sapere perché certe parole sono state trascritte in quel modo.

Per chi sviluppa, questo significa che la lingua del prompt è un parametro che vale la pena loggare insieme a ogni chiamata di inferenza. Quando il tuo agente opera in più lingue, la lingua del prompt non è un metadato neutro. Fa parte della superficie decisionale e appartiene alla traccia di audit.

## Ciò che scala è ciò che strumenti

La traiettoria di Pocket offre un punto di riferimento concreto per ciò che accade quando l'infrastruttura ad agenti incontra un'adozione reale. L'azienda riporta 200 milioni di dollari di fatturato annualizzato, con il software che ora rappresenta dal 30 al 40 percento di quel totale, mentre si prepara a lanciare un agente per l'automazione del lavoro [[3]](https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/). Lo spostamento del mix di ricavi verso il software suggerisce che le capacità degli agenti stanno diventando il prodotto, non una funzionalità aggiunta sopra l'hardware.

Per i team che oggi sviluppano agenti, la lezione è che le scelte di strumentazione fatte all'inizio determinano cosa potrai far pagare in futuro. Se le decisioni del tuo agente sono opache, stai vendendo una scatola nera. Se sono verificabili, stai vendendo un sistema che può essere governato, debuggato e migliorato. La differenza si vede nei contratti enterprise, nelle revisioni di conformità e nei tassi di rinnovo.

Il consiglio pratico non è loggare di più. È decidere, prima di scrivere il loop dell'agente, quali decisioni contano e far sì che quelle decisioni emettano eventi strutturati. Ogni agente che costruirai affronterà prima o poi lo stesso test che i ricercatori di OpenAI hanno appena fallito. L'unica cosa che ti salverà è un'architettura che tratta l'osservabilità come una proprietà di runtime, non come un passo di post-processing.
