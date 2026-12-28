---
title: "Chimera Agent 0.92.0 : des coûts plus clairs, une planification configurable et des paramètres enfin trouvables"
date: 2026-12-28
category: update
summary: "La version 0.92.0 apporte un suivi transparent des coûts via l'index de prix d'OpenRouter, un planificateur configurable pour les exécutions et les lanes, et un panneau de paramètres interrogeable pour le routage des modèles."
version: "0.92.0"
---

Le suivi des coûts dans les exécutions d'agents a toujours été un point de friction. Avant cette version, les exécutions hors de la commande `serve` utilisaient un catalogue de prix interne et statique. Ce catalogue se désynchronisait des tarifs réels des fournisseurs, si bien que les reçus que vous voyiez après une exécution étaient souvent faux. Si vous utilisiez un slug de modèle exact qui n'était pas dans le catalogue, le système se rabattait sur un tarif générique ou n'affichait rien du tout. Les appels à admission stricte — où le modèle est verrouillé avant le début de l'exécution — ne conservaient pas le devis avec lequel ils avaient été admis, rendant impossible le rapprochement entre ce qui vous était facturé et ce à quoi vous vous attendiez.

La version 0.92.0 corrige cela en basculant sur l'index de prix public d'OpenRouter pour toutes les exécutions hors `serve`. L'agent récupère maintenant les tarifs en direct, donc les reçus reflètent ce que le fournisseur facture réellement. Les slugs de modèles exacts obtiennent leurs propres tarifs au lieu d'une correspondance approximative. Les appels stricts conservent le devis utilisé à l'admission jusqu'au reçu, vous offrant une piste claire et auditable de la requête au coût. L'entrée du catalogue `gpt-oss-20b` a également été mise à jour pour correspondre aux prix actuels. Si vous évitiez les exécutions hors `serve` parce que les chiffres ne collaient pas, cette raison n'existe plus.

## La planification devient un choix

Jusqu'à présent, le planificateur était toujours actif. Chaque lane Kanban, chaque exécution d'API, chaque étape de résolution de workflow utilisait le planificateur, sans aucun moyen de le désactiver. Cela imposait une surcharge de planification à des tâches qui n'en avaient pas besoin — des étapes simples et déterministes où l'appel LLM supplémentaire ajoutait de la latence et du coût sans améliorer le résultat.

Le planificateur est désormais configurable. Vous pouvez définir `use_planner` sur des lanes Kanban individuelles, des exécutions d'API ou des étapes de résolution de workflow. La valeur par défaut reste `true`, donc les workflows existants ne changent pas de comportement. Mais quand vous savez qu'une étape ne bénéficie pas de la planification, vous pouvez la passer à `false` et éviter la surcharge. C'est une réponse directe aux builders qui voulaient un contrôle plus fin sur l'exécution de l'agent sans restructurer leurs workflows.

## Des paramètres que vous pouvez vraiment trouver

Le panneau des paramètres de l'application Desktop avait une barre de recherche qui n'indexait pas la table de routage des modèles par rôle. Cette table est l'endroit où vous assignez des modèles à des rôles comme `default`, `vision` ou `long-context`. Si vous ne vous souveniez plus dans quel menu elle se trouvait, vous deviez cliquer dans chaque section. Désormais, la barre de recherche indexe la table de routage, donc taper un nom de modèle ou un rôle le fait apparaître immédiatement.

Deux autres correctifs pour l'application Desktop sont livrés dans cette version. La table de routage et la copie du reçu s'affichent maintenant correctement en portugais brésilien — un bug spécifique à la locale où les libellés revenaient à l'anglais. Les nouvelles conversations et les tours en mode réponse seule affichent également des indicateurs de statut plus clairs, pour que vous sachiez si l'agent est en train de réfléchir, de streamer ou d'attendre une entrée.

## Ce qu'il y a dans le labo

Plusieurs expérimentations ont atterri dans cette version, toutes optionnelles et désactivées par défaut. L'extraction de mémoire a reçu une option de modèle d'extraction explicite et un pré-filtre déterministe, mais le benchmark n'était pas concluant, donc la limite de 6 000 caractères et le modèle global restent les valeurs par défaut. Les paliers de modèles Cron ont été testés sur des jobs synthétiques — le palier le moins cher était entièrement correct sur sept des huit — mais les jobs de production n'ont pas été mesurés, donc les valeurs par défaut sont inchangées. Les expérimentations sur le raffinement lean du Design et la proportionnalité des prompts restent également désactivées par défaut.

Ces expérimentations sont disponibles pour que vous les testiez, mais elles ne changent pas le comportement de Chimera Agent par défaut.

## Obtenir la version

Mettez à jour avec `pip install --upgrade chimera-agent==0.92.0`. Les installateurs Desktop ne sont pas signés et peuvent demander confirmation au premier lancement ; l'application vérifie les signatures sur les bundles de mise à jour. Les notes de version complètes sont disponibles ici [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
