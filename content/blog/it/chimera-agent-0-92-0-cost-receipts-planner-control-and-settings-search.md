---
title: "Chimera Agent 0.92.0: ricevute dei costi, controllo del planner e ricerca nelle impostazioni"
date: 2026-12-29
category: update
summary: "Ricevute dei costi più chiare da OpenRouter, un planner configurabile, impostazioni Desktop ricercabili e diversi esperimenti opzionali arrivano nella 0.92.0."
version: "0.92.0"
---

## Ciò che paghi ora è ciò che vedi

Prima della 0.92.0, il tracciamento dei costi al di fuori di `serve` si basava su una mappa prezzi interna e statica che si discostava dalla realtà. Se usavi uno slug di modello specifico, specialmente un fine-tune o una variante meno comune, la ricevuta spesso mostrava una tariffa generica o non aggiornata. Questo rendeva l'attribuzione dei costi inaffidabile. Non potevi fidarti dei numeri senza fare un controllo incrociato con la pagina dei prezzi corrente del provider.

Questo rilascio passa le esecuzioni al di fuori di `serve` all'indice dei prezzi pubblico di OpenRouter. Quando il tuo agente chiama un modello, il sistema risolve lo slug esatto rispetto a quell'indice. Le chiamate strict ora conservano il preventivo catturato al momento dell'ammissione, così la ricevuta corrisponde a ciò che il provider ha effettivamente addebitato per quella richiesta. Anche la voce del catalogo `gpt-oss-20b` è stata aggiornata per riflettere i prezzi attuali.

Il cambiamento è automatico. Nessun flag di configurazione lo controlla. Se esegui agenti al di fuori di `serve` e controlli le ricevute, i numeri ora riflettono le tariffe in tempo reale del provider invece di una tabella di lookup obsoleta. La differenza è più visibile quando mescoli modelli o usi slug che in precedenza ricadevano su una tariffa predefinita.

## Il planner non è più sempre attivo

Finora, il planner veniva eseguito incondizionatamente. Ogni corsia Kanban, ogni esecuzione attivata via API, ogni passo di workflow solve lo attivava. Non c'era modo di disabilitarlo per compiti in cui la pianificazione aggiungeva latenza senza migliorare l'output. Pagavi il costo in token e tempo indipendentemente dal fatto che il compito beneficiasse di una scomposizione esplicita.

La versione 0.92.0 espone `use_planner` come un interruttore di configurazione. Impostalo su corsie Kanban, esecuzioni API o passi di workflow solve. Il valore predefinito rimane `true`, quindi il comportamento esistente non cambia a meno che tu non faccia opt-out. L'interruttore è più importante in due scenari: compiti semplici a passo singolo dove la pianificazione produce uno schema verboso ma inutile, e pipeline sensibili alla latenza dove il round-trip extra danneggia il throughput. Disattivalo in questi casi e l'agente procede direttamente all'esecuzione.

## Le impostazioni del Desktop sono ora ricercabili

Trovare la tabella di routing per ruolo del modello nel Desktop richiedeva precedentemente di cliccare attraverso pannelli annidati. La barra di ricerca delle impostazioni la ignorava. Se non conoscevi il percorso esatto, dovevi scorrere. Questo rilascio indicizza la tabella di routing in modo che appaia nei risultati di ricerca. La correzione sistema anche il routing e la copia delle ricevute in portoghese brasiliano, dove etichette troncate rendevano l'interfaccia fuorviante. Le nuove conversazioni e i turni di sola risposta ora mostrano un testo di stato più chiaro, rimuovendo l'ambiguità sul fatto che l'agente stia pensando o sia bloccato.

## Esperimenti che rimangono opt-in

Diversi esperimenti sono stati introdotti con i valori predefiniti invariati. L'estrazione della memoria ha ricevuto un'opzione esplicita per il modello di estrazione e un pre-filtro deterministico, entrambi opt-in. Il benchmark non è stato conclusivo, quindi il limite di 6.000 caratteri e il modello globale rimangono. I tier dei modelli cron sono stati testati su lavori sintetici—il tier più economico è stato completamente corretto su sette casi su otto—ma i carichi di lavoro in produzione non sono stati misurati, quindi i valori predefiniti restano. Anche gli esperimenti di raffinamento Lean Design e di proporzionalità dei prompt rimangono disattivati per impostazione predefinita.

Sono disponibili se vuoi testarli, ma nulla cambia automaticamente sotto i tuoi piedi.

## Cosa fare ora

Aggiorna con `pip install chimera-agent==0.92.0`. Se esegui agenti al di fuori di `serve`, controlla la tua prossima ricevuta—i numeri ora provengono dall'indice live di OpenRouter. Se hai pipeline sensibili alla latenza, verifica dove il planner non aggiunge valore e imposta `use_planner: false` su quei passaggi. Gli utenti Desktop su macOS o Windows dovrebbero notare che i programmi di installazione rimangono non firmati e potrebbero attivare un avviso al primo avvio; l'app verifica le firme sui bundle di aggiornamento successivamente.

Note di rilascio complete: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
