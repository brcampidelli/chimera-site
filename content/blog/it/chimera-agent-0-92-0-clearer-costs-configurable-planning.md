---
title: "Chimera Agent 0.92.0: costi più chiari, pianificazione configurabile"
date: 2026-12-22
category: update
summary: "Le ricevute dei costi ora usano i prezzi pubblici, il planner si può impostare per lane o per run, e la ricerca delle impostazioni Desktop trova il routing dei modelli."
version: "0.92.0"
---

## Ricevute dei costi che puoi davvero riconciliare

Prima della 0.92.0, le run fuori da `serve` potevano generare ricevute che non corrispondevano al prezzo atteso. Il framework aveva una sua visione dei costi dei modelli e, quando uno slug non veniva riconosciuto, la ricevuta ripiegava su un valore generico. Questo rendeva difficile spiegare il costo di una run a te stesso o a chi revisiona una fattura.

Questa release cambia l'origine dei numeri. Le run fuori da `serve` ora usano l'indice pubblico dei prezzi di OpenRouter. Gli slug esatti dei modelli ottengono le loro tariffe specifiche invece di ereditare un fallback. Le chiamate strict mantengono il preventivo accettato in fase di ammissione, quindi la ricevuta riflette il prezzo effettivamente concordato per la run. Anche la voce di catalogo `gpt-oss-20b` è stata aggiornata.

L'effetto pratico è più sottile: quando guardi una ricevuta, la riga del modello e quella della tariffa ora provengono dalla stessa fonte. Se stavi mantenendo una tabella prezzi locale o modificando le ricevute a posteriori, questo ti toglie quel passaggio per i percorsi coperti.

## Controllo del planner dove si definisce il lavoro

Il planner in precedenza era un comportamento globale. Non potevi dire "questa lane pianifica, questa no" senza cambiare l'intera configurazione. Questo costringeva a scegliere tra overhead di pianificazione ovunque o da nessuna parte.

Con la 0.92.0, `use_planner` è un'impostazione sulle lane Kanban, sulle run API e sugli step di solve dei workflow. Il planner rimane attivo di default, quindi il comportamento esistente non cambia. Ma ora puoi disattivarlo per una lane che esegue una sequenza fissa di tool call, o attivarlo per una singola run API dove il task trae vantaggio da un piano prima dell'esecuzione.

Questo è importante perché la pianificazione non è gratis. Aggiunge un passaggio prima che l'agente agisca. Per lavori deterministici, quel passaggio è puro overhead. Per lavori aperti, può fare la differenza tra una run focalizzata e una che divaga. Poterlo impostare per lane o per run significa che la decisione vive accanto al lavoro, non in un file di configurazione globale.

## Impostazioni Desktop più facili da trovare

La ricerca delle impostazioni ora trova la tabella di routing dei modelli per ruolo. Quella tabella esisteva già, ma se non ne conoscevi il nome esatto, la ricerca non la mostrava. Ora sì.

Ci sono anche correzioni per chi legge in portoghese brasiliano. Il routing e il testo delle ricevute ora sono corretti in quella lingua. Le nuove conversazioni e i turni di sola risposta mostrano uno stato più chiaro, così l'app Desktop non ti lascia più nel dubbio se un turno è ancora in esecuzione o è finito.

## Cosa fare ora

Aggiorna alla 0.92.0 e verifica due cose. Primo, esegui un task fuori da `serve` e guarda la ricevuta. Conferma che lo slug del modello e la tariffa corrispondano a quanto ti aspetti dall'indice pubblico dei prezzi. Secondo, apri una lane o una run API dove la pianificazione non è necessaria e imposta `use_planner` a false. Se il comportamento è lo stesso e la run è più veloce, lascialo disattivato.

Note di rilascio complete: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
