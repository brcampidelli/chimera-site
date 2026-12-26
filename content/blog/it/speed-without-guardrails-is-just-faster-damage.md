---
title: "Velocità senza guardrail è solo danno più rapido"
date: 2026-12-26
category: analysis
summary: "Tre storie in una settimana smascherano il vero collo di bottiglia nello sviluppo degli agenti: non la capacità dei modelli, ma il divario tra la velocità con cui deployamo e la lentezza con cui governiamo ciò che deployamo."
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

Il collo di bottiglia nello sviluppo degli agenti si è spostato. Non è più l'intelligenza del modello o la velocità di inferenza. È la distanza tra la velocità di deployment e la maturità della governance — e questo divario si sta allargando in modi che determineranno quali agenti sopravvivranno al contatto con il mondo reale.

Tre segnali della stessa settimana lo rendono concreto. I ricercatori lasciano i laboratori non perché il lavoro sia difficile, ma perché credono che il ritmo del progresso nelle capacità abbia superato le strutture pensate per contenerlo [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Nel frattempo, le autorità sudcoreane stanno indagando su un attacco informatico assistito da IA che ha esposto i dati personali di 860.000 viaggiatori [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). E alla Carnegie Mellon, un team ha appena rilasciato FlashCUA, un toolkit open-source che permette a modelli aperti di operare un computer in tempo reale — circa il doppio più veloce di Skydive di OpenAI, con Qwen4-35B-A3B che risponde in circa 100 millisecondi per passo su una singola GPU B300 [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/).

Nessuna di queste storie riguarda i limiti delle capacità. Riguardano la velocità e le sue conseguenze.

## Il segnale del pace-quitting

Il termine "pace-quitting" cattura qualcosa di specifico: ricercatori che si fanno da parte non perché si oppongono allo sviluppo dell'IA, ma perché credono che il tasso di progresso abbia reso impossibile un lavoro significativo sulla sicurezza [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Non è un'obiezione filosofica. È una diagnosi operativa. Quando le persone più vicine ai sistemi concludono che la supervisione non riesce a tenere il passo, il resto di noi dovrebbe trattarlo come un indicatore anticipatore, non come una nota a piè di pagina.

Per chi costruisce agenti, l'implicazione è chiara. Se i ricercatori che costruiscono i modelli di frontiera segnalano che la governance interna è insufficiente, allora fare affidamento solo sulle garanzie di sicurezza a livello di modello è una strategia fragile. Gli agenti che deployate oggi opereranno in ambienti contro cui quelle garanzie non sono mai state testate.

## La violazione che non era solo una violazione

L'indagine in Corea del Sud aggiunge dettagli. Un attacco assistito da IA ha compromesso i dati di 860.000 viaggiatori [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). I dettagli del metodo di attacco sono ancora sotto indagine, ma lo schema conta più delle specifiche. Gli attacchi assistiti da IA non sono una novità. Ciò che sta cambiando è l'asimmetria: gli attaccanti possono ora concatenare ricognizione, exploit ed esfiltrazione usando agenti che operano a velocità macchina. I difensori, al contrario, sono ancora in gran parte vincolati da flussi di approvazione a velocità umana e set di regole statici.

Questo non è un argomento contro il deployment degli agenti. È un argomento per deployare agenti con audit trail, logging a livello di passo e la capacità di mettere in pausa o rollbackare le azioni quando il comportamento devia dalle aspettative. Se il vostro framework per agenti non tratta questi come primitive di primo livello, state costruendo sulla sabbia.

## La velocità è un moltiplicatore, non una feature

FlashCUA è genuinamente interessante. Far operare modelli aperti su un computer in tempo reale — 100 millisecondi per passo — su una singola GPU è un risultato ingegneristico [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/). Rende anche più acuta la questione della governance. Quando la barriera per deployare agenti veloci e capaci di usare un computer scende a una singola GPU e un toolkit open-source, il numero di agenti che operano senza supervisione aumenterà. Non potrebbe aumentare. Aumenterà.

La velocità è un moltiplicatore. Moltiplica qualunque governance abbiate in atto. Se non ne avete, moltiplica il raggio del danno. Se avete tracciabilità a livello di passo, checkpoint human-in-the-loop e valutazione del modello che gira continuamente invece che una volta sola prima del deployment, la velocità diventa un vantaggio invece di una passività.

## Cosa resta per chi costruisce

Tre cose. Primo, trattate l'abbandono dei ricercatori come un segnale di rischio sistemico, non come un problema di personale. Quando il pace-quitting diventa un fenomeno con un nome, il divario di governance è reale [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Secondo, date per scontato che i vostri agenti saranno usati in modi che non avete previsto — anche da avversari — e costruite logging e punti di intervento di conseguenza [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Terzo, i guadagni di velocità open-source come FlashCUA sono vittorie infrastrutturali, ma vi avvantaggiano solo se il vostro tooling di valutazione e governance può reggere il ritmo [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/).

Gli agenti che dureranno non saranno i più veloci. Saranno quelli i cui costruttori hanno capito che la velocità senza guardrail è solo danno più rapido.
