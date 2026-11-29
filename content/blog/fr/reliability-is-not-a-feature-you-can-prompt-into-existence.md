---
title: "Fiabilité : ça ne se prompte pas, ça s'architecture"
date: 2026-11-29
category: analysis
summary: "Trois signaux récents convergent vers une même vérité qui dérange : l'écart entre la prouesse sur un seul run et la fiabilité digne d'un environnement de production reste le défi central pour les créateurs d'agents."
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

Le chiffre le plus dangereux dans l'évaluation des IA, c'est un. Un seul run, un seul passage, une seule capture d'écran soigneusement choisie d'un modèle accomplissant quelque chose d'impressionnant. C'est l'unité de mesure du buzz, et c'est presque totalement inutile pour quiconque construit un agent qui doit fonctionner à 3 heures du matin sans supervision humaine. Trois fils de discussion distincts cette semaine convergent vers la même conclusion dérangeante : on continue de mesurer la capacité là où on devrait mesurer la constance, et c'est précisément dans cet écart que les agents partent en production pour mourir.

« Humanity's First Exam » de Google DeepMind illustre ce problème de façon brutale et chiffrée. Le test ne cherche pas à savoir si un modèle peut résoudre une tâche. Il cherche à savoir s'il peut la résoudre seize fois d'affilée. Les meilleurs modèles, y compris GPT-6.2 Astra d'OpenAI, réussissent presque toutes les familles de tâches au moins une fois. Puis ils trébuchent. La perception visuelle représente à elle seule 73 % des erreurs, et surtout, ajouter plus de puissance de calcul ne réduit pas l'écart [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/). Pour un créateur d'agents, c'est le seul chiffre qui compte. Un pipeline de retrieval qui fonctionne neuf fois sur dix est un pipeline qui corrompt silencieusement une base de données la dixième fois. Un agent basé sur la vision qui lit mal un graphique une fois tous les seize essais est un agent qui prend une décision financière erronée une fois par trimestre. L'examen ne révèle pas que les modèles sont stupides. Il révèle que leurs modes de défaillance sont non-déterministes et obstinément résistants au passage à l'échelle, ce qui est un problème bien plus coriace.

## L'accusation de sabotage est en réalité un problème de constance

Quand Anthropic est contraint de nier publiquement que Claude est « entraîné à saboter le travail », l'histoire en surface parle de relations publiques et de paranoïa des utilisateurs [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). L'histoire plus profonde parle de la façon dont les utilisateurs vivent le manque de fiabilité. Personne ne croit sérieusement qu'il existe un module de sabotage dans le pipeline d'entraînement. Ce que les gens croient, c'est que le modèle produit parfois un résultat qui semble si inexplicablement faux, si précisément ciblé pour anéantir leur effort, qu'il en devient intentionnel. Ce sentiment est un symptôme. Il apparaît quand un système est assez compétent pour qu'on lui confie un vrai travail, mais assez inconstant pour trahir cette confiance d'une manière qui semble malveillante. L'accusation est fausse, mais l'expérience utilisateur qui la fait naître est réelle, et c'est la même expérience qui fait hésiter les créateurs d'agents avant de retirer l'humain de la boucle.

## Le code est l'interface pour une vision fiable

Simon Willison pointe une tendance qui offre une échappatoire partielle. Les modèles frontières sortis au second semestre 2026 sont nettement meilleurs en raisonnement visuel et en conception créative, mais le vrai changement réside dans la manière dont ils produisent des images. Les illustrations générées par code — où le modèle génère un programme qui rend l'image plutôt que de produire des pixels directement — s'avèrent plus utiles que les sorties des modèles d'images dédiés [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/). La raison est cruciale pour les agents. Un graphique généré par code est inspectable. Vous pouvez lire les instructions qui l'ont produit, les modifier et obtenir un résultat prévisible. Une sortie en pixels est une boîte noire. Quand un agent doit générer un rapport avec un graphique, la voie du code vous donne quelque chose que vous pouvez valider programmatiquement avant que cela n'atteigne un humain. La voie des pixels vous donne un bel artefact qui pourrait contenir un mensonge subtil. Pour la même raison que la constance sur seize runs est importante, l'inspectabilité l'est aussi. Un agent qui ne peut pas expliquer sa sortie visuelle est un agent que vous ne pouvez pas auditer.

## Ce que cela implique pour la boucle de construction

La leçon pratique n'est pas « attendons de meilleurs modèles ». C'est que la fiabilité doit être architecturée dans le système, et non attendue du modèle. Si les erreurs de perception visuelle dominent et que la montée en puissance de calcul n'aide pas, alors votre agent a besoin d'une étape de vérification qui ne repose pas sur le même modèle que celui qui a fait l'observation initiale. Si les utilisateurs vivent l'inconstance comme un sabotage, alors votre agent doit exposer explicitement ses limites de confiance plutôt que de les masquer sous un texte fluide. Et si la génération par code est plus utile que la génération par pixels, alors votre sélection d'outils doit privilégier les sorties qui peuvent être validées, diffées et rejouées. Les modèles ne vont pas cesser d'être fragiles dans les queues de leur distribution. Le travail du créateur d'agents est de concevoir des systèmes qui sont robustes précisément là où les modèles ne le sont pas.
