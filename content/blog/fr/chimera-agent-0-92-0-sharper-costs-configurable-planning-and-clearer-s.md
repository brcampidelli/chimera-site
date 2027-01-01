---
title: "Chimera Agent 0.92.0 : coûts plus précis, planification configurable et paramètres plus clairs"
date: 2027-01-01
category: update
summary: "Les reçus de coûts utilisent désormais la tarification exacte des modèles, le planificateur peut être activé ou désactivé à chaque exécution, et la recherche des paramètres Desktop retrouve la table de routage."
version: "0.92.0"
---

Le suivi des coûts dans Chimera Agent en dehors de `serve` n'était pas fiable. Le système utilisait une recherche générique qui renvoyait souvent des tarifs approximatifs ou obsolètes, surtout pour les slugs de modèles exacts. Lorsqu'un appel strict était admis avec un devis précis, ce devis était jeté après l'admission, ce qui rendait impossible de vérifier ce qui vous avait réellement été facturé. L'entrée du catalogue `gpt-oss-20b` était également obsolète, donc toute exécution y faisant référence partait avec un prix erroné dès le départ.

La version 0.92.0 corrige cela en récupérant les tarifs directement depuis l'index de prix public d'OpenRouter. Les slugs de modèles exacts se résolvent maintenant vers leurs propres tarifs publiés au lieu de retomber sur une moyenne par famille. Les appels stricts conservent le devis utilisé à l'admission, donc le reçu correspond à la décision que le système a prise lorsqu'il a accepté le travail. L'entrée `gpt-oss-20b` a été mise à jour pour refléter la tarification actuelle. Si vous exécutez des agents en dehors de `serve` et que vous devez suivre les coûts par invocation, les chiffres que vous voyez sont maintenant les chiffres qui comptent.

## Le contrôle du planificateur arrive là où vous en avez besoin

Avant cette version, le planificateur était un interrupteur global. Vous l'activiez ou le désactiviez pour tout, et c'était la seule option. Cela imposait un compromis : garder le planificateur actif et payer son surcoût sur des tâches simples et déterministes, ou le désactiver et perdre sa structure sur des travaux complexes en plusieurs étapes. Il n'y avait aucun moyen d'adapter l'outil au travail.

Désormais, `use_planner` est un paramètre par exécution. Vous pouvez le définir sur une colonne Kanban, le passer à une exécution API ou l'inclure dans une étape de résolution de workflow. La valeur par défaut reste activée, donc les configurations existantes ne changent pas de comportement. Mais quand vous avez une colonne qui exécute une extraction simple ou une étape de résolution qui n'a pas besoin de décomposition, vous pouvez désactiver le planificateur pour ce contexte précis et économiser le surcoût. Le paramètre voyage avec la configuration d'exécution, pas avec un drapeau global que vous devez penser à réactiver.

## Des paramètres Desktop qui se trouvent tout seuls

La recherche dans les paramètres Desktop pour la table de routage par rôle ne renvoyait rien. La table existait, mais l'index de recherche ne la connaissait pas. Vous deviez faire défiler tout le panneau des paramètres pour la trouver, ce qui cassait le flux de travail pour quiconque configure le routage par rôle et doit l'ajuster rapidement.

La recherche des paramètres indexe maintenant la table de routage. Tapez un nom de modèle ou un rôle, et la table apparaît dans les résultats. La même mise à jour corrige deux problèmes d'affichage : la copie du routage et des reçus s'affiche maintenant correctement en portugais brésilien, et les nouvelles conversations ainsi que les tours en mode réponse seule montrent un indicateur de statut plus clair. Si vous utilisez l'application Desktop en portugais ou si vous vous appuyez sur les indicateurs de statut pour suivre la progression des tours, ces changements suppriment l'ambiguïté qui existait auparavant.

## Que faire maintenant

Mettez à jour vers la 0.92.0 avec `pip install chimera-agent --upgrade` ou récupérez la dernière build Desktop. Si vous exécutez des agents en dehors de `serve`, vérifiez vos reçus de coûts pour les slugs de modèles exacts — ils portent maintenant des tarifs précis. Si vous utilisez le planificateur, passez en revue vos colonnes Kanban et vos étapes de résolution de workflow pour décider où vous le voulez actif et où vous ne le voulez pas. Les notes de version complètes sont disponibles sur [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
