---
title: "Chimera Agent 0.92.0: Ricevute dei costi, controllo del planner e ricerca nelle impostazioni"
date: 2026-12-18
category: update
summary: "Le ricevute ora usano l'indice prezzi pubblico di OpenRouter per tariffe accurate. Il planner può essere attivato o disattivato per singola lane o chiamata API, e la ricerca nelle impostazioni di Desktop trova la tabella di routing."
version: "0.92.0"
---

## Quello che paghi è quello che vedi

Il tracciamento dei costi era fuorviante. Le esecuzioni al di fuori di `serve` si basavano su un catalogo statico che si discostava dalle tariffe reali dei provider. Potevi eseguire un modello, controllare la ricevuta e ottenere un numero che non corrispondeva a quanto addebitato dal provider. La discrepanza era peggiore per gli slug esatti dei modelli: ricadevano su una tariffa generica o non mostravano nulla. Le chiamate strict avevano lo stesso problema: il preventivo mostrato all'ammissione spariva quando appariva la ricevuta, quindi non potevi verificare se l'esecuzione fosse rimasta entro il limite approvato.

La versione 0.92.0 risolve il problema prelevando le tariffe dall'indice prezzi pubblico di OpenRouter. Gli slug esatti dei modelli ora vengono risolti con le proprie tariffe invece di ereditare un default di famiglia. Le chiamate strict preservano il preventivo dall'ammissione fino alla ricevuta finale, così il numero che hai approvato è il numero che puoi verificare. Anche la voce di catalogo `gpt-oss-20b` è stata aggiornata per riflettere i prezzi correnti. Se esegui modelli al di fuori di `serve`, ora le tue ricevute riflettono quanto i provider addebitano realmente, non quanto ipotizzava il vecchio catalogo.

## Controllo del planner dove ti serve

Il planner era sempre attivo. Ogni lane Kanban, ogni esecuzione API, ogni passo di workflow solve lo usava, e non c'era modo di disattivarlo nei casi in cui la pianificazione aggiungeva latenza senza migliorare l'output. Non potevi saltare la pianificazione per una lane che gestiva compiti semplici e deterministici, né potevi disabilitarla per una chiamata API in cui avevi già fornito un piano di esecuzione dettagliato.

Ora `use_planner` è un flag configurabile. Impostalo su una lane Kanban per permettere a quella lane di funzionare senza una fase di pianificazione. Passalo in un'esecuzione API per saltare la pianificazione quando il tuo prompt specifica già ogni passo. Usalo in un passo di workflow solve quando il risolutore non ha bisogno di ripianificare ciò che il passo precedente ha già deciso. Il planner rimane attivo di default, quindi le configurazioni esistenti non cambiano comportamento. Lo disattivi solo dove ha senso.

## Impostazioni che puoi trovare

Le impostazioni di Desktop avevano una casella di ricerca che ignorava la tabella di routing per ruolo dei modelli. Potevi cercare il nome di un modello, non vedere risultati e supporre che la tabella di routing non esistesse, oppure scavare in ogni pannello delle impostazioni per trovarla. L'indice di ricerca ora include le voci di routing, quindi digitando il nome di un modello la tabella appare direttamente.

Sono stati corretti anche due bug di localizzazione. Le etichette di routing e il testo delle ricevute in portoghese brasiliano erano rotti: mostravano testo illeggibile o ricadevano sull'inglese. Ora vengono visualizzati correttamente. Anche le nuove conversazioni e i turni di sola risposta mostrano messaggi di stato più chiari, così sai se l'agente è in attesa di input, in elaborazione o ha finito.

## Esperimenti rimasti sperimentali

Diversi esperimenti sono stati rilasciati senza modifiche ai default. L'estrazione della memoria è stata sottoposta a benchmark e giudicata inconcludente; il limite di 6.000 caratteri e il modello globale rimangono. Un modello di estrazione esplicito e un pre-filtro deterministico sono disponibili come flag opzionali se vuoi testarli. Un tier di modelli cron più economico ha totalizzato sette su otto nei job sintetici, ma il benchmark non copriva carichi di lavoro in produzione, quindi i default restano invariati. Anche gli esperimenti di raffinamento del design e proporzionalità dei prompt rimangono disattivati di default.

## Cosa fare ora

Aggiorna con `pip install chimera-agent==0.92.0`. Se esegui modelli al di fuori di `serve`, controlla le tue ricevute: ora usano le tariffe live di OpenRouter. Se hai lane o esecuzioni API che non necessitano di pianificazione, aggiungi `use_planner: false` alla loro configurazione. Se usi Desktop, apri le impostazioni e cerca il nome di un modello per verificare che la tabella di routing appaia. Le note di rilascio complete sono su [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
