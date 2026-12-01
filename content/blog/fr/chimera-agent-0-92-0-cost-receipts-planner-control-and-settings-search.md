---
title: "Chimera Agent 0.92.0 : reçus de coûts, contrôle du planificateur et recherche dans les paramètres"
date: 2026-12-01
category: update
summary: "Les reçus de coûts utilisent désormais la tarification publique, le planificateur est configurable par lane, et la recherche des paramètres Desktop trouve la table de routage."
version: "0.92.0"
---

## Ce qui change pour les reçus de coûts

Avant la 0.92.0, le suivi des coûts hors de `serve` reposait sur une table de prix interne et statique qui s'écartait des tarifs réels des fournisseurs. Impossible de faire confiance aux chiffres du reçu, surtout avec des slugs de modèles exacts ou des appels d'admission stricts. Le reçu était une estimation grossière, pas un enregistrement.

Cette version fait basculer les exécutions hors de `serve` vers l'index de prix public d'OpenRouter. Les slugs de modèles exacts sont désormais résolus vers leurs propres tarifs au lieu de retomber sur une correspondance approximative. Les appels stricts conservent le devis reçu à l'admission, de sorte que le reçu correspond au coût affiché avant le lancement. L'entrée du catalogue `gpt-oss-20b` a également été actualisée pour refléter la tarification actuelle.

Pour quiconque exécute des agents sur des endpoints payants, cela élimine une source de dérive budgétaire. Plus besoin de croiser les reçus avec les tableaux de bord des fournisseurs pour comprendre ce qu'une exécution a réellement coûté. Le chiffre sur le reçu est celui qui compte.

## Le contrôle du planificateur arrive là où vous en avez besoin

Le planificateur était toujours actif, partout. Si vous vouliez une lane rapide sans phase de planification, ou une exécution API qui passe directement à l'exécution, impossible de le configurer. Le bouton du planificateur n'existait que dans les paramètres globaux, ce qui imposait un choix tout-ou-rien sur chaque lane, appel API et étape de résolution de workflow.

La version 0.92.0 ajoute `use_planner` comme paramètre par contexte. Vous pouvez le définir sur des lanes Kanban individuelles, sur des exécutions API et sur des étapes de résolution de workflow. Le planificateur reste actif par défaut, donc les configurations existantes ne changent pas de comportement. Mais vous pouvez maintenant le désactiver là où il ajoute de la latence sans valeur — lanes de récupération simples, chaînes d'outils déterministes, ou tout chemin où le modèle ne bénéficie pas d'une phase de planification explicite.

C'est important parce que la planification a un coût réel en tokens et en temps. Une lane qui récupère un document et le résume n'a pas besoin d'un plan. Une lane qui orchestre cinq outils sur trois cycles de raisonnement, si. Avant, vous payiez la taxe de planification sur les deux. Maintenant, c'est vous qui décidez.

## Les paramètres Desktop deviennent trouvables

La recherche dans les paramètres de l'application Desktop ignorait auparavant la table de routage par rôle de modèle. Vous pouviez chercher « routing » ou un nom de rôle et n'obtenir aucun résultat, même si la table existait dans le panneau des paramètres. Il fallait savoir où faire défiler.

La recherche indexe désormais la table de routage. Taper un nom de rôle ou « routing » vous amène directement aux contrôles d'affectation. C'est un petit changement en code, mais une vraie réduction de friction pour quiconque gère plusieurs modèles à travers différents rôles.

La même mise à jour Desktop corrige deux problèmes de localisation. Les libellés de routage et le texte des reçus s'affichent maintenant correctement en portugais brésilien, alors qu'ils retombaient auparavant en anglais ou montraient des chaînes cassées. Les indicateurs de nouvelle conversation et les statuts de tour en mode réponse seule sont aussi plus clairs, éliminant l'ambiguïté sur le fait qu'un tour est encore en cours ou terminé.

## Que faire maintenant

Mettez à niveau avec `pip install chimera-agent --upgrade` et redémarrez votre application Desktop si vous l'utilisez. Passez en revue vos lanes Kanban et vos exécutions API pour repérer les endroits où la planification ajoute du coût sans bénéfice — vous pouvez maintenant définir `use_planner: false` sur ces contextes. Vérifiez vos reçus de coûts par rapport à la nouvelle tarification publique ; ils devraient correspondre sans ajustement manuel.

Notes de version complètes : [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
