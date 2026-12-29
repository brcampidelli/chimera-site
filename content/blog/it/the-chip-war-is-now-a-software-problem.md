---
title: "La guerra dei chip ora è un problema software"
date: 2026-12-29
category: analysis
summary: "I controlli all'esportazione sui macchinari per la produzione di chip rivelano che il vero collo di bottiglia per gli agenti IA non è la dimensione dei modelli, ma il substrato fisico, e questo cambia il modo in cui progettiamo il software."
sources:
  - headline: "Por que as máquinas da ASML são tão disputadas na corrida da IA"
    url: https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/
    outlet: "Exame"
    published: 2026-12-28
  - headline: "Trump refuses to sign tougher AI export control bill — but will let it become law"
    url: https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act
    outlet: "The Verge"
    published: 2026-12-28
  - headline: "Trump warns tighter US chip export controls could trigger World War III and a Taiwan attack"
    url: https://the-decoder.com/trump-warns-tighter-us-chip-export-controls-could-trigger-world-war-iii-and-a-taiwan-attack/
    outlet: "The Decoder"
    published: 2026-12-28
dropped: "44 matérias examinadas de 395 reunidas, 3 lidas para este texto. Descartadas: publicado há 127h (2), publicado há 154h (2), publicado há 106h (1), publicado há 126h (1), publicado há 150h (1), publicado há 174h (1)"
---

Il vincolo più importante per il tuo prossimo agente non è un punteggio benchmark o una finestra di contesto. È uno specchio. Nello specifico, gli specchi ultrapiatti e multistrato all'interno di una macchina litografica ASML che modellano la luce ultravioletta estrema per stampare transistor larghi pochi atomi [[1]](https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/). Quando l'ingranaggio politico attorno all'export di chip si inceppa, come è appena successo, la lezione per chi costruisce non riguarda la geopolitica. Riguarda il tetto fisico invalicabile dell'hardware che il nostro software dà per scontato continuerà a scalare.

Il presidente Trump si è rifiutato di firmare l'Export Controls Modernization Act, una legge pensata per limitare l'accesso della Cina ai chip IA avanzati, definendola "fuorviante" [[2]](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act). È andato oltre, avvertendo che controlli più rigidi potrebbero innescare un conflitto per Taiwan e spingere Pechino verso l'autosufficienza nella produzione di chip [[3]](https://the-decoder.com/trump-warns-tighter-us-chip-export-controls-could-trigger-world-war-iii-and-a-taiwan-attack/). La legge probabilmente diventerà effettiva senza la sua firma. La notizia immediata è una spaccatura nella politica statunitense. La notizia che resterà è che gli strumenti che producono la logica di ultima generazione – quella che addestra i modelli di frontiera – sono ora un collo di bottiglia riconosciuto, e quel collo di bottiglia viene gestito in modo attivo e caotico.

## Il substrato non è un dato di fatto

Per anni, lo sviluppo di agenti ha trattato la capacità di calcolo come una risorsa elastica, anche se costosa. Sceglievi un modello, ottimizzavi i prompt, al massimo facevi fine-tuning. L'assunto era che l'hardware dell'anno successivo sarebbe stato più denso, più veloce, più economico. Ora quell'assunto ha un asterisco. Le macchine che producono quell'hardware sono fatte da un'unica azienda, usando un processo che richiede un livello di precisione quasi assurdo nel vuoto [[1]](https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/). I controlli all'esportazione non limitano solo chi può comprare i chip finiti; colpiscono gli strumenti per realizzarli. Questo significa che la fornitura di calcolo per inferenza all'avanguardia non è solo una variabile di mercato – è una variabile geopolitica, soggetta a interruzioni improvvise e non tecniche.

## Progettare per un substrato frammentato

Se la pipeline hardware è fragile, la risposta pratica per chi costruisce è trattare l'eterogeneità di calcolo come un vincolo di progettazione di primo livello, non come un ripiego. Un'architettura ad agenti che presuppone un unico, enorme modello in esecuzione su un unico, enorme cluster sta scommettendo su una catena di approvvigionamento visibilmente sotto stress. L'alternativa è progettare sistemi che possano ragionare attraverso modelli multipli e più piccoli, potenzialmente in esecuzione su diverse generazioni di hardware provenienti da diverse fonderie. Non è un downgrade; è una disciplina ingegneristica diversa. Significa investire in logica di orchestrazione che possa suddividere i compiti, valutare gli output di modelli più deboli e fondere i risultati. Significa trasformare la valutazione e la governance dei modelli – sapere esattamente cosa ogni componente può e non può fare – da un optional a un requisito fondamentale. Se non puoi garantire l'accesso a un super-modello monolitico, hai bisogno di una federazione di modelli verificabili e specializzati.

Ciò che resta concreto è questo: il processo fisico di stampa dei transistor è ora un input visibile e volatile per la progettazione software. Chi costruisce e ispeziona la catena di dipendenze del proprio agente fino allo specchio farà scelte diverse da chi si ferma all'endpoint API. I primi costruiranno sistemi che si degradano con grazia, funzionano su hardware eterogeneo e non danno per scontato che il chip di domani arrivi in tempo. I secondi si stupiranno quando non sarà così.
