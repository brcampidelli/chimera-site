---
title: "Chimera Agent 0.92.0: Ricevute dei costi, controllo del planner e impostazioni ricercabili"
date: 2026-12-30
category: update
summary: "Le esecuzioni fuori da `serve` ora mostrano costi per modello accurati, il planner può essere disabilitato per lane o chiamata API, e la ricerca delle impostazioni Desktop trova la tabella di routing."
version: "0.92.0"
---

## Ciò che paghi è ciò che vedi

Il tracciamento dei costi per le esecuzioni fuori da `serve` era approssimativo. Il sistema recuperava le tariffe da una voce di catalogo generica, il che significava che diverse varianti di modello mostravano spesso costi identici e errati. Un modello 20B fine-tuned e la sua versione base riportavano lo stesso prezzo, anche quando i provider applicavano tariffe diverse. La ricevuta che vedevi dopo un'esecuzione non rifletteva ciò che il provider aveva effettivamente fatturato.

La versione 0.92.0 risolve questo problema passando all'indice dei prezzi pubblico di OpenRouter per tutte le esecuzioni non-`serve`. Quando usi uno slug esatto del modello, la ricevuta ora mostra la tariffa specifica di quel modello. Le chiamate strict vanno oltre: conservano il preventivo esatto utilizzato al momento dell'ammissione, così il numero sulla ricevuta corrisponde al numero che ha autorizzato la chiamata. Anche la voce di catalogo `gpt-oss-20b` è stata aggiornata per riflettere i prezzi correnti. Se stavi esportando le ricevute per fatturazione o analisi dei costi, i dati ora sono affidabili.

## Il planner non è più obbligatorio

Prima di questo rilascio, ogni lane Kanban, ogni esecuzione API e ogni passo di solve del workflow veniva eseguito con il planner abilitato. Non c'era modo di disattivarlo. Per pipeline deterministiche dove sai esattamente quale dovrebbe essere il passo successivo, il planner aggiungeva latenza e overhead di token senza alcun beneficio. Pagavi per una pianificazione di cui non avevi bisogno.

Ora puoi impostare `use_planner` su singole lane Kanban, configurazioni di esecuzione API e passi di solve del workflow. Il planner rimane attivo per impostazione predefinita, quindi le configurazioni esistenti continuano a funzionare invariate. Ma quando una lane esegue una sequenza fissa di chiamate a strumenti, o un passo di solve ha una singola azione nota, puoi disabilitare la pianificazione e saltare il passaggio di ragionamento extra. La modifica è per ambito: puoi mantenere il planner attivo per le lane esplorative e disattivarlo per quelle ripetitive, tutto all'interno dello stesso progetto.

## Impostazioni Desktop che puoi effettivamente trovare

La ricerca delle impostazioni nell'app Desktop in precedenza ignorava la tabella di routing per ruolo del modello. Potevi cercare "router" o "routing" e non ottenere risultati, anche se la tabella esisteva nel pannello delle impostazioni. L'unico modo per raggiungerla era scorrere manualmente ogni sezione delle impostazioni. Per chi gestisce più ruoli con assegnazioni di modelli diverse, questo trasformava un controllo rapido in una caccia.

La ricerca ora indicizza la tabella di routing. Digita il nome di un ruolo, uno slug di modello o "routing" e il pannello delle impostazioni ti porta direttamente alla tabella. Lo stesso aggiornamento risolve due problemi di localizzazione: le etichette di routing e la copia della ricevuta ora vengono lette correttamente in portoghese brasiliano invece di ripiegare su frammenti in inglese. Anche i nuovi indicatori di conversazione e i messaggi di stato del turno solo-risposta sono più chiari, così puoi capire a colpo d'occhio se un turno è in attesa, in streaming o completo.

## Cosa rimane sperimentale

Diversi esperimenti hanno ricevuto aggiornamenti ma rimangono opt-in con impostazioni predefinite invariate. Il benchmark di estrazione della memoria non è stato conclusivo, quindi il limite di 6.000 caratteri e il modello globale restano. Puoi optare per un modello di estrazione esplicito e un pre-filtro deterministico se vuoi testarli. L'esperimento sui livelli del modello cron ha mostrato piena correttezza su sette degli otto job sintetici, ma i job sintetici non sono carichi di lavoro di produzione, e le impostazioni predefinite non cambiano. Anche gli esperimenti di raffinamento snello del Design e di proporzionalità dei prompt rimangono disattivati per impostazione predefinita.

## Ottieni il rilascio

Aggiorna con `pip install chimera-agent --upgrade` e imposta `use_planner` sulle lane o le esecuzioni API dove vuoi saltare la pianificazione. I programmi di installazione Desktop non sono firmati e potrebbero chiedere conferma al primo avvio; l'app verifica le firme sui bundle di aggiornamento. Note complete su [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
