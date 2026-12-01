
# 📘 Cahier des charges — Projet Fil Rouge : Développement d’une API REST

---

## 1️. Présentation générale

### 1.1 Contexte du projet

Ce projet s’inscrit dans le cadre du module de développement back-end et a pour objectif d’**apprendre à concevoir, implémenter et documenter une API RESTful** à l’aide de **Node.js et Express.js**.  
L’approche est progressive et structurée : le projet est divisé en plusieurs phases (CRUD, Authentification/Autorisation, puis Maintenabilité).  
Il constitue un **projet fil rouge** : chaque séance enrichit la version précédente pour aboutir à une API complète, sécurisée et maintenable.

---

### 1.2 Objectif général

L’objectif est de développer une **API REST fonctionnelle et bien structurée**, respectant les bonnes pratiques du développement web moderne, notamment :

- Respect des **principes REST** (verbes HTTP, statuts, endpoints cohérents).
    
- Implémentation d’un **CRUD complet** sur une ou plusieurs ressources.
    
- Mise en place d’un **système d’authentification et d’autorisation** sécurisé.
    
- Ajout d’une **documentation Swagger**, de **tests unitaires**, et d’une **licence open source**.
    
- Livrable final : **une API opérationnelle, testée et documentée**, hébergée sur GitHub.
    

---

## 2️. Objectifs pédagogiques

Ce projet a pour vocation de permettre à l’étudiant de :

1. Concevoir et structurer une API REST professionnelle.
    
2. Manipuler un environnement Node.js et les dépendances npm.
    
3. Comprendre les mécanismes de sécurité (hash, JWT, rôles utilisateurs).
    
4. Documenter son API avec Swagger et un README complet.
    
5. Mettre en œuvre des tests unitaires avec une couverture supérieure à 80 %.
    
6. Utiliser Git et GitHub pour gérer les versions et la collaboration.
    
7. Présenter le projet de manière claire et professionnelle lors d’un oral.
    

---

## 3️. Périmètre fonctionnel

### 3.1 Fonctionnalités principales

L’API devra inclure :

- Un ou plusieurs **endpoints CRUD** pour une ressource principale (ex : `users`, `posts`, `products`, etc.)
    
- Des **routes d’authentification** :
    
    - `/auth/register` ou `/auth/signup`
        
    - `/auth/login` ou `/auth/signin`
        
    - `/auth/logout`
        
    - `/auth/refresh`
        
- Des **middlewares** de sécurité et d’autorisation (RBAC).
    
- Une **documentation Swagger** interactive.
    
- Des **tests unitaires** automatisés pour les fonctionnalités critiques.
    
- Une **intégration d’une API tierce** (ex : API gouvernementale d’adresses).
    

---

### 3.2 Fonctionnalités secondaires (optionnelles)

- Containerisation avec Docker.
    
- Déploiement en ligne (Render, Railway, Vercel, etc.).
    
- Mise en place d’un pipeline CI/CD.
    
- Export de collection Postman pour tests externes.
    

---

## 4️. Contraintes techniques

### 4.1 Technologies imposées

|Domaine|Outils / Technologies|
|---|---|
|Langage|JavaScript|
|Serveur|Node.js + Express.js|
|Authentification|bcrypt + JSON Web Token (JWT)|
|Documentation|Swagger (swagger-ui-express + swagger-jsdoc)|
|Tests|Jest ou Mocha/Chai|
|Versioning|Git + GitHub|
|Gestion des secrets|dotenv|
|API tierce|Libre, mais publique et documentée (ex : API.gouv.fr)|

---

### 4.2 Contraintes de sécurité

- Les secrets (JWT_SECRET, PORT, SALT_ROUNDS, etc.) doivent être stockés dans un fichier `.env` (non versionné).
    
- Un fichier `.env.example` doit être fourni pour les variables nécessaires.
    
- Les mots de passe doivent être **hachés** (bcrypt).
    
- Les tokens doivent être **renouvelables** (access + refresh).
    
- Les routes protégées doivent vérifier le rôle utilisateur.
    

---

## 5️. Architecture logicielle

L’API devra suivre une **architecture MVC (Model - View - Controller)** simplifiée ou modulaire, comprenant :

```
/src
  /models        → Définition des schémas de données
  /controllers   → Logique métier et gestion des requêtes
  /routes        → Définition des endpoints
  /middlewares   → Sécurité, validation, gestion des rôles
  /config        → Connexion DB, variables d’environnement
  /tests         → Tests unitaires
  app.js         → Point d’entrée de l’application
```

---

## 6️. Livrables attendus

### 6.1 Livrables techniques

- Code source complet sur **GitHub** (public ou partagé avec l’évaluateur)
    
- Fichiers :
    
    - `.env.example`
        
    - `.gitignore`
        
    - `package.json`
        
    - `README.md`
        
    - `LICENSE`
        
    - Swagger configuré (`/docs`)
        
    - Tests unitaires (rapport de couverture >80%)
        

### 6.2 Livrables documentaires

- **README complet** : présentation, installation, utilisation, routes, tests, licence.
    
- **Swagger** : documentation technique interactive.
    
- **Cahier des charges** (présent document).
    
- **Supports de présentation orale** (PowerPoint ou PDF).
    

### 6.3 Livrables oraux

- Présentation du projet (~5–7 minutes) :
    
    1. Contexte et objectifs
        
    2. Architecture et choix techniques
        
    3. Démonstration CRUD + Auth
        
    4. Sécurité et tests unitaires
        
    5. Conclusion et perspectives
        

---

## 7️. Planning prévisionnel

|Phase|Contenu|Livrable attendu|Durée estimée|
|---|---|---|---|
|Phase 1|Installation + CRUD|Ressource fonctionnelle testée|1 semaine|
|Phase 2|Authentification + Autorisation|Routes /auth et middleware RBAC|1 semaine|
|Phase 3|Maintenabilité + Tests + Docs|Swagger + README + Tests + Licence|1 semaine|
|Soutenance|Présentation orale + démo|Slides + démonstration live|1 séance|

---

## 8️. Critères d’évaluation

|Critère|Points|
|---|---|
|API REST fonctionnelle|2 pts|
|Bon usage des verbes et codes HTTP|2 pts|
|Messages d’erreurs clairs et pertinents|2 pts|
|Système d’authentification complet|2 pts|
|Système d’autorisation fonctionnel|2 pts|
|**Total**|**/10 pts**|

**Bonus possibles** : documentation Swagger exemplaire, couverture de tests >90%, CI/CD ou hébergement déployé.

---

## 9️. Gestion de version et collaboration

- Utilisation de **Git** pour le suivi du développement.
    
- Commit messages clairs et réguliers (`feat`, `fix`, `refactor`, `test`, etc.).
    
- Gestion possible du projet en duo, avec répartition claire des rôles :
    
    - **Développeur 1** : modèle + contrôleurs
        
    - **Développeur 2** : routes + sécurité + tests
        

---

## Conclusion

Ce cahier des charges formalise les **attentes techniques, pédagogiques et livrables** du projet “API Fil Rouge”. Il constitue la feuille de route à suivre pour mener à bien le développement d’une **API professionnelle**, respectant les principes de sécurité, de maintenabilité et de documentation. Le travail réalisé servira de **référence** pour la suite de la formation et pour tout futur projet d’API ou de back-end applicatif.
