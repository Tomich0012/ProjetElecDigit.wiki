# Rapport intermédiaire électronique digitale

## Objectifs du projet

Ce projet va nous permet d’appliquer concrètement les différentes compétences pratique et théorique vu lors de nos 2 années de Bac 1 et 2. Il nous permet également de réaliser un projet de A à Z. Que ce soit l’élaboration d’une méthode pour travailler en groupe, trouver des solutions par rapport aux problèmes que l’on rencontre au fur et à mesure du projet mais également de conceptualiser et fabriquer un produit électronique.
Il nous devra également nous être demandé de défendre ce projet oralement devant plusieurs professeurs. Ce qui nous permettra de se préparer pour la défense de notre TFE lors de notre Bac 3.
Ce projet consiste à utiliser un Raspberry Pi PICO qui calcule grâce à un programme python la distance mesurée entre le Raspberry et un objet. 

## Répartition du travail au sein du groupe

Étant donné que Tom possède du matériel chez lui, c’est lui qui a beaucoup travaillé sur tout ce qui est en rapport avec ce matériel. Nous avons tout de même suivi avec attention les différentes étapes et conception qu’il a réalisée. En ce qui concerne la programmation, ce sont Louis Delaunois, Louis Delbrouck, Lucian et Thibault qui se sont majoritairement réparti les tâches et travaillé ensemble même si évidemment Tom travaillait aussi sur cette partie du projet. En ce qui concerne la partie Eagle, nous avons fixé un rendez-vous dans un kot de Louvain-La-Neuve et nous avons également fait 2-3 appels Discord pour travailler et réfléchir sur cette partie qui nous a causé plus de difficulté.

## Schéma électronique finalisé et définitif de la carte dans Eagle
![image](https://user-images.githubusercontent.com/120590260/224825074-f88cc12a-51dd-48b4-ac90-fb06410f4885.png)

Les 4 trous en haut à droite serviront à l'écran LCD                                                                             .
Les 3 en bas à gauche seront utilisés par le bandeau led ( VCC , DATA , GRND ) 

## État d’avancement général

D’un point de vue global, le projet d'électronique digitale est celui qui nous motive le plus parmi tous ceux du second quadrimestre, ce qui explique l’implication de tous les membres du groupe dès la première semaine. 
Nous avons assez vite commencé directement les différents branchements et tests sans forcément passer par de la simulation, notre groupe ayant du matériel à domicile. 
Le seul aspect ayant pris un léger retard est le PCB à réaliser sur EAGLE, dû à la « complexité » d’utilisation du logiciel malgré les explications faites en cours.
En résumé, nous sommes assez contents du rendu actuel de notre projet, qui est déjà fonctionnel dans son ensemble.

## État d’avancement de la simulation

Comme dit dans l’avancement général, nous n’avons pas utilisé de simulation mais directement travaillé sur le matériel qui était à notre disposition grâce à Tom.

## État d’avancement de la programmation

Nous avons déjà bien avancé dans la partie du code. Nous avons déjà le calcul de la distance ainsi que l’envoi vers l’afficheur qui se fait. La fonctionnalité primaire est donc déjà opérationnel. Mais il nous manque l’envoie vers l’ordinateur pour que les données soient également disponibles sur celui-ci. Et la possibilité d’ajouter des paramètres pour modifier la distance.

## Détails supplémentaires

Nous n’utilisons pas d’afficheur 7 segments mais un module d'affichage LCD 1604 rétroéclairé bleu 16x4 caractères (OT2054-C37). Ce qui nous permet de n’avoir qu’un 'écran' contrairement aux afficheurs 7 segments où il en aurait fallu 2. Ce changement permet également de ne pas à avoir à utiliser de toggle. Nous avons remplacé les 2 leds unique  un bandeau de leds Adressables   

## Suggestion de pistes à envisagées pour la suite du développement du projet

Sachant que le projet est déjà presque terminé, la suite du projet se terminera par la mise en place de l'UI sur Pc et d'un peut de customisation afin de rendre cela plus amusant.
 
## Problèmes rencontrés

Nous avons eu assez de mal à utiliser et comprendre le logiciel Eagle.