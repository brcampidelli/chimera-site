---
title: "Chimera Agent 0.92.0 : coûts exacts, planification configurable et paramètres plus précis"
date: 2026-12-26
category: update
summary: "Les reçus de coûts utilisent désormais les tarifs OpenRouter en temps réel, le planificateur est configurable à chaque exécution, et la recherche des paramètres Desktop trouve la table de routage."
version: "0.92.0"
---

## Ce que vous payez est ce que vous voyez

Le suivi des coûts avant la 0.92.0 avait un angle mort. Les exécutions en dehors de `serve` reposaient sur un catalogue statique qui s'écartait des tarifs réels des fournisseurs. Si vous utilisiez un slug de modèle exact absent du catalogue, ou si OpenRouter ajustait ses prix, le reçu affichait un chiffre obsolète. Impossible de faire confiance à la ligne de coût sans recouper avec le tableau de bord du fournisseur.

Cette version connecte directement les reçus de coûts à l'index public des prix d'OpenRouter. Quand une exécution spécifie un slug de modèle exact, le framework récupère le tarif en direct de ce modèle au lieu de se rabattre sur une correspondance approximative. Les appels d'admission stricts conservent désormais le devis reçu au moment de l'admission, de sorte que le reçu correspond à ce que le système s'est réellement engagé à dépenser. L'entrée du catalogue `gpt-oss-20b` a également été actualisée pour s'aligner sur les tarifs actuels.

Ce changement compte pour quiconque suit les coûts par exécution sur plusieurs modèles. Avant, vous voyiez un coût approximativement juste. Maintenant, c'est le montant que le fournisseur facturerait. Aucune configuration requise — la recherche se fait automatiquement pour les exécutions en dehors de `serve`.

## Le planificateur n'est plus toujours actif

Les versions précédentes traitaient le planificateur comme un interrupteur global. Vous l'activiez ou le désactiviez pour l'agent entier, et chaque lane, exécution API et étape de résolution de workflow héritait de ce réglage. Cela imposait un compromis : activer la planification et payer le surcoût en tokens sur des tâches simples qui n'en ont pas besoin, ou la désactiver et perdre le raisonnement structuré sur les tâches complexes.

La version 0.92.0 fait de `use_planner` une décision par invocation. Vous pouvez le définir sur des lanes Kanban individuelles, le passer en paramètre sur les exécutions API, ou l'activer sur des étapes spécifiques de résolution de workflow. La valeur par défaut reste activée, donc les agents existants se comportent à l'identique. Mais vous pouvez désormais désactiver la planification sur la lane qui ne fait que formater la sortie, tout en la gardant active sur la lane qui décompose les tâches de recherche multi-étapes.

C'est une réponse directe aux schémas d'utilisation où les agents mélangeaient du travail trivial et non trivial dans le même pipeline. Le surcoût de la planification sur une étape de formatage était du pur gaspillage. Maintenant, vous l'éliminez sans sacrifier la structure là où elle compte.

## Des paramètres Desktop que vous pouvez réellement trouver

La recherche de paramètres dans l'application Desktop passait auparavant à côté de la table de routage des modèles par rôle. Si vous vouliez changer quel modèle gère la synthèse ou la sélection d'outils, vous deviez savoir exactement où cette table se trouvait et y naviguer manuellement. La barre de recherche ne renvoyait rien pour « routing » ou « summarization model ».

La recherche indexe désormais la table de routage. Tapez un nom de rôle ou « routing » et le résultat apparaît. La même mise à jour corrige deux problèmes de localisation : les libellés de routage et le texte des reçus s'affichent maintenant correctement en portugais brésilien au lieu de retomber sur des fragments en anglais. Les indicateurs de nouvelle conversation et les statuts de tour en réponse seule s'affichent également avec des libellés plus clairs, supprimant l'ambiguïté sur le fait qu'un tour soit encore en cours de traitement ou en attente d'entrée.

## Ce qui reste expérimental

Plusieurs expérimentations ont reçu des mises à jour sans changer les valeurs par défaut. L'extraction de mémoire prend désormais en charge un modèle d'extraction explicite et un pré-filtre déterministe, tous deux optionnels. Le benchmark sur ces points n'était pas concluant, donc la limite de 6 000 caractères et le modèle global restent la norme. Les paliers de modèles Cron ont testé un modèle moins cher sur des tâches synthétiques — correct sur sept des huit — mais les charges de production n'ont pas été mesurées, donc les valeurs par défaut sont maintenues. Les expérimentations de raffinement lean Design et de proportionnalité des prompts restent également désactivées par défaut.

Elles sont disponibles pour les équipes qui veulent mener leurs propres évaluations. Activez-les, mesurez par rapport à vos charges de travail, et décidez. Rien n'a changé sous le capot sauf si vous optez explicitement pour ces options.

## Mise à niveau

Mettez à jour avec `pip install chimera-agent --upgrade` et redémarrez les agents en cours d'exécution. Les installateurs Desktop ne sont pas signés et peuvent demander une confirmation au premier lancement ; l'application vérifie automatiquement les signatures des bundles de mise à jour. Les notes de version complètes sont disponibles sur [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
