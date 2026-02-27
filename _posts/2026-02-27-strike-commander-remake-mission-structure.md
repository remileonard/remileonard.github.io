---
layout: post
title:  "Strike Commander Remake, How missions works"
date:   2026-02-27 12:18:59 +0100
categories: LibRealSpace
use_mermaid: true
---

Je voudrai continuer à creuser les différents systemes crée pour gérer les missions dans strike commander. Tout par d'un problème rencontré lors des tests, une différence entre la version floppy et la version CD de la première mission du grand canione. Une mauvaise interpretation des opérandes de ma part faisait que la mission floppy était finissable alors qu'il était impossible de finir celle de la version CD.

<!-- more -->

## Comment est structuré une mission.

Dans le précédent article, nous avons pu décortiquer le systeme de coordonnées, ainsi que la définition des objets bas niveau décrivant une carte. Cela m'avait permis de pouvoir utiliser la carte et d'y placer les objets.

C'est une très bonne première étape, cependant pas suffisante pour pouvoir jouer.

Afin de rendre la mission vivante, une mission est construite autours des objets suivants :

- le monde, cela représente la carte / zone de jeux, elle contient un certain nombre d'entité qui sont positionnés, elle contient aussi les différents overlay pour les pistes de décolage et attérissage.

- la monde / carte est découpé en area. Ce sont les zone particulière pour la mission, elles seront visible (ou pas certaine peuvent être caché) lorsqu'on affichera la mission.

- les entités sont des objets supplémentaire spécifique pour la mission, on y retrouve les avions enemis, les DCA, batiments, les aliers, bref nous avons ici la liste des objets à charger pour cette mission en particulier

- les acteurs. Ici nous allons associer à une entité un comportement IA, définir un comportement de base pour l'entité. Cela peu être un pilote ace ou vétérant, mais aussi une ia simple avec comme seul capacité celle d'executer les ordres.

- les scenes. Elle représente les points marquant de la mission. Elles sont souvent affecté à une area. Les scenes vont permettre de mettre en place le décors pour le déroulé d'une action dans la mission. On va pouvoir y invoquer des acteurs et éxécuter des scripts.

- les scripts. C'est le coeur de la mission. Chaque script va permettre de configurer une ia en lui donnant des ordres, de monitorer le déroulement de la mission en controllant par exemple le nombre de points marqué, de déclancher des evenements en invoquant des acteurs pour rendre la mission dynamique. Notez que le joueur est lui aussi soumis aux scripts puisque le déroulé de la mission est défini par un script ou comme pour l'ia des ordres sont passés, puis affiché lorsque le joueur consulte la carte de la mission.


## Le langage de script

operande - valeur

## L'execution des scripts

- entité
    - create
    - update
    - destroy

-scene
    - enter
    - leave
    - update

## fin de la mission

ecoute des messages de l'entité strikebase