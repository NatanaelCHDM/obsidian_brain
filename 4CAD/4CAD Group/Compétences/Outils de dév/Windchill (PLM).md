
# Introduction à Windchill - PLM Learn Box



![[Pasted image 20250929105318.png]]




# Introduction
Windchill est une **application PLM*** qui permet de gérer toutes les données "nécessaires" qui rentrent dans la **définition du produit** tout au long de son cycle de vie.

Cela permet notamment :
- Créer les données en utilisant des règles communes.
- Gérer l'historique et conserver la traçabilité entre les évolutions.
- Automatiser les processus.
- Gérer les droits d’accès et de confidentialité des utilisateurs.
- Faciliter l’échange d’informations entre les utilisateurs.

# 1 - Les Fondamentaux

## Démarrage
Un logiciel de gestion du cycle de vie des produits.

Permet :
- une collaboration instantanée, 
- un partage d'information en temps réel
- une visualisation dynamique des données
- l'accès aux informations produits
- gestion des modèles 3D et 2D multi-CAO

L'objectif est de numériser et de connecter une entreprise à travers le monde, de l'usine au siège social.

---

## Typologie des données

### Les Objets
Fonction principale : stockage et gestion de l'information produit (intégrité, sécurité)
	-> Pour ce faire nous utiliseront la notion **d'objet métier**, car les données sont complexes et nécessitent de stocker **différents types d'informations**.

**Ce sont les relations et liens entre ces différents objets qui définiront et représenteront le Produit.**

Différents types d'objets :
- l'article
	- **L'ARTICLE** est un objet utilisé pour représenter un élément (ex: composant) d'une structure produit. Il stocke des données, en revanche, il ne stocke pas de contenu fichiers. Ils se font également référence mutuellement dans une hiérarchie appelée structure de produit (détaillée dans la section suivante).
- les documents
	- **Le DOCUMENT** est un objet utilisé pour stocker et gérer du contenu. Bien qu'il stocke et gère généralement des fichiers de documentation, il n'y a aucune limite quant aux types de fichiers qu'un objet Document peut stocker en tant que contenu.
- les documents CAO
	- **Le DOCUMENT CAO** est un objet utilisé pour stocker les fichiers développés avec un outil de modélisation CAO (Creo Parametric, Solidworks, Catia...). Ils portent les informations concernant le modèle CAO 3D & 2D (plan) d'un élément / composant d'une structure produit.

![[Pasted image 20250929111638.png]]


## La Nomenclature produit

La **nomenclature** ou **_Bill of Materials (BOM)_** en anglais, est une liste complète des éléments constituants votre Produit (composants, logiciel, sous-ensemble,...).

![[Pasted image 20250929112859.png]]

![[Pasted image 20250929112800.png]]

### Définition d'un article
![[Pasted image 20250929113016.png]]


### L'évolution des nomenclatures
![[Pasted image 20250929113443.png|400]]

### La conclusion
![[Pasted image 20250929113537.png|400]]


## L'organisation des données

### Les 3 grands types de contextes
#### Produit
 
Emplacement dans lequel sont stockées toutes les données spécifiques à un produit, à une famille de produits.
![[Pasted image 20250929113834.png|400]]

#### Bibliothèque
Emplacement dans lequel sont stockées toutes les données communes à différents Produits (composants standards, matières, normes..).

#### Projet
Emplacement dans lequel sont stockées des données communes à un projet  (projet de R&D, par exemple).


### Les accès au données
Produits & Bibliothèques appartiennent à ce que l'on appelle dans Windchill **"l'espace commun".** Les données sont stockées et partagées dans les Produits & Bibliothèques.

Les **droits d'accès "utilisateur"** sont ainsi gérés par **Produit & Bibliothèque**.

### Quelques LOGOs

![[Pasted image 20250929114811.png|300]]



# 2 - Découverte de Windchill

## La connexion
Windchill est une application web, compatible avec la plupart des navigateurs du marché.

Cette URL vous est communiquée par votre administrateur PLM. Elle n'est généralement accessible que depuis le réseau de votre entreprise.

## L'interface utilisateur
Il est possible de personnaliser l'interface, la vue des colonnes des tables, de créer une nouvelle table

## Naviguer dans les pages d'informations
Quel que soit le type d'objet, les **pages d'informations** ont une présentation logique. En travaillant dans Windchill, vous aurez probablement besoin d'afficher des informations plus spécifiques à propos d'un objet.

Pour accéder à la page d'informations d'un objet, il suffit de cliquer sur l'icône **Afficher les informations** **(i)** disponibles sur chaque objet.

# 3 - Recherche d'informations

## La recherche simple
Critères de mots-clés : La capacité de recherche simple est contrôlée par deux facteurs qui sont le **"Périmètre"** et la **"Configuration système"**.

- Le **Périmètre** est l'étendue de la recherche simple est contrôlée par les sélections de type d'objet du champ de gauche et les critères de mot-clé sont spécifiés dans le champ de droite.

