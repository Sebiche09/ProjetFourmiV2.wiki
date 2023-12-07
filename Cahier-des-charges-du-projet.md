# Projet simulation de Colonie de Fourmis en 3D

## 1. Introduction
### 1.1 Contexte

M. Fourmillion, passionné par les fourmis et travaillant dans un musée, souhaite développer une application de simulation de colonie de fourmis en 3D. Cette application permettra la création et la gestion d'une colonie de fourmis avec des paramètres configurables tels que l'ajout de fourmis, de galeries, de nourriture, etc. Notre programme a été soigneusement conçu pour être accessible à un large public, aussi bien aux non-professionnels qu'aux experts.

### 1.2 Objectif

L'objectif de ce projet est de concevoir et développer une application en Python capable de simuler une colonie de fourmis en 3D. La simulation devrait offrir un environnement réaliste et interactif. Les fourmis devront présenter un comportement autonome grâce à des algorithmes aléatoire et respecter les rôles traditionnels au sein de la colonie (ouvrières, reine, etc.).

Le programme vise à aider l'utilisateur à comprendre le comportement des fourmis afin qu'il puisse agir en conséquence. Comprendre le comportement des fourmis permettra à l'utilisateur d'ajuster les paramètres de leur environnement et de savoir ce qu'il ne faut pas faire pour assurer la survie des fourmis étudiées.

## 2. Rôles Utilisateurs

### 2.1 Description des Rôles

#### 2.1.1 Administrateur
L'administrateur développera en collaboration avec le(s) client(s) le programme, il s'occupera de la gestion du projet et aura un accès complet à toutes les fonctionnalités de l'application.

#### 2.1.2 Amateur
L'amateur est un utilisateur non-professionnel ou novice qui souhaite interagir avec la simulation sans pousser celle-ci à son plein potentiel. Il peut donc ajuster les paramètres de base (vitesse de jeu, taux de spawn) et "s'amuser" avec celle-ci

#### 2.1.3 Professionnel
Pour les utilisateurs ayant des connaissances approfondies en entomologie, l'application offre une interface avancée permettant de visualiser des statistiques détaillées sur le comportement individuel des fourmis et les différentes intéractions

### 2.2 Personnalisation de l'Expérience Utilisateur
Chaque type d'utilisateur aura une expérience utilisateur adaptée à ses besoins. Par exemple, l'interface de l'amateur sera simplifiée, tandis que celle de l'administrateur offrira des options plus avancées.

### 2.3 Retours Utilisateurs
Des mécanismes de collecte de retours utilisateurs seront mis en place pour chaque type d'utilisateur afin d'améliorer constamment l'expérience de la simulation en fonction des besoins et des suggestions des utilisateurs.

## 3. Spécifications Fonctionnelles
### 3.1 Produit Minimum Viable (PMV)

Le PMV pour notre projet comprend :

- Placer une fourmi dans un carré rempli, représentant l'environnement initial.
- Implémenter une horloge pour suivre le passage du temps.
- Chaque jour, les fourmis ont une chance de mourir et de collecter de la nourriture.
- Permettre aux fourmis de se déplacer et de creuser automatiquement, mais sans tenir compte de la gravité.
- Absence d'une interface utilisateur graphique (GUI). Le code devrait être lancé avec des paramètres.
- Permettre au client d'interagir avec le nombre de fourmis et la quantité de nourriture disponible.

### 3.2 Simulation de Colonie

#### Environnement 3D :
L'application devrait présenter une simulation 3D de la colonie de fourmis avec une interface utilisateur graphique.

#### Ajout de Fourmis :
Les utilisateurs devraient pouvoir ajouter de nouvelles fourmis à la colonie. Il y aura une variété de fourmis, chacune répondant aux besoins spécifiques de la reine. Un type particulier de fourmi, dicté par la hiérarchie, émergera lorsque la larve atteindra la maturité.

#### Galeries et Nourriture :
Les utilisateurs devraient pouvoir créer des galeries et distribuer de la nourriture dans l'environnement.

