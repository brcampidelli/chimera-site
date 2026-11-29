---
title: "Affidabilità non è una feature che puoi evocare con un prompt"
date: 2026-11-29
category: analysis
summary: "Tre segnali recenti puntano alla stessa scomoda verità: il divario tra la brillantezza di una singola esecuzione e l'affidabilità da produzione resta la sfida decisiva per chi costruisce agenti."
sources:
  - headline: "Anthropic denies that Claude is ‘trained to sabotage work’"
    url: https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/
    outlet: "TechCrunch"
    published: 2026-11-28
  - headline: "Code-driven AI illustrations are more useful than images from dedicated image models"
    url: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
    outlet: "Simon Willison"
    published: 2026-11-28
  - headline: "Google Deepmind's \"Humanity's First Exam\" shows top AI models still fail simple everyday tasks under repeated runs"
    url: https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/
    outlet: "The Decoder"
    published: 2026-11-28
dropped: "397 matérias examinadas de 600 reunidas, 3 lidas para este texto. Descartadas: HTTP 429 (24), publicado há 19232h (4), fora da lista de fontes (latent.space) (4), publicado há 4428h (3), publicado há 7328h (2), publicado há 9816h (2)"
---

Il numero più pericoloso nei benchmark dell'AI è uno. Una singola esecuzione, un singolo passaggio, un singolo screenshot ben confezionato di un modello che fa qualcosa di impressionante. È l'unità di misura dell'hype, ed è quasi del tutto inutile per chiunque stia costruendo un agente che deve funzionare alle 3 del mattino senza supervisione umana. Tre filoni separati di questa settimana convergono sulla stessa scomoda intuizione: stiamo ancora misurando la capacità quando ciò che dobbiamo misurare è la consistenza, e la differenza tra queste due cose è il cimitero degli agenti.

"Humanity's First Exam" di Google DeepMind lo mette in termini numerici impietosi. Il test non riguarda se un modello può risolvere un compito. Riguarda se può risolverlo sedici volte di fila. I modelli di punta, incluso GPT-6.2 Astra di OpenAI, superano quasi ogni famiglia di compiti almeno una volta. Poi inciampano. La sola percezione visiva è responsabile del 73 percento degli errori e, cosa cruciale, aumentare la potenza di calcolo non colma il divario [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/). Per chi costruisce agenti, questo è l'unico numero che conta. Una pipeline di retrieval che funziona nove volte su dieci è una pipeline che silenziosamente corrompe un database alla decima. Un agente basato sulla visione che legge male un grafico una volta ogni sedici tentativi è un agente che prende una decisione finanziaria sbagliata una volta al trimestre. L'esame non rivela che i modelli sono stupidi. Rivela che le loro modalità di fallimento sono non deterministiche e ostinatamente resistenti allo scaling, il che è un problema molto più difficile.

## L'accusa di sabotaggio è in realtà un problema di consistenza

Quando Anthropic è costretta a negare pubblicamente che Claude sia "addestrato per sabotare il lavoro", la storia di superficie parla di PR aziendale e paranoia degli utenti [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). La storia più profonda parla di come gli utenti vivono l'inaffidabilità. Nessuno crede seriamente che ci sia un modulo di sabotaggio nella pipeline di addestramento. Ciò che le persone credono è che il modello a volte produca output che sembrano così inesplicabilmente sbagliati, così precisamente mirati a disfare il loro lavoro, da sembrare intenzionali. Quella sensazione è un sintomo. Emerge quando un sistema è abbastanza capace da essere affidato per lavoro reale ma abbastanza inconsistente da tradire quela fiducia in modi che paiono maliziosi. L'accusa è falsa, ma l'esperienza utente che la genera è reale, ed è la stessa esperienza che fa esitare i costruttori di agenti prima di rimuovere l'umano dal ciclo.

## Il codice è l'interfaccia per una visione affidabile

Simon Willison indica una tendenza che ofre una via d'uscita parziale. I modelli di frontiera rilasciati nella seconda metà del 2026 sono marcatamente migliori nel ragionamento visivo e nel design creativo, ma il vero cambiamento è in come producono immagini. Le ilustrazioni guidate dal codice — dove il modello genera un programa che renderiza l'imagine invece di produrre pixel diretamente — si rivelano più utili degli output di modelli di imagine dedicati [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/). Il motivo conta per gli agenti. Un grafico generato da codice è ispezionabile. Puoi legere le istruzioni che lo hanno prodoto, modificarle e ottenere un risultato prevedibile. Un output di pixel è una scatola nera. Quando un agente deve generare un report con un grafico, il percorsso del codice ti dà qualcosa che puoi validare programaticamente prima che arivi a un umano. Il percorsso dei pixel ti dà un artefato belissimo che potrebe contenere una bugia sotile. Per lo steso motivo per cui la consistenza su sedici esecuzioni conta, conta l'ispezionabilità. Un agente che non può spiegare il suo output visivo è un agente che non puoi verificare.

## Cosa significa per il ciclo di costruzione

L'insegnamento pratico non è "aspettare modelli miglori". È che l'affidabilità deve essere architetata nel sistema, non aspettata dal modello. Se gli erori di percezione visiva dominano e aumentare il calcolo non aiuta, alora il tuo agente ha bisognio di un paso di verifica che non si basi sullo steso modello che ha fato l'oservazione iniziale. Se gli utenti vivono l'inconsistenza come sabotaggio, alora il tuo agente deve esporre i suoi confini di fiducia esplicitamente invece di mascherarli con testo fluente. E se la generazione guidata dal codice è più utile dela generazione di pixel, alora la tua scelta degli strumenti dovrebbe favorire output che posono esere validati, confrontati e rieseguiti. I modelli non smeterano di esere fragili nile code dela loro distribuzione. Il compito del costruttore di agenti è progetare sistemi che sian robusti propio dove i modelli non lo sono.
