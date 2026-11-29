---
title: "Chimera Agent 0.92.0: trasparenza dei costi, planning configurabile e impostazioni più affilate"
date: 2026-11-29
category: update
summary: "Le run ora ottengono costi OpenRouter accurati, il planner è configurabile per lane o per run, e la ricerca nelle impostazioni Desktop trova la tabella di routing."
version: "0.92.0"
---

## Cosa cambia nel tracciamento dei costi

Prima della 0.92.0, i rendiconti dei costi al di fuori del comando `serve` si basavano sui dati di tariffa disponibili al momento. Questo significava che i rendiconti potevano essere mancanti, obsoleti o sbagliati, specialmente per slug di modello esatti che non corrispondevano a una voce generica del catalogo. Se eseguivi un agente con un fine-tune specifico, il rendiconto poteva mostrare la tariffa del modello base o niente del tutto. Le chiamate strict, che bloccano un preventivo al momento dell'ammissione, non avevano alcuna garanzia che il preventivo sopravvivesse fino al rendiconto finale.

Questo rilascio passa le run non-`serve` all'indice pubblico dei prezzi di OpenRouter. Gli slug di modello esatti ora ottengono le proprie tariffe direttamente da quell'indice. Quando una chiamata strict viene ammessa con un preventivo, il rendiconto conserva quel preventivo invece di ricalcolarlo. Anche la voce di catalogo `gpt-oss-20b` è stata aggiornata, così le sue tariffe riflettono i prezzi correnti. Il risultato è che il numero che vedi alla fine di una run corrisponde a ciò che il provider ha effettivamente addebitato, senza riconciliazioni manuali.

## Perché il planner è diventato configurabile

Il planner era sempre attivo. Per la maggior parte dei flussi di lavoro agent aveva senso: il planner decide quale tool chiamare dopo, e rimuoverlo lascerebbe l'agente senza un passo decisionale. Ma non tutte le run hanno bisogno di un planner. Una lane Kanban che esegue una singola azione deterministica, una chiamata API che conosce già la sua sequenza, o un passo solve di un workflow con un percorso hardcoded pagavano tutti la latenza e il costo in token di una fase di planning che non utilizzavano.

Ora `use_planner` è un'impostazione che puoi associare a lane Kanban, run API e passi solve dei workflow. Il default rimane attivo, quindi le configurazioni esistenti non si rompono. Quando sai che una lane o una run non deve decidere nulla, lo disattivi e salti l'overhead del planning. Il cambiamento è chirurgico: non rimuove il planner dal framework, ti permette solo di confinarlo alle parti del tuo agente che ne traggono realmente beneficio.

## Impostazioni Desktop che non si nascondono

La ricerca delle impostazioni nell'app Desktop prima non trovava la tabella di routing per ruolo. Potevi digitare il nome di un ruolo e non ottenere risultati, anche se la tabella di routing era proprio lì nel pannello delle impostazioni. Ora è risolto. La ricerca ora indicizza la tabella di routing, così puoi saltare direttamente al ruolo che devi riconfigurare.

Altre due correzioni Desktop arrivano con questo rilascio. Il routing e la copia dei rendiconti vengono letti correttamente in portoghese brasiliano: prima, alcune stringhe tornavano all'inglese o rompevano il layout. Le nuove conversazioni e i turni di sola risposta ora mostrano indicatori di stato più chiari, così sai se l'agente sta pensando, è in attesa di input o ha finito senza doverlo intuire da uno spinner.

## Cosa resta sperimentale

Diversi esperimenti sono stati condotti durante questo ciclo e rimangono opt-in. L'estrazione della memoria ha ricevuto un'opzione esplicita per il modello di estrazione e un pre-filtro deterministico, ma il benchmark non è stato conclusivo, quindi il limite di 6.000 caratteri e il modello globale restano come default. I tier di modelli Cron hanno testato un modello più economico su job sintetici (è stato completamente corretto in sette casi su otto), ma i job di produzione non sono stati misurati e i default sono invariati. Anche gli esperimenti di rifinitura lean Design e di proporzionalità dei prompt restano disattivati di default. Niente di tutto questo cambia il modo in cui il tuo agente viene eseguito a meno che tu non li abiliti esplicitamente.

## Cosa fare ora

Aggiorna con `pip install chimera-agent --upgrade` e controlla i tuoi rendiconti alla prossima run non-`serve`. Se hai lane Kanban o run API che non hanno bisogno di planning, aggiungi `use_planner: false` alla loro configurazione. Gli utenti Desktop dovrebbero aprire le impostazioni e cercare il nome di un ruolo per confermare che la tabella di routing appaia. Le note di rilascio complete sono su [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