#### L'algorithme des Fourmis :
Les fourmis devraient être équipées d'algorithmes aléatoire leur permettant de se déplacer, de chercher de la nourriture, d'interagir avec l'environnement et de remplir leurs rôles spécifiques. Nous avons choisi d'implémenter un algorithme de base dans notre simulation pour plus de simplicité. En fournissant aux fourmis un algorithme aléatoire simple, elles acquièrent la capacité de se déplacer, prendre de la nourriture, suivre une trace de phéromone et creuser. 
L'objectif de cette approche est d'isoler le comportement de chaque fourmi dans le programme, permettant une simulation plus réaliste et dynamique où chaque fourmi peut réagir de manière autonome à son environnement.

#### Rôles des Fourmis :
Les fourmis devraient respecter leurs rôles au sein de la colonie (ouvrières, reine, etc.) avec des comportements spécifiques à chaque rôle. Par exemple, les ouvrières sont dédiées à des tâches telles que la construction, la collecte de nourriture et d'autres activités essentielles. La reine, quant à elle, assure la reproduction et la survie à long terme de la colonie. La spécialisation des rôles améliore l'efficacité et garantit la survie prospère de la communauté dans son ensemble.

#### Phéromones :
Les fourmis devraient émettre des phéromones pour communiquer entre elles et marquer des chemins. Ce système de communication chimique joue un rôle essentiel dans la cohésion et l'organisation de la colonie. En se déplaçant dans leur environnement, les fourmis libèrent des phéromones, laissant une traînée qui peut être suivie par d'autres membres. Cela permet aux autres fourmis de retrouver leur chemin vers la nourriture ou simplement de retourner au nid.

### 3.3 Gestion du Temps

#### Horloge :
L'application devrait implémenter une horloge pour suivre le passage des jours dans la simulation.

#### Probabilité de Mort :
Chaque jour, les fourmis devraient avoir une probabilité de mourir, simulant le cycle de vie naturel des fourmis.

#### Recherche de Nourriture :
Chaque jour, il devrait y avoir une probabilité pour que les fourmis trouvent de la nourriture.

#### Accélération du Temps :
Les utilisateurs devraient pouvoir accélérer le passage du temps pour observer l'évolution de la colonie à différentes vitesses.

## 4. Langage de Programmation
Le projet sera développé en utilisant le langage de programmation Python.

## 5. Planification Agile
Le projet suivra une méthodologie de développement agile, permettant des itérations et des ajustements continus en fonction des besoins du client.
Nous aurons une compte rendu avec le client 1 fois par semaine. Nous visons des itérations courte afin d'avoir une grande adaptabilité.
Des réunions d'une heure toute les semaines seront organisé avec le client pour garantir une communication régulière.

Semaine 1 - Rencontre avec le client pour clarifier les besoins et conception initlae de l'architecture.

Semaine 2 - Développement des fonctionnalités du PMV et intégration des fonctionnalités de base - première version fonctionnel du programme.

Semaine 3-4-5 - Tests et correction suite à l'avis du client, développement d'un code plus propre - deuxième version fonctionnel du progamme.

Semaine 6 - Finalisation du projet après entrevue avec le client et correction des derniers points.

Semaine 7-8 : Collaboration avec le client pour sortir le produit final - version final du programme tenant en rigueur les avis constructifs du client.

## 6. Contraintes Techniques
L'application doit être compatible avec les systèmes d'exploitation courants (Windows, macOS, Linux). Les bibliothèques et modules Python utilisés doivent être bien documentés.

## 7. Suivi et Validation
Nous prévoyons de collaborer étroitement avec le client, en recherchant des avis d'experts pour affiner et améliorer le programme de simulation. Notre objectif est d'aider le client à développer un programme qui s'aligne parfaitement sur ses attentes, garantissant une solution personnalisée et efficace.

## 8. Conclusion
Cette spécification de projet définit les exigences pour une simulation de colonie de fourmis en 3D. Le PMV inclut une simulation de base avec une seule fourmi, une horloge, une gestion du temps et des interactions minimales. Le projet sera réalisé par le groupe "2TL2-6" sur une période de 7 semaines, en suivant une méthodologie agile pour plus de flexibilité

***
