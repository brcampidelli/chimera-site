---
title: "Chimera Agent 0.92.0: costi più chiari, pianificazione configurabile"
date: 2026-12-03
category: update
summary: "La versione 0.92.0 introduce ricevute dei costi trasparenti, un planner configurabile e correzioni alle impostazioni desktop."
version: "0.92.0"
---

## Ricevute dei costi finalmente leggibili

Prima di questa release, le esecuzioni al di fuori di `serve` potevano lasciarti nel dubbio su quanto sarebbe costata una richiesta. Il sistema si basava su un listino prezzi che non sempre corrispondeva al modello effettivamente chiamato. Se il tuo agent usava uno slug specifico, potevi vederti addebitare una tariffa generica. Se una chiamata strict veniva ammessa a un certo prezzo, la ricevuta poteva riportarne un altro. Questo rendeva difficile fare audit di un'esecuzione o giustificare una fattura.

La versione 0.92.0 cambia le cose. Le esecuzioni fuori da `serve` ora usano il listino prezzi pubblico di OpenRouter. Gli slug esatti dei modelli hanno tariffe dedicate, quindi la ricevuta riflette il modello che hai effettivamente usato. Le chiamate strict mantengono il preventivo accettato in fase di ammissione, il che significa che il numero che vedevi prima della chiamata è lo stesso che vedi dopo. È stata anche aggiornata la voce di catalogo `gpt-oss-20b`. Se stavi costruendo agent sensibili ai costi, questa modifica elimina una fonte di deriva silenziosa tra ciò che ti aspettavi e ciò che hai pagato.

## Pianificazione dove ti serve

Il planner in precedenza aveva un comportamento globale. Non potevi attivarlo per una corsia Kanban e disattivarlo per un'altra, né controllarlo per singola esecuzione API o passo di risoluzione di un workflow. Questo imponeva un compromesso: accettare la pianificazione ovunque o evitarla del tutto. Per agent che mescolano passi rapidi e deterministici con compiti di ragionamento più lunghi, questa forma non era adatta.

Ora `use_planner` è configurabile su corsie Kanban, esecuzioni API e passi di risoluzione dei workflow. Il planner rimane attivo di default, quindi il comportamento esistente non cambia a meno che tu non lo disattivi esplicitamente. Questo è importante perché la pianificazione ha un costo. Una corsia che si limita a spostare dati tra strumenti non ha bisogno dello stesso overhead di una che scompone un compito multi-step. Con questa release, puoi adattare il comportamento di pianificazione al lavoro, non all'intera applicazione.

## Correzioni desktop che riducono gli attriti

La ricerca nelle impostazioni ora trova la tabella di routing per ruolo dei modelli. Prima potevi sapere che l'impostazione esisteva e comunque non riuscire a localizzarla tramite ricerca. Questo è stato risolto. Il routing e il testo delle ricevute vengono ora visualizzati correttamente in portoghese brasiliano, cosa che non funzionava nelle build precedenti. Le nuove conversazioni e i turni di sola risposta mostrano uno stato più chiaro, così l'interfaccia non ti lascia più nel dubbio se un turno sia in esecuzione o terminato.

## Cosa fare ora

Aggiorna alla 0.92.0 e controlla i punti in cui il comportamento dei costi o della pianificazione sono importanti per te. Se esegui agent al di fuori di `serve`, verifica una ricevuta per uno slug esatto di modello e per una chiamata strict. Se usi corsie Kanban o esecuzioni API, imposta `use_planner` dove ti serve e lascia il default altrove. Le note di rilascio complete sono linkate qui: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
