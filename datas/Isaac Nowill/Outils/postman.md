---
Sujet: "Jeudi du Savoir : Postman"
Type: Formation
Date: 2025-12-11T12:00:00
Source: Christophe DOUET
Context: 4CAD Group
Persona:
tags:
---




---
organisation: 4CAD Group
programme: "Formation interne : Jeudi du Savoir"
titre: Postman – Plateforme de développement pour centraliser et organiser les tests
type: formation
intervenant: Christophe DOUET
date: [11-12-2025 17:00-18:00]
niveau: intermédiaire
lieu: Agence / Présentiel
tags:
  - classe
  - formation
  - tech
  - postman
  - JDS
objectif: Comprendre la structure des workspaces, des environnements et de l'automatisation dans Postman.
---


# 📚 Jeudi du Savoir — Formation interne  
**Intervenant : Christophe DOUET**  
**Structure : 4CAD Group**  
**Date : 11 décembre 2025 — 17h à 18h**

---

# 🎯 Objectif de la plateforme
Plateforme de développement permettant de **centraliser et organiser tous les tests** autour des requêtes :

- Organisation et exécution des requêtes, **sur n'importe quel service**  
- Possibilité de créer **des simulations de réponses (Mock) pour les tiers**  
- Ajout possible : **tests, web services, scripts**  
- Mise en place de **contextes de test** complets

La première notion clé : **le Workspace**

---

# 🧩 Notions fondamentales

## 1. Workspace
Le *workspace* est l’espace de travail principal. Il englobe :

- Des **collections**
- Des **environnements**
- Des **variables**
- Un **serveur de simulation (mock server)**

Il peut être **lié à un repository GIT**.

### Organisation typique :
- Par **client** ou **projet**
- Puis par **environnement** (dev, test, thème…)
- Puis par **collection**
- Puis par **variables** (globales → environnement → collection → requête)

---

## 2. Environnements de travail
Permettent de définir les variables utilisées dans les requêtes.

Environnements typiques :
- **Développement**
- **Tests**

---

## 3. Collections
Regroupent et organisent les requêtes selon le besoin, par :
- Application
- Flux
- Étape métier
- Interface

---

# ⭐ Bonnes pratiques

## Workspace & Organisation
- Créer **un workspace par client ou projet**
- Organiser **par endpoint** pour bénéficier des variables associées
- Noms explicites
- Anticiper ce qui doit être partagé avec un **tiers consommateur**
- Organiser selon le **flux** et la **logique métier**
- Structurer en fonction du **déroulement de la recette**
- Nommer **chaque requête de manière explicite**

---

# 🔧 Variables

Permettent de stocker des valeurs réutilisables, et d’éviter les valeurs « en dur ».

## Scope des variables :
- **Globales** → pour tout le workspace  
- **Environnement** → pour toutes les collections  
- **Collection** → pour les requêtes de la collection  
- **Locales** → pour la requête courante  

➡️ Le **scope le plus précis** est prioritaire.

## Variables dynamiques
- Définies via **JS**
- Exécutées **avant ou après** une requête
- Peuvent être créées à tous les niveaux de scope  
- Un **agent IA intégré** peut générer du code automatiquement

### Bonnes pratiques
- Nommage homogène  
- Masquer les variables sensibles  
- Identifier les **variables de données**

---

# 🌐 Requêtes API

Types normés :
- **SOAP**
- **REST**
- **GraphQL**

Chaque requête comporte :
- Type HTTP (GET, POST, PUT…)
- URL (serveur + ressource)
- Paramètres
- Paramétrage
- Headers
- Body

---

## Exemples & cas d’usage
Chaque requête peut inclure :
- des **exemples d’utilisation**
- des **cas d’erreur**
- des scénarios particuliers

But : aider le **tiers consommateur** à comprendre les usages possibles.

---

# 🔁 Séquences de tests
Permet :

- D’enchaîner plusieurs requêtes
- D'exécuter périodiquement un ou plusieurs appels
- D’obtenir un **statut global** (Succès / Échec)
- De vérifier :
  - Code HTTP
  - Corps de réponse
  - Valeurs particulières

Un **script post-réponse** permet de valider ces éléments et de déterminer le résultat global.

