---
title: "Chimera Agent 0.92.0: Costi chiari, pianificazione configurabile e impostazioni più affilate"
date: 2026-12-05
category: update
summary: "Le esecuzioni esterne a serve ora usano l'indice prezzi pubblico di OpenRouter per ricevute più chiare, il planner è configurabile per lane o run, e la ricerca delle impostazioni su Desktop trova la tabella di routing."
version: "0.92.0"
---

## Cosa cambia nel tracciamento dei costi

Prima della 0.92.0, le run eseguite fuori dall'ambiente `serve` avevano un report dei costi opaco. Il sistema si basava su un catalogo statico che non rifletteva i prezzi reali, e gli slug esatti dei modelli non venivano abbinati alle loro tariffe specifiche. Quando una chiamata strict veniva ammessa, il preventivo usato in fase di ammissione veniva scartato dopo la run, quindi la ricevuta mostrava un costo generico che spesso non corrispondeva a quanto effettivamente prenotato. Anche la voce `gpt-oss-20b` nel catalogo era obsoleta, producendo stime errate per chiunque usasse quel modello.

Questo rilascio passa quelle run all'indice prezzi pubblico di OpenRouter. L'indice viene interrogato a runtime, quindi il costo sulla ricevuta riflette la tariffa in vigore al momento della chiamata. Gli slug esatti dei modelli ora ottengono le proprie tariffe invece di ricadere su una media di famiglia. Le chiamate strict conservano il preventivo usato in ammissione e lo stampano sulla ricevuta. La voce di catalogo `gpt-oss-20b` è stata aggiornata per corrispondere ai prezzi correnti. Il risultato è una ricevuta che puoi riconciliare senza dover fare un controllo incrociato con una pagina prezzi separata.

## Il planner non è più sempre attivo

Finora, il planner girava a ogni turno e non poteva essere disattivato. Andava bene per il lavoro esplorativo, ma aggiungeva latenza e costo in token a lane, run API e step di workflow solve dove un piano non era necessario o addirittura controproducente. Una lane che esegue un singolo passo deterministico non trae beneficio da una fase di pianificazione, e una run API che chiama un endpoint noto non guadagna nulla dal generare prima un piano.

La versione 0.92.0 aggiunge un flag `use_planner`. È accettato su lane Kanban, run API e step di workflow solve. Il planner rimane attivo di default, quindi le configurazioni esistenti non cambiano comportamento. Quando imposti `use_planner: false`, l'agente salta interamente la fase di pianificazione e procede con l'esecuzione. Questo elimina il sovraccarico di latenza e token della generazione del piano per le run che non ne hanno bisogno. La modifica è opt-in e ha scope per lane o run, quindi puoi tenere il planner attivo dove serve e disabilitarlo dove non serve.

## Impostazioni Desktop più facili da raggiungere

La ricerca delle impostazioni nell'app Desktop in precedenza non trovava la tabella di routing per ruolo dei modelli. Potevi cercare il nome di un modello e non ottenere risultati, anche se la tabella di routing conteneva una voce per quel modello. Questo rendeva difficile verificare o cambiare quale modello fosse assegnato a un ruolo senza navigare manualmente attraverso la gerarchia delle impostazioni.

La ricerca ora indicizza la tabella di routing. Digitare il nome di un modello o di un ruolo restituisce la voce di routing corrispondente. La tabella di routing e la copia della ricevuta vengono ora lette correttamente anche in portoghese brasiliano, correggendo un gap di localizzazione che produceva testo illeggibile in quella lingua. Le nuove conversazioni e i turni di sola risposta mostrano indicatori di stato più chiari, così puoi capire a colpo d'occhio se un turno sta ancora generando o è stato completato.

## Cosa fare ora

Aggiorna con il package manager che hai usato per installare Chimera Agent. Se sei su Desktop, scarica il nuovo installer dalla pagina delle release. Gli installer Desktop non sono firmati e potrebbero mostrare un avviso al primo avvio; l'app verifica le firme sui bundle di aggiornamento dopo l'installazione. Le note di rilascio complete sono su [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