- La **configuration système** est la configuration de la recherche peut être paramétrée en "recherche standard" ou "recherche indexée". Dans le 1er cas, les critères de mot-clé sont appliqués de manière explicite aux attributs d'objet de nom et de numéro uniquement. Dans le 2ème cas, la capacité de recherche est étendue et les critères de mot-clé sont appliqués à une sélection de recherche créée à partir des attributs et du contenu de l'objet.

### Les caractères spéciaux
**Caractère " * "**
	-  **Le caractère " * "** _(astérisque)_ peut être utilisé lors de la saisie du mot-clé pour étendre la capacité de recherche. Par exemple, si le mot-clé **123** est saisi dans le champ, les résultats de la recherche incluront les objets portant exactement le nom ou le numéro 123. 
	- En revanche, si le mot-clé ***123*** est saisi dans le champ, les résultats de la recherche incluront tout objet qui contient 123 dans le nom ou le numéro de l'objet.
	- Pour finir, il est possible de saisir ***123** ou **123*** dans le champ. Dans ce cas, les résultats de recherche incluront tout objet dont le nom ou le numéro d'objet finit par 123 ou débute par 123.

**Caractère " ? "**
	- **Le caractère " ? "** _(point d'interrogation)_ peut également être d'utilisé comme caractère spécial pour remplacer un caractère unique dans la recherche. Le caractère point d'interrogation fonctionne uniquement dans les champs de recherche sur mot-clé.
	- Par exemple, si le mot-clé **12?4** est saisi dans le champ, les résultats de la recherche incluront les objets portant exactement le nom ou le numéro suivants:
		- 12A4
		- 12_4
		- 1234

## La recherche avancée
La recherche avancée permet d'affiner l'étendue de la recherche en ajoutant des **critères spécifiques** en fonction du contexte, ou des attributs d'objet.

La recherche avancée passe par la personnalisation de sa recherche :
- Choisir le type d'objet
- Indiquer le contexte (bibliothèque, projets, produit)
- Préciser les critères
	- en ajoutant un nouvel attribut
	- en ajoutant une condition supplémentaire
	- en ajoutant un groupe

Modifications du tableau de resultats :
- Une fois le tableau de résultat obtenu, vous pouvez personnaliser les colonnes de manière à répondre à vos besoins. Toutefois, les options disponibles dépendent du nombre de types d'objets inclus dans les critères de recherche.

Enregistrement des recherches :
- Lorsque vous utilisez la recherche avancée, vous pouvez enregistrer et nommer vos critères de recherche de manière à pouvoir les exécuter à nouveau ultérieurement. Pour enregistrer une recherche, cliquez sur le lien **Enregistrer cette recherche** après avoir établi vos critères de recherche.
- ![[Pasted image 20250929142506.png]]


## Parcourir un Contexte

Vous pouvez toujours **trouver des informations et documentations partagées sur la page Dossiers d'un contexte**.



# 4 - Consultation des Modèles 3D

Objectif :
- Identifier les concepts de visualisation des modèles 3D ;
- Utiliser les fonctionnalités de base de Creo view.

## Le document CAO
L'objectif d'un document CAO est de **stocker et gérer un modèle CAO,** qui consiste en un fichier ou un jeu de fichiers contenant des informations au format d'application CAO.

![[Pasted image 20250929144210.png]]
Dans Windchill, un document CAO c'est :
- Des attributs
- Plusieurs fichiers
- Permet la génération de fichiers de visualisation qui le représentent
- Il peut posséder différent liens avec d'autres objets (description avec un article)

### La Multi CAO

Windchill est capable de gérer des modèles CAO en provenance d'autres solutions CAO, telles que SolidWorks, Catia, NX ou encore Inventor.
![[Pasted image 20250929144308.png]]



---
## Navigateur de Miniatures

Des miniatures sont disponibles depuis une table Windchill de résultats, le contenu d'un dossier ou encore depuis la page d'informations de l'objet.

Quelle utilité ?
- Ce navigateur de miniatures vous permet de démarrer Creo View* et ainsi ouvrir la représentation du modèle 3D dans Creo View. 
- Mais pas que... vous retrouvez dans cette vignette toutes les informations principales de votre objet CAO : attributs, accès à la page d'informations, démarrage de Creo View, cas d'emplois, ...

## Visualiser et corriger avec Creo View

![[Pasted image 20250929145514.png]]
### Les Visualisables
Le visualisable 3D est généré puis stocké dans l'onglet **"Contenu"** dans la table **"Représentations/Annotations"** de l'objet CAO.

Creo View lit différents types de fichiers répartis dans quatre catégories de types d'objets :
- Modèles 3D
- Plans
- Nomenclature
- Documents.

## Les fondamentaux de Creo View
La visualisation est importante pour toute entreprise, car pour chaque créateur d'une représentation 3D, une moyenne de **20 utilisateurs** doivent l'utiliser d'une façon ou d'une autre.

Fonctions de base :
- La recherche et la sélection de composants
- La gestion de plusieurs vues
- L'orientation des modèles et des dessins
- La modification du rendu des modèles
- L'éclatement des composants d'un modèle
- La mesure des distances et l'affichage des cotes

# 5 - Les Processus Windchill

## Le cyle de vie des objets

![[Pasted image 20250929152003.png]]

| SANS processus de validation         | AVEC processus de validation         |
| ------------------------------------ | ------------------------------------ |
| ![[Pasted image 20250929152148.png]] | ![[Pasted image 20250929152155.png]] |
### Exemple de cycle de vie d'un objet
![[Pasted image 20250929152537.png]]

## Participer aux processus

Afin d'exécuter une tâche de promotion, 3 étapes sont nécessaires :
- **ÉTAPE 1** - Sur la page de la tâche (onglet "Détails"), lisez les instructions pour bien comprendre ce qui vous est demandé pour l'exécuter.
- **ÉTAPE 2** - Vous devez ensuite valider les objets de promotion du tableau "Objets de promotion". Cette étape peut inclure la visualisation des détails et du contenu des objets de promotion.
- **ÉTAPE 3** - Enfin, pour compléter la tâche, saisissez des commentaires, sélectionnez une disposition, par exemple Approuver ou Rejeter, puis cliquez sur le bouton "Terminer la tâche".





# Conclusion

## Quiz Essentiel

1. Dispose de plusieurs types d'objets afin de gérer différents types d'informations. Exemple : article, Documents, Documents CAO...
2. Capable de gérer des modèles CAO en provenance d'autres solutions CAO, telles que SolidWorks, Catia, NX ou encore Inventor
3. Un objet Windchill, que ce soit un Article, un Document CAO ou un Document, porte des informations qui le caractérisent de façon unique : Son identification, son cycle de vie, ses attributs, sa version ...
4. Dans B.2, le Digit 2 représente le nombre d'itérations
5. Un cycle de vie permet de déterminer la MATURITE d'un objet Windchill (Article, Document CAO, Document...). Ce processus permet à l'utilisateur de facilement suivre l'état de développement de l'objet.
6. Un article peut être "décrit par" des documents ou des documents CAO.
7. La nomenclature ou Bill of Materials (BOM) en anglais, est une liste complète des éléments constituants votre Produit (composants, logiciel, sous-ensemble,...). Les termes "BOM" et "structure" sont donc synonymes.
8. Windchill est compartimenté en 3 grands types de contextes : "Produit", "Bibliothèque" & "Projet". Chaque contexte (aussi appelé container) possède un espace "DOSSIER" dans lequel toutes les données relatives au contexte sont stockées. Dans Windchill, les données sont donc rangées.
9. Le caractère "*" (astérisque) peut être utilisé lors de la saisie du mot-clé pour étendre la capacité de recherche.
10. Il est possible de personnaliser l'interface notamment en configurant les colonnes ou en sélectionnant les vues.

## En synthèse


| Windchill permet de stocker, gérer, contrôler et partager des informations produit en temps réel dans un environnement collaboratif. | Windchill permet de naviguer facilement grâce à son interface conçue pour un accès simple et rapide aux informations                             |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Windchill permet d'exécuter des recherches simples afin de faciliter l'accès aux données et d'afficher les informations produit.     | Windchill permet de visualiser les modèles 3D à l'aide de l'outil Creo View, facilitant le travail collaboratif entre les équipes de conception. |
| Windchill permet de participer aux tâches de processus métier dans le but d'approuver des phases de conceptions.                     |                                                                                                                                                  |


---

# Windchill : Classification

L'objectif de la classification est de construire un référentiel commun pour centraliser les objets et structurer l'information de manière claire.




Objectif :
- Identifier le principe de la classification
- Rechercher un objet dans la classification
- Classifier des articles et des documents CAO lors de leur création
- Ajouter un nouvel article dans la classification




# La Classification

Gestion de produit complexes : **essentiel de donner une structure claire aux informations, tant visuelle que structurelle**. Cela permet que chaque donnée **facilement accessible et bien intégrée dans les processus métier**


On distingue 3 principaux objets métiers distincts :
- l'article
- le document
- le document CAO (ne peuvent pas être classifiés)

Attributs standards : noms

Visant
- **Améliorer la recherche.**
- **Eviter les doublons.**
- **Mieux gérer le travail collaboratif**
- **Systématiser la classification des objets**

# Quiz

1. La classification organise **des familles et des sous-familles**
2. **Les documents CAO ne peuvent pas être cassifiés**
3. Windchill s'appuie sur un **arbre de classification**
4. L'arbre de classification est composé de **noeuds père** et **fils**
5. **Il est possible de créer une arborescence visuelle grâce à catalogue**
6. A chaque noeud de l'arbre peuvent être ajoutés des **attributs de classification**
7. les objets classifiés héritent des attributs de classification du **noeud dans lequel ils sont positionnés**
8. L'objectif est :
	- Mieux gérer le travail collaboratif
	- Eviter l'introduction de composants existants
	- Améliorer la recherche d'objets
	- De systématiser la classification des objets





