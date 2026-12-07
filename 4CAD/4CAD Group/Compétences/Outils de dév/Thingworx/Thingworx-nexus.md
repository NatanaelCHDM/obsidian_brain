- [[source-thingworx]]
	
- [[install_TWX_local]]
	
- [[commit_TWX]]



# Introduction à Thingworx 9+

Objectif :
- Utiliser ThingWorx comme plate-forme de développement​
- Créer des formes d'objet (Things), des modèles d'objet (Thing Shapes) et des objets (Thing Templates)​
- Utiliser des propriétés, des services, des événements et des abonnements​
- Comprendre les différentes méthodes d'acquisition de données externes​
- Utiliser des formes de données, des tableaux de données, des flux et des flux de valeur​
- Créez des applications composites à l'aide de widgets, de services et d'événements.​
- Comprendre et appliquer les fonctionnalités de sécurité​
- Créer un tableau de bord utilisateur


# Introduction à Thingworx 
## 1. Composer

Le menu 
 
![[Pasted image 20251008124100.png]]

## 2. Connexion Utilisateur

Utilisez les paramètres suivants lorsque vous nommez des entités ThingWorx :​
- Aucun caractère spécial, espace ou numéro de début n'est autorisé.​
- Les chiffres dans ou à la fin du nom sont autorisés.​
- Les traits d'union, les traits de soulignement et les espaces sont les seuls caractères spéciaux acceptables.​
- Les noms ne sont pas sensibles à la casse. ThingWorx est identique à thinGworX.​
- Les noms doivent être uniques dans toutes les entités ThingWorx.​
- Les noms d'utilisateur constituent un cas particulier ; Toute adresse e-mail valide est autorisée.​

Vous pouvez créer de nouveaux users, et ajouter des users à un projet.

## 3. Utilitaires d'importation et d'exportation

**Les conseils suivants vous aideront à créer une procédure d’importation/exportation fluide.​**
- Marquez vos entités pour les rendre faciles à regrouper et à importer/exporter ensemble.​
- Stockez les fichiers d'exportation dans le système de contrôle du code source.​
- L'importation écrase les entités et les données existantes sans avertissement.​
- Si vous utilisez PostgreSQL, une importation/exportation complète d'une base de données peut être plus simple qu'une importation/exportation complète basée sur ThingWorx Composer.​

Cependant, ThingWorx Composer sera toujours plus simple pour les exportations partielles.​
- Importez les utilisateurs, les groupes et les organisations séparément.​
- Importez dans l'ordre suivant :​
	1. Extensions​
	2. Utilisateurs​
	3. Groupes​
	4. Organisations​
	5. Entités​
	6. Données​
- L'entité importe des objets modélisés par charge dans ThingWorx, tels que des objets.​
- Les importations de données chargent les tables et les lignes liées à ces entités, telles que les données de flux et les lignes des tables de données.​

## 4. Les extensions

### Acquisition d'extensions
ThingWorx est extensible via deux types d’**extensions** :
- **Côté serveur** : entités personnalisées (dans Composer)
- **Côté client** : widgets personnalisés (dans Mashup Builder)  
    ➡️ Extensions fournies sous forme de fichiers **.zip**
Vous pouvez :
- **Créer vos propres extensions** (avec le SDK)
- **Télécharger des extensions pré-écrites** depuis plusieurs sources :

### Sources d’extensions et SDK

