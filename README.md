<h1>Résumé de la leçon 1 : Généralités sur les systèmes d’information</h1>

**1. Notion de système**

Un système est un ensemble d’éléments reliés entre eux par des relations et possédant des propriétés.
Il évolue dans un environnement et réagit aux changements ou perturbations.

Exemple

Une entreprise est un système composé :

des employés,
des services,
des articles,
des relations entre eux.

**2. Notion d’information**

Une information est un élément de connaissance pouvant être :

conservé,
traité,
communiqué.
Formule importante

L’information dépend des données et de leur interprétation :

Information=Données + Modèle d’interpretation

Types d’informations
Informations élémentaires
non déductibles ;
exemple : le nom d’une personne.
Informations calculées
obtenues à partir d’autres informations ;
exemple : total = prix × quantité.
<h1>3. Système d’information (SI)</h1>

Le système d’information a pour rôle de fournir la bonne information à la bonne personne au bon moment.

Il sert de lien entre :

le système opérant ;
le système de pilotage.

a) Le système opérant

Il concerne les activités de production et de gestion :

facturation,
gestion des stocks,
paiement des salariés, etc.

b) Le système de pilotage

Il correspond à la direction de l’organisation :

prise de décisions,
contrôle,
planification,
amélioration du fonctionnement.
<h1>4. Système informatique</h1>

Le système informatique est la partie informatique du SI :

matériels,
logiciels,
réseaux,
données,
procédures.

Il permet :

le traitement,
le stockage,
la transmission des informations.

 Le système informatique n’est qu’une partie du système d’information.

<h1>5. La démarche par étapes (Méthode MERISE)</h1>

La conception d’un SI suit plusieurs étapes.

1. Schéma directeur
définit les grandes orientations ;
fixe les priorités ;
planifie les projets.
2. Étude préalable

Elle comprend :

le recueil des besoins ;
la conception des solutions ;
l’évaluation et la planification.

3. Étude détaillée

Définition précise des spécifications fonctionnelles.

4. Réalisation
programmation ;
développement de l’application.
5. Mise en œuvre
installation ;
livraison ;
déploiement.
6. Maintenance
correction des erreurs ;
adaptation aux évolutions de l’entreprise.


<h1>Résumé de la leçon 3 : Les notions de base de la méthode MERISE</h1>

**1. Présentation de la méthode MERISE**

Définition

MERISE signifie :

MERISE=Methode d’Etude et de Realisation Informatique pour les Systemes d’Entreprise

C’est une méthode d’analyse et de conception des systèmes d’information.
Elle permet :

de représenter les données et traitements ;
de faciliter la communication entre utilisateurs et informaticiens ;
de mieux organiser la conception d’un SI.
Principe fondamental

MERISE repose sur la séparation :

des données ;
des traitements.


**2. Les cycles de MERISE**

MERISE fonctionne selon trois grands cycles.

a) Cycle de vie

Il comprend :

la conception ;
la réalisation ;
la maintenance/évolution.

b) Cycle de décision

Chaque étape du projet nécessite des prises de décision importantes :

étude préalable ;
étude détaillée ;
réalisation ;
mise en œuvre.

c) Cycle d’abstraction

Il consiste à commencer par les grandes décisions métier avant les détails techniques.

**4. Les niveaux d’analyse de MERISE**

MERISE distingue plusieurs niveaux d’analyse du SI.

a) Niveau conceptuel

Il répond à la question :

Quoi ?

Il décrit :

les données ;
les traitements ;
sans tenir compte des contraintes techniques.
Modèles utilisés
MCD : Modèle Conceptuel des Données
MCT : Modèle Conceptuel des Traitements

b) Niveau organisationnel

Il précise :

qui fait quoi ;
où ;
quand.
Modèles utilisés
MOD : Modèle Organisationnel des Données
MOT : Modèle Organisationnel des Traitements

c) Niveau logique

Il répond à la question :

Avec quoi ?

Il reste indépendant :

du matériel ;
des langages de programmation.
Modèles utilisés
MLD : Modèle Logique des Données
MLT : Modèle Logique des Traitements

d) Niveau physique

Il répond à la question :

Comment ?

Il définit :

le stockage ;
l’organisation physique ;
les solutions techniques.
Modèles utilisés
MPD : Modèle Physique des Données
MOPT : Modèle Opérationnel et Physique des Traitements


**4. Les dépendances fonctionnelles**

Les dépendances fonctionnelles servent à comprendre les relations entre les données.

Définition

Une donnée B dépend fonctionnellement d’une donnée A si la valeur de A permet de connaître une seule valeur de B.

Notation :

A→B

Exemple

ReferenceProduit→Designation

Cela signifie qu’une référence produit permet de connaître sa désignation.

Dépendance fonctionnelle composée

Elle contient plusieurs attributs.

Exemple :

(NumeroCoureur, NumeroCourse)→Temps

Dépendance fonctionnelle élémentaire

Une dépendance est élémentaire lorsqu’on ne peut pas la simplifier davantage.
