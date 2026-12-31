---
title: "Chimera Agent 0.92.0: trasparenza dei costi, controllo del planner e rifiniture desktop"
date: 2026-12-31
category: update
summary: "Le esecuzioni al di fuori di serve ora usano l'indice prezzi in tempo reale di OpenRouter per ricevute accurate, il planner è configurabile per ogni corsia e la ricerca delle impostazioni desktop trova la tabella di routing."
version: "0.92.0"
---

## Quello che paghi è quello che vedi

Le ricevute dei costi per le esecuzioni al di fuori di `serve` erano basate su un catalogo prezzi statico che si discostava dalla realtà. La voce di catalogo per `gpt-oss-20b` era obsoleta e gli slug esatti dei modelli — quelli che effettivamente passi — non avevano tariffe proprie. Se eseguivi una chiamata strict, la ricevuta mostrava il preventivo di ammissione, ma il calcolo sottostante usava quello che il catalogo aveva in quel momento. I numeri non corrispondevano e non potevi tracciarli.

La release 0.92.0 passa quelle esecuzioni all'indice prezzi pubblico di OpenRouter. L'indice è in tempo reale, quindi le ricevute riflettono le tariffe applicate al momento dell'esecuzione. Gli slug esatti dei modelli ora risolvono le proprie tariffe invece di ripiegare su una corrispondenza approssimativa. Le chiamate strict conservano il preventivo usato all'ammissione e la ricevuta stampa quel preventivo. Finalmente puoi riconciliare ciò che hai approvato con ciò che ti è stato addebitato. La voce `gpt-oss-20b` è stata aggiornata per corrispondere all'indice corrente. La modifica riguarda solo il percorso della ricevuta — non altera la selezione del modello o il routing.

## Planner dove ti serve

Prima di questa release, il planner era un interruttore globale. Lo attivavi per tutto o lo disattivavi per tutto. Questo imponeva un compromesso: accettare l'overhead del planner sulle corsie semplici per avere la sua struttura su quelle complesse, oppure eliminarlo del tutto e creare manualmente ogni passaggio. I passaggi di risoluzione dei workflow e le esecuzioni API non avevano alcun toggle — ereditavano il default del server.

Il flag `use_planner` è ora un'impostazione di prima classe su corsie Kanban, esecuzioni API e passaggi di risoluzione dei workflow. Ogni corsia può decidere indipendentemente. Il planner rimane attivo per default, quindi le corsie esistenti mantengono il loro comportamento. Le nuove corsie che crei possono disattivarlo senza influenzare le altre. Le esecuzioni API e i passaggi di risoluzione accettano il flag direttamente nella loro configurazione. Il flag è un booleano; non esiste una modalità planner parziale. Se lo imposti su `false`, l'agente procede senza una fase di pianificazione. Se lo ometti, si applica il default.

## Impostazioni desktop che puoi trovare

La ricerca delle impostazioni nell'app desktop in precedenza saltava la tabella di routing per ruolo dei modelli. Potevi cercare il nome di un modello e non ottenere risultati, anche se era assegnato a un ruolo nella schermata di routing. Questo ti costringeva a cliccare su ogni categoria di impostazioni per individuare l'assegnazione. L'indice di ricerca ora include la tabella di routing. Digita uno slug di modello e la ricerca restituisce la voce di routing.

Due correzioni di localizzazione sono incluse in questa release. La tabella di routing e il testo delle ricevute ora si leggono correttamente in portoghese brasiliano. Le build precedenti mostravano stringhe di fallback in inglese per quelle etichette. Anche le nuove conversazioni e i turni di sola risposta mostrano indicatori di stato più chiari, così puoi capire se un turno è ancora in streaming o è stato completato.

## Esperimenti: cosa è opt-in

Tre gruppi di esperimenti hanno ricevuto aggiornamenti e rimangono tutti disattivati per default. Il benchmark sull'estrazione della memoria non è stato conclusivo; il limite di 6.000 caratteri e il modello globale restano come default. Puoi attivare un modello di estrazione esplicito e un pre-filtro deterministico se vuoi testarli. L'esperimento sui livelli del modello cron ha mostrato che il livello più economico era completamente corretto su sette degli otto job sintetici, ma il benchmark non copriva carichi di lavoro di produzione. I default sono invariati. Gli esperimenti di rifinitura snella del Design e di proporzionalità dei prompt sono ancora disattivati per default e non sono stati promossi.

## Cosa fare ora

Aggiorna con `pip install chimera-agent==0.92.0`. Se esegui al di fuori di `serve`, la tua prossima ricevuta attingerà dall'indice prezzi in tempo reale — nessuna configurazione richiesta. Per impostare il planner per corsia, aggiungi `use_planner: false` alla definizione della corsia. Gli utenti desktop su macOS o Windows dovrebbero scaricare la nuova build; l'app verificherà la firma del bundle dell'updater al primo avvio. Le note di rilascio complete sono su [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