🔹 **Site de support ThingWorx**
	- SDK + extensions officielles PTC
    - [https://support.ptc.com/appserver/auth/it/esd/product.jsp?prodFamily=TWX](https://support.ptc.com/appserver/auth/it/esd/product.jsp?prodFamily=TWX)

🔹 **Site communautaire ThingWorx**
	- SDK + extensions R&D ThingWorx
    - [https://community.ptc.com](https://community.ptc.com/)

🔹 **ThingWorx Marketplace**
	- Autres extensions prêtes à l’emploi
    - [https://marketplace.ptc.com/](https://marketplace.ptc.com/)



## 5. Création de Model Tags
### Qu'est-ce que c'est ?​
- Une étiquette qui permet de regrouper, filtrer et trier les entités ThingWorx.​
- Les balises sont composées d'un vocabulaire et d'un terme de vocabulaire.​
	– Le vocabulaire définit des éléments d'un concept similaire.​
	– Les termes spécifient une instance plus petite et plus spécifique.​
	– Exemples de balises :​
- Vocabulaire : terme de vocabulaire​
- Couleurs : Bleu​
- Départements : Finances​

## 6. Création de Projets

## 7. Caractéristiques des Entités

ThingWorx fonctionne sur un modèle objet ou piloté par un objet, ce qui signifie que vous représentez votre processus en termes d’objets (Things) qui ont des propriétés et une logique métier.​
Les objets standard contiennent les propriétés suivantes :​
- Description​
- Projet​
- Nom​
- Message d'état​
- Mots clés (Tags)​
- Propriétés du modèle d'objet​
- Formes implémentées (après avoir ajouté un modèle d'objet)​
- Événement DataChange​
- Site standard de services et d'événements (disponible sur ThingWorx Community [TWC])

## 8. Formes d'Objets

### C'est quoi ?
Les formes d'objet définissent des propriétés, des services, des événements et des abonnements pour les objets qui implémentent la ThingShape.​

Tous les objets sont définis par des propriétés, des services, des événements et des abonnements ; par conséquent, les formes d’objets également contiennent les mêmes types de définition.​

## 9. Modèles d'Objets

## 10. Créer des Objets
## 11. ThingWorx REST API


## 12. Applications Composites








[[axis-thingworx_ex1]]


Requète IA :
MODULE 1 : INTRODUCTION À THINGWORX COMPOSER​
MODULE 2 : CONNEXION UTILISATEUR​
MODULE 3 : UTILITAIRES D'IMPORTATION ET D'EXPORTATION THINGWORX​
MODULE 4 : AJOUT D'EXTENSIONS POUR AMÉLIORER LES FONCTIONNALITÉS DE THINGWORX​
MODULE 5 : CRÉATION DE MODEL TAGS​
MODULE 6 : CRÉATION DE PROJETS​
MODULE 7 : CARACTÉRISTIQUES DES ENTITÉS​
MODULE 8 : FORMES D’OBJETS (THING SHAPES) ET PROPRIÉTÉS​
MODULE 9 : MODÈLES D’OBJETS (THING TEMPLATES)​
MODULE 10 : CRÉER DES OBJETS​
MODULE 11 : THINGWORX REST API​
MODULE 12 : APPLICATIONS COMPOSITES (MASHUPS)​
MODULE 13 : COLLABORER AVEC DES BLOGS ET DES WIKIS​
MODULE 14 : SERVICES​
MODULE 15 : CONSOMMER DES SOURCES D'INFORMATIONS EXTERNES​
MODULE 16 : FORMES DE DONNÉES (DATA SHAPES)​
MODULE 17 : PRÉSENTATION DE L’INFOTABLE​
MODULE 18 : CRÉATION DE REQUÊTES SQL ET DE COMMANDES SQL​
MODULE 19 : LIAISONS DE PROPRIÉTÉ ET VALEURS DE PROPRIÉTÉ​
MODULE 20 : ALERTES​
MODULE 21 : MODÈLES D'OBJETS PRÉDÉFINIS​
MODULE 22 : LES FLUX (STREAMS)​
MODULE 23 : OBJETS DE MINUTERIE PRÉDÉFINIES (TIMERS)​
MODULE 24 : CRÉATION DE BALISES DE DONNÉES (DATA TAGS)​
MODULE 25 : ENREGISTREMENT DES DONNÉES DANS LES FLUX​
MODULE 26 : LES FLUX DE VALEURS (VALUE STREAMS)​
MODULE 27 : LES DATA TABLES​
MODULE 28 : MANIPULATION DES INFOTABLES​
MODULE 29 : ÉVÉNEMENTS ET ABONNEMENTS (EVENTS & SUBSCRIPTIONS)​
MODULE 30 : RÉSEAUX (NETWORKS)​
MODULE 31 : TECHNIQUES DE CONNEXION ET DE LIAISON​
MODULE 32 : DÉPÔTS DE FICHIERS ET TRANSFERT DE FICHIERS​
MODULE 33 : MASTER​
MODULE 34 : MENUS​
MODULE 35 : MEDIA​
MODULE 36 : DÉFINITIONS DE STYLE​
MODULE 37 : DÉFINITIONS D'ÉTAT​
MODULE 38 : SURVEILLANCE (MONITORING)​
MODULE 39 : LOCALISATION​
MODULE 40 : UTILISATEURS​
MODULE 42 : CLÉS D'APPLICATION​
MODULE 43 : ORGANISATIONS​
MODULE 44 : SERVICES D’ANNUAIRE (DIRECTORY SERVICES)​
MODULE 45 : CONFIGURER LA SÉCURITÉ​
MODULE 46 : ORGANISATIONS ET VISIBILITÉ DES PARAMÈTRES​
MODULE 47 : TABLEAUX DE BORD (DASHBOARDS)​

​

​
​

​
​

​
# Sauv 1

// Pas d'input nécessaire ici
// Retour : STRING

var userThing = Users["Sebastien"]; // accès direct à ton utilisateur
var userName = userThing.name;      // nom du user
var language = userThing.language;  // langue du user

var dateValue = new Date();
var formattedDate = dateFormat(dateValue, "dd/MM/yyyy HH:mm");

result = "Bonjour " + userName + ", ton langage est " + language + " et on est le " + formattedDate;





# Sauv 2 

// Pas d'input nécessaire ici
// Retour : STRING

var userThing = Users["Sebastien"]; // accès direct à ton utilisateur
var userName = userThing.name;      // nom du user
var language = userThing.language;  // langue du user

var dateValue = new Date();
var formattedDate = dateFormat(dateValue, "dd/MM/yyyy HH:mm");

// CreateInfoTableFromDataShape(infoTableName:STRING("InfoTable"), dataShapeName:STRING):INFOTABLE(HelloDatashape)
let result = Resources["InfoTableFunctions"].CreateInfoTableFromDataShape({
    infoTableName: "InfoTable",
    dataShapeName: "HelloDatashape"
});

// HelloDatashape entry object
let newEntry = {
    message: undefined // STRING
};

