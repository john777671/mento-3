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


<h1>Résumé de la leçon : La recherche de la couverture minimale</h1>

<h1>I. La couverture minimale</h1>
Définition

La couverture minimale d’un ensemble de dépendances fonctionnelles est le plus petit ensemble de dépendances permettant de retrouver toutes les autres dépendances.

Une couverture minimale :

élimine les dépendances inutiles ;
conserve les mêmes informations ;
peut exister sous plusieurs formes.
Exemple

Pour :

F = {A→B, A→C, B→C, C→B}

Deux couvertures minimales possibles sont :

CM1 = {A→C, B→C, C→B}
CM2 = {A→B, B→C, C→B}
Point important

Un ensemble de dépendances fonctionnelles possède :

au moins une couverture minimale ;
parfois plusieurs couvertures minimales.
<h1>II. Graphe des dépendances fonctionnelles</h1>

Les dépendances fonctionnelles peuvent être représentées par un graphe orienté :

les nœuds représentent les attributs ;
les arcs représentent les dépendances fonctionnelles.
Exemple

Relation :

Voiture(NVH, Marque, Type, Puis, Couleur)

Dépendances :

NVH → Type
Type → Marque
Type → Puis
NVH → Couleur

Le graphe aide à visualiser les liens entre les données.

<h1>III. Le dictionnaire de données</h1>
Définition

Le dictionnaire de données est un document qui recense et organise toutes les données collectées dans un système d’information.

Il sert à :

standardiser les données ;
assurer la cohérence ;
améliorer la qualité des informations.
Préparation du dictionnaire

L’analyste doit :

collecter les informations existantes ;
noter les améliorations nécessaires ;
rechercher de nouvelles données utiles au système informatisé.
Principe important

Il faut éviter de créer des identifiants inutiles.
Les nouveaux identifiants doivent être ajoutés seulement lorsqu’ils deviennent nécessaires.

Types de données utilisés

Les données peuvent avoir différents formats :

alphabétique ;
alphanumérique ;
numérique ;
date ;
logique (Oui/Non, Vrai/Faux).

Contenu du dictionnaire de données

Un dictionnaire de données peut contenir :

le nom de la donnée ;
son format ;
sa longueur ;
son type (élémentaire ou calculé) ;
les règles de calcul ;
les règles de gestion ;
le document source.

Remarque
E = donnée élémentaire
C = donnée composée


<h1>Résumé de la leçon : La formalisation du Modèle Conceptuel des Données (MCD)</h1>

<h1>I. Les notions liées au MCD</h1>

La méthode MERISE repose sur 3 concepts de base :

l’entité ;
l’association ;
la propriété (attribut).
1. L’entité et la classe d’entité
Entité

Une entité représente un objet matériel ou immatériel ayant un rôle dans le système d’information.

Exemples :

Client
Produit
Fournisseur
Classe d’entité

Une classe d’entité est un ensemble d’entités de même type.

2. L’identifiant

Chaque entité doit posséder un identifiant permettant de distinguer chaque occurrence.

Exemple
N°Client identifie l’entité CLIENT.
Règles importantes
l’identifiant est unique ;
il est souvent appelé clé primaire ;
il est souligné dans le MCD.

3. Les attributs (propriétés)

Une propriété est une information descriptive d’une entité ou d’une association.

Exemples

Pour CLIENT :

Nom
Prénom
Sexe

Pour COMMANDE :

DateCommande
NumBonCommande

4. Règles sur les propriétés
   
une propriété doit avoir un nom unique ;
une propriété ne doit avoir qu’une seule valeur pour chaque occurrence ;
les noms doivent être au singulier.
Exemple

On utilise :

DateCommande
DateFacture

et non simplement « Date » partout.

5. La notion d’occurrence

Une occurrence est un élément particulier appartenant à une entité.

Exemple

Dans l’entité CLIENT :

le client “Kouassi Jean” est une occurrence.

<h1>II. Les associations</h1>

Définition

Une association représente un lien entre plusieurs entités.

Exemples
un client effectue une commande ;
une commande concerne un produit.

Le nom d’une association est généralement un verbe.

Règles des associations

une association possède un identifiant formé à partir des identifiants des entités liées ;
une association peut contenir des propriétés, mais ce n’est pas obligatoire.
Exemple

L’association « Concerner » peut avoir :

Quantité commandée.

<h1>III. Les cardinalités</h1>

Définition

La cardinalité indique combien de fois une occurrence d’une entité peut participer à une association.

Chaque association possède :

une cardinalité minimale ;
une cardinalité maximale.

1. Cardinalité minimale

Elle indique le nombre minimum de participations.

Valeurs possibles :

0 : participation facultative ;
1 : participation obligatoire ;
n : plusieurs participations obligatoires ;
une valeur précise.

2. Cardinalité maximale

Elle indique le nombre maximum de participations.

Valeurs possibles :

1 : une seule participation ;
n : plusieurs participations.

<h1>IV. Classification des associations</h1>
Association « un à un » (1,1)

Chaque occurrence d’une entité correspond à une seule occurrence de l’autre entité.

Association « un à plusieurs » (1,n)

Une occurrence d’une entité peut être liée à plusieurs occurrences d’une autre entité.

Exemple

un client peut effectuer plusieurs commandes.

Remarque

Ce type d’association ne porte généralement pas de propriétés.

Association « plusieurs à plusieurs » (m,n)

Chaque occurrence peut être liée à plusieurs occurrences de l’autre entité.

Exemple

plusieurs étudiants suivent plusieurs cours.

Ce type d’association peut contenir des propriétés.

Association totale et partielle
Association totale

Toutes les occurrences participent obligatoirement à l’association.

Association partielle

Certaines occurrences peuvent exister sans participer à l’association.
