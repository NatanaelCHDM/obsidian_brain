
- [[DAP_consignes]]
	
- [[DAP_notation]]
	
- [[DAP_suivi]]
	
- [[DAP_laboratoire]]

# Définition du projet

- Synthèse
	Le projet **API Fil Rouge** consiste à concevoir et développer une **API RESTful** complète en **Node.js / Express.js**, appliquant les bonnes pratiques de la programmation serveur.  
	Cette API permettra de **gérer des ressources via des endpoints CRUD**, tout en intégrant un **système d’authentification et d’autorisation sécurisé** basé sur JWT.  
	Elle sera **documentée avec Swagger**, **testée unitairement** et **hébergée sur GitHub** avec un **README complet** et une **licence open source**.  
	L’objectif est de démontrer la **maîtrise des fondamentaux du développement back-end**, de la conception jusqu’à la documentation et la maintenabilité de l’application.

## Objectif général

L’objectif de ce projet est de **concevoir, développer et documenter une API RESTful** complète, en appliquant les bonnes pratiques du développement back-end moderne.  
Ce projet fil rouge a une **finalité pédagogique** : il vise à permettre aux étudiants de **maîtriser progressivement toutes les étapes clés de la création d’une API**, depuis la conception des ressources jusqu’à la mise en œuvre de l’authentification, la documentation et les tests unitaires.

L’API devra être fonctionnelle, maintenable, testée, et conforme aux principes de **REST** et aux **standards HTTP**.  
Bien que l’ajout d’une interface graphique soit possible, il ne sera **pas évalué** : l’accent est mis exclusivement sur la **logique serveur**, la **structure du code** et la **qualité de la documentation**.

---

## Contexte technique

Le projet s’appuie sur un environnement **JavaScript/Node.js**, avec le framework **Express.js** pour la gestion du serveur et des routes.  
Les principaux outils utilisés seront :

- **Node.js & npm** : environnement d’exécution et gestionnaire de dépendances
- **Express.js** : framework minimaliste pour la création d’API
- **dotenv** : gestion sécurisée des variables d’environnement
- **bcrypt** : chiffrement des mots de passe
- **jsonwebtoken (JWT)** : gestion de l’authentification par tokens
- **Postman / cURL** : tests et validation des endpoints
- **Swagger** : documentation automatique des routes
- **Jest** (ou Mocha/Chai) : tests unitaires
- **GitHub** : hébergement et suivi de version du projet

---

## Objectifs pédagogiques

Ce projet permet de développer et de valider les compétences suivantes :

1. **Concevoir une architecture REST** cohérente et respectant les conventions HTTP.    
2. **Implémenter un CRUD complet** (Create, Read, Update, Delete) sur des ressources définies. 
3. **Gérer l’authentification et l’autorisation** des utilisateurs via JWT (gestion des rôles et droits d’accès).
4. **Sécuriser l’API** : gestion des mots de passe, stockage des secrets dans des fichiers `.env`, validation des entrées.
5. **Documenter et tester** l’API pour assurer sa maintenabilité et sa qualité logicielle. 
6. **Intégrer une API tierce**, afin de montrer la capacité à interagir avec d’autres services.
7. **Collaborer avec Git et GitHub**, en respectant les bonnes pratiques de versioning et de documentation.    

---

## Périmètre fonctionnel

L’API devra comporter :

- Au moins **une ressource principale** (ex : `users`, `tasks`, `products`, `posts`…), définie et validée avant développement.
- Un ensemble complet de routes CRUD pour cette ressource.
- Un **système d’authentification sécurisé** avec gestion des tokens (access et refresh).
- Un **système d’autorisation (RBAC)** permettant à certains rôles (ex : admin) d’effectuer des actions restreintes.
- Des **tests unitaires** couvrant la logique métier à plus de 80 %.
- Une **documentation Swagger** claire et interactive.
- Un **README.md** détaillant la mise en place, les routes disponibles, et les méthodes de test.
- Une **licence open source** ajoutée à la racine du projet.    

---

## Vision du projet

Ce projet servira de **référence pour la suite de la formation** et comme base technique pour tout autre développement d’API ou d’application full-stack.  
L’objectif n’est pas seulement d’obtenir une API fonctionnelle, mais de **maîtriser les fondements du développement back-end professionnel** :  
architecture modulaire, sécurité, maintenabilité, documentation, tests et respect des standards.

L’API fil rouge doit ainsi refléter :

- Une **bonne structuration du code**, claire et réutilisable ;    
- Une **documentation accessible**, utile à tout futur développeur ou examinateur ; 
- Une **mise en œuvre rigoureuse** des principes REST, pour un comportement prédictible et cohérent.

---

## Résultat attendu

En fin de projet, l’étudiant(e) doit livrer :

- Une **API opérationnelle** démarrable localement via une simple commande `npm run dev`.
- Un **référentiel GitHub** public ou partagé, contenant :
    - Le code source commenté.
    - Le fichier `.env.example`.
    - La documentation Swagger.
    - Le README complet.
    - Les tests unitaires.
    - Une licence.

Ce livrable constituera une **preuve de compétence technique**, démontrant la capacité à concevoir et livrer une API REST conforme aux standards actuels du développement web.


# Initialisation

- [[DAP_livrable_finaux]]
- [[DAP_cahier_des_charges]]
- [[DAP_etude_existant]]
- Diagramme de GANTT

# Diagrammes et schémas

- [[DAP_diag_contexte]]
- [[DAP_diag_sequence]]
- [[DAP_modele_donnees]]
- [[DAP_visualisations]]





# learn_box_api - Projet Node.js

  

## Installation

  

1. Cloner le dépôt :

```bash

git clone https://github.com/NatanaelCHDM/learn_box_api.git

```

  

2. Installer les dépendances

```bash

cd learn_box_api

npm install

npm install bcrypt jsonwebtoken dotenv

npm install swagger-ui-express swagger-jsdoc
  

```

  

3. Créer un fichier .env à partir du .env.example et renseigner tes secrets.

  

4. Lancer le serveur :

```bash

node src/index.js

```

  
  
  
  

## Étapes Git de base

  

1. Initialiser le repo local si ce n’est pas déjà fait :

  

```bash

git init

git add .

git commit -m "Initial commit"

```

