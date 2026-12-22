
# Liste des livrables finaux — Projet API Fil Rouge

## 1. Code source du projet

**_Contenu dans API_Code_Source_**

- Projet complet Node.js / Express.js avec architecture claire et modulaire
    
- Routes RESTful respectant les conventions HTTP (CRUD complet)
    
- Fichiers de configuration :
    
    - `.env` (non versionné)
        
    - `.env.example` (modèle public)
        
    - `.gitignore` (incluant node_modules, .env, etc.)
        
- Middleware de gestion des erreurs et de la sécurité
    
- Gestion des logs (morgan ou winston selon choix)
    

---

## 2. Authentification et autorisation

**_Contenu dans API_Auth_System_**

- Endpoints d’authentification :
    
    - `/auth/register` ou `/auth/signup`
        
    - `/auth/login` ou `/auth/signin`
        
    - `/auth/logout`
        
    - `/auth/refresh`
        
- Sécurité : hashage des mots de passe (bcrypt), stockage des tokens JWT
    
- Middleware d’autorisation avec **RBAC (Role-Based Access Control)**
    
    - Exemple : `admin` peut supprimer un utilisateur, `user` non
        

---

## 3. Documentation technique

**_Contenu dans API_Documentation_**

- **Swagger (swagger-ui-express)** :
    
    - Définition de toutes les routes CRUD et Auth
        
    - Informations sur les paramètres, statuts HTTP et schémas de réponse
        
    - Documentation de l’authentification (header Bearer token)
        
- **Commentaires internes** :
    
    - Uniquement sur les fonctions clés (auth, middleware, logique métier)
        

---

## 4. Tests unitaires

**_Contenu dans API_Tests_**

- Tests avec **Jest** (ou Mocha/Chai)
    
- Cible : logique métier utilisateur (authentification, autorisation, validations)
    
- Objectif : **>80 % de couverture de code**
    
- Rapport de couverture accessible dans `/coverage/`
    
- Script `npm test` intégré dans le `package.json`
    

---

## 5. API tierce intégrée

**_Contenu dans API_Tierce_**

- Intégration d’une API externe (ex. API gouvernementale des adresses, OpenWeather, etc.)
    
- Endpoint exemple : `/address/search?query=...`
    
- Traitement et formatage des données reçues avant réponse au client
    

---

## 6. Documentation projet (README.md)

**_Contenu dans API_README_**

Le fichier **README.md** doit contenir :

- Présentation du projet et objectifs pédagogiques
    
- Stack technique et prérequis
    
- Guide d’installation et de lancement :
    
    - `npm install`
        
    - `npm run dev` ou `npm start`
        
- Description des principales routes (CRUD + Auth)
    
- Méthodes de test (Postman, CURL, Jest)
    
- Lien vers la documentation Swagger
    
- Crédits / auteurs du projet
    
- Licence du projet
    

---

## 7. Licence open source

**_Contenu dans API_Licence_**

- Fichier `LICENSE` à la racine du projet
    
- Choix via [https://choosealicense.com](https://choosealicense.com/)
    
- Type recommandé : **MIT** ou **Apache 2.0**
    

---

## 8. Supports pour la soutenance orale

**_Contenu dans API_Presentation_Orale_**

- **Présentation PowerPoint ou PDF** :
    
    - Objectifs du projet
        
    - Technologies utilisées
        
    - Architecture et schéma de données
        
    - Démonstration du CRUD et de l’authentification
        
    - Extrait de Swagger et tests Postman
        
    - Résultats des tests unitaires
        
    - Conclusion et perspectives d’évolution
        
- **Démonstration en direct (ou enregistrée)** :
    
    - Lancement du serveur
        
    - Test d’un endpoint CRUD
        
    - Authentification / autorisation en action
        
    - Visualisation Swagger ou Postman
        
- **Script oral préparé** (facultatif mais recommandé) :
    
    - Présentation en 5 à 7 minutes
        
    - Structure :
        
        1. Contexte et objectif du projet
            
        2. Choix techniques
            
        3. Fonctionnalités principales
            
        4. Sécurité et tests
            
        5. Conclusion et axes d’amélioration
            

---

## 9. Repository GitHub public

**_Contenu dans API_GitHub_**

- Code source complet et propre
    
- Branches claires (`main`, `dev`, etc.)
    
- Historique de commits cohérent et commenté
    
- Lien du repository à transmettre à l’évaluateur
    

---

## 10. (Optionnel) Livrables bonus

**_Contenu dans API_Bonus_**

- **Dockerfile** et `docker-compose.yml` (si containerisation mise en place)
    
- **CI/CD GitHub Actions** pour automatiser tests et déploiement
    
- Hébergement démo (Render / Railway / Vercel / Fly.io)
    
- Postman Collection exportée (`.json`) pour faciliter les tests de l’évaluateur
    