---

# 📝 Notes personnelles
*(Ajoute ici tes remarques ou choses à retenir)*


Structure : 4CAD Group (entreprise)
Série : Formation interne : JEUDI DU SAVOIR
Intervenant : Christophe DOUET
11/12/2025 - 17h/18h

plateforme de développement qui permet de centraliser les tests autour des requetes

organiser et executer les requetes
sous n'importe quel service

des simulations de réponses pour les tiers
on peut aller jusqu'à ajouter des tests, des web services

mettre en place un contexte

la première notion c'est le work place

- on l'organise par client ou par projet
- puis, la notion d'environnement, l'env du travail, le cas classique (par solution, par utilisateur, par thème)
- puis des collections (par application, par flux)
- puis par variables (globales, environnement, collection requète)

le workspace permet de définir un espace de travail qui englobe :
- des collections
- des environnements
- des variables
- un serveur de simulation (mock server)

il est possible de lier un workplace avec un repository GIT


Les environnements de travail :
- developpement
- tests
ça te permet de définir des variables utilisables dans les requetes

La collection
qui permet de regrouper des requetes et de les organiser selon la situation


Les bonnes pratiques :
- a minima, créer un workspace par client ou projet
- par Endpoint pour beneficier des variables de connexion correspondantes
- nms explicites
- anticiper ce que vous allez partager avec le tiers consommateur
- organiser la collection par rapport au flux et à la logique de l'interface
- orienter votre organisation de collection par raport au déroulement de la recette (flux par flux, étapes par étapes...)
- Nommer chaque requete de façon explicite, une interface un peu évoluée comportera de nombreux web services

Variables
permet de stocker des valeurs réutilisables à différets niveaux
utiliser pour éviter de définir les valeurs en dur
- Variables - Scope
	- Variables Globale (pour tout le workspace)
	- Variable d'Environnement (pour toute les collections)
	- Variable de collection (pour toutes les requetes de la collection)
	- variable Locale (pour la requête)
- pour une variable donnée, c'est le scope le plus précis qui est prioritaire

- Variable - Dynamique
	- définition de la variable dynamiquement grâce à du code JS
		- défini au niveau collection ou requête
		- executer avant ou après une requete
		- créer sur les 4 niveaux de scope
- Un agent IA embarqué permet de vous assister pour produire un exemple de code automatiquement

- Variables - Bonnes pratiques
	- homogènes dans le nommage
	- masques les variables sensibles
	- variables de données

Requêtes - API

requete est normée selon un type : Soap, REST, GraphQL
chaque requete est constituée de différentes rubriques
- http (Get, Put, Post...)
- l'url d'appel de la requete (serveur + ressource
- une definition des param_tres associées à la requete
- un paramètrage
- un header
- un body

Requete - Fourniture d'exemples avec cas d'usage
pour chaque requete vous pouvez définir des exemples d'utilisation
l'objectif est d'aider le tiers consommateur à comprendre les différets cas d'utilisation de votre API, y compris les différents cas d'erreur

Séquence de tests
ce qui peut être intéressant : enchainer les requetes périodiquement, éxecuter une ou plusieurs requetes en ayant un statut global de retour (Succès ou Erreur) en recherchant des informations de retour :
- le code réponse HTTP
- ...
un script post-reponse permet de tester l'information de retour souhaitée et ainsi orienter le resultat global de la requete (succès ou erreur)



Postman dispose d'un éditeur Markdown et WYSIWYG, afin que vous puissiez compléter la documentation manuellement

Les Mocks Serveur : un serveur simulé
mais pk simuler ?
- optimiser le planning : les travaux
ça veut dire qu'on va pouvoir simuler l'appel de WS Front End sans avoir de Back End en place.

un serveur mock associé :
- une collection
- un environnement
Une url sera généré et pourra être utilisé en substitution de celle du futur serveur

le principe sera de fournir dans le header de la requête appelante une clé "x-mock-response-name" qui sera utilisée pour rechercher l'exemple qui correspond sur la base du nom de l'exemple
ainsi, quelque soit les paramètres d'appels, ce sera le flux de retour prédéfini qui sera retourné
