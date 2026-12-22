

| Ordre | Mission                       | Etat | Description                                                                                                                                                                                                                                                                                                       | Date de Validation |
| ----- | ----------------------------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| 1     | Installer le poste de dev     | FAIT | Si en duo, sur deux postes                                                                                                                                                                                                                                                                                        | 20-10-2025         |
| 2     | Définir les ressources        | FAIT | Les faire valider                                                                                                                                                                                                                                                                                                 | 20-10-2025         |
| 3     | Instancier le projet          | FAIT | Pensez à créer le répository git public ou auquel je peux avoir accès                                                                                                                                                                                                                                             | 20-10-2025         |
| 4     | Endpoints CRUD des ressources | FAIT | Pensez à respecter REST et les bons codes HTTP de retours                                                                                                                                                                                                                                                         | 21-10-2025         |
| 5     | Tester le bon fonctionnement  | FAIT | A l'aide de Postman ou CURL                                                                                                                                                                                                                                                                                       | 21-10-2025         |
| 6     | Déposer l'URL du répository   | FAIT | Avant la prochaine séance                                                                                                                                                                                                                                                                                         | 20-10-2025         |
| 7     | Mettre en place .env          | FAIT | Pour y mettre les secrets (salt, port, ...) pensez à faire un .env.example                                                                                                                                                                                                                                        | 21-10-2025         |
| 8     | Authentification              | FAIT | - Pensez à utiliser les access et refresh token ou un fédérateur d'identité (utilisez .env)<br>		- /auth/login ou /auth/signin<br>		- /auth/register ou /auth/signup<br>		- /auth/logout<br>		- /auth/refresh<br>	- Gestion du mot de passe sécurisée<br>	- Gestion de session grâce aux access et refresh tokens | 21-10-2025         |
| 9     | Autorisation                  | FAIT | - Faire au moins une route sur laquelle faire du RBAC<br>	- ex: un admin qui banni un user, un user n'aillant pas le rôle d'admin ne peux faire cette action                                                                                                                                                      | 24-10-2025         |
| 10    | Swagger                       | FAIT | Mettre en place le Swagger, sans oublier l'authentification                                                                                                                                                                                                                                                       | 24-10-2025         |
| 11    | Commenter                     | FAIT | Uniquement les fonctions et classes nécessaires                                                                                                                                                                                                                                                                   | 10-11-2025         |
| 12    | README.md                     | FAIT | - Ecrire un fichier README.me qui:<br>		-> décrit l'API<br>		-> explique comment lancer l'API<br>		-> comment tester l'API                                                                                                                                                                                        | 10-11-2025         |
| 13    | Tests Unitaires               | FAIT | >80% couvertures sur fichiers contenant la logique métier concernant les utilisateurs                                                                                                                                                                                                                             | 10-11-2025         |
| 14    | API Tierce                    | FAIT | Implémenter une API tierce, par exemple l'API du gouvernement des adresses                                                                                                                                                                                                                                        | 10-11-2025         |
| 15    | Licence                       | FAIT | Ajouter une licence à son API, utiliser <br>http://choosealicense.com/                                                                                                                                                                                                                                            | 10-11-2025         |
| 16    | Mise en cache                 | FAIT | Mettre en place un système cache mémoire et sa stratégie de rafraîchissement                                                                                                                                                                                                                                      |                    |
| 17    | Load testing                  |      | Trouver le temps moyen de réponse d’une requête par seconde, 5 requêtes par seconde et 10 requête par seconde sur 5min.                                                                                                                                                                                           |                    |
| 18    | Stress testing                |      | Trouver combien de requête par seconde fait cracher l’API.                                                                                                                                                                                                                                                        |                    |

Objectifs : faire des attaques avec l’outil Open Source Vegeta sur un endpoint GET et générer des rapports à analyser. Format de rendu : document analysant les résultats d’attaque Vegeta avec images des rapports.
- Load testing
	- Trouver le temps moyen de réponse d’une requête par seconde, 5 requêtes par seconde et 10 requête par seconde sur 5min.
- Stress testing
	- Trouver combien de requête par seconde fait cracher l’API.

Les notes la semaine prochaine
- jusqu'à dimanche 16 novembre


Prochain palier, je dois choisir entre les deux paliers suivants :
- Soit Pagination : Mettre en place un système de pagination sur une route GET ALL
- Soit mise en cache : Mettre en place un système cache mémoire et sa stratégie de rafraîchissement
Dit moi qu'est-ce que je dois choisir qu'est-ce qui est le plus simple çà mettre en place, et pourquoi



Diapo 5

| User Roles | Actions       |
| ---------- | ------------- |
| Admin      | CRUD All      |
| User       | CRUD Own Only |
| Guest      | Read Only     |

Diapo 6

| VERB   | PATH       | CODE |
| ------ | ---------- | ---- |
| GET    | /items     | 200  |
| POST   | /items     | 201  |
| PUT    | /items/:id | 200  |
| DELETE | /items/:id | 204  |


Diapo 12
[✔] Fonctionnelle
[✔] Sécurisée
[✔] Testée
[✔] Documentée
[✔] API Tierce intégrée



---



Voici **l’ordre idéal et structuré** pour mettre en place ton site de rencontre depuis zéro avec les technologies que tu as listées.  
Je te donne **l’ordre logique**, **les étapes concrètes**, et **ce que tu dois faire à chaque étape**.

---

# ✅ **1. Initialisation du projet**

### 🎯 Objectif : Créer la base de ton projet Node + Git

#### Actions :

1. Crée un dossier projet :
    
    ```bash
    mkdir blendora-backend
    cd blendora-backend
    ```
    
2. Initialise npm :
    
    ```bash
    npm init -y
    ```
    
3. Initialise Git + premier commit :
    
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```
    

---

# ✅ **2. Installer les dépendances de base**

### 🎯 Objectif : Mettre en place Express, dotenv, sécurité, tests

```bash
npm install express dotenv bcrypt jsonwebtoken
npm install --save-dev nodemon jest supertest
```

👉 _Nodemon servira au développement chaud._

---

# ✅ **3. Configurer l’architecture du projet**

### 🎯 Objectif : Créer une structure claire, maintenable et scalable

**Structure recommandée :**

```
/blendora-backend
│── /src
│   ├── /config
│   │    └── db.js
│   ├── /controllers
│   ├── /middlewares
│   ├── /models
│   ├── /routes
│   ├── /services
│   ├── app.js
│── /tests
│── .env
│── package.json
```

---

# ✅ **4. Mettre en place Express**

### 🎯 Objectif : Créer l’API de base + un endpoint test

Dans `src/app.js` :

```js
const express = require("express");
require("dotenv").config();

const app = express();
app.use(express.json());

app.get("/", (req, res) => {
  res.json({ message: "API Blendora opérationnelle !" });
});

module.exports = app;
```

Dans `server.js` :

```js
const app = require("./src/app");
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => console.log(`API running on port ${PORT}`));
```

---

# ✅ **5. Configurer la base de données**

### 🎯 Objectif : connecter ton API à ton SGBD (MySQL, PostgreSQL, MongoDB au choix)

⚠️ Tu n’as pas mentionné la BD mais pour un site de rencontre : **PostgreSQL conseillé**.

Exemple avec **pg** :

```bash
npm install pg pg-hstore sequelize
```

Créer `src/config/db.js` :

```js
const { Sequelize } = require("sequelize");

const sequelize = new Sequelize(process.env.DB_URL, {
  dialect: "postgres"
});

module.exports = sequelize;
```

---

# ✅ **6. Création du système d’authentification**

### 🎯 Objectif : Inscription / login / JWT

Étapes :

1. **Créer un modèle User**
    
2. **Créer un service user** (hash password avec bcrypt)
    
3. **Créer un contrôleur Auth**
    
4. **Créer les routes `/auth/register` et `/auth/login`**
    
5. **Créer un middleware de vérification JWT**
    

---

# ✅ **7. Mettre en place Swagger**

### 🎯 Objectif : Documenter automatiquement ton API

```bash
npm install swagger-ui-express swagger-jsdoc
```

Créer un fichier config et ajouter la doc pour chaque route :

Route : `/documentation`

---

# ✅ **8. Créer les fonctionnalités du site de rencontre**

### 🎯 Objectif : Développer les features cœur du produit

Fonctionnalités prioritaires :

### 🔹 **Utilisateurs**

- Profil
    
- Photos
    
- Préférences
    
- géolocalisation
    
- bio, centres d'intérêts
    

### 🔹 **Système de match**

- swipe / like / dislike
    
- algorithme de compatibilité
    

### 🔹 **Messages**

- chat en temps réel (optionnel => Socket.io plus tard)
    

### 🔹 **Sécurité**

- vérification email
    
- limitation des requêtes
    

---

# ✅ **9. Tester l’API**

### 🎯 Objectif : S’assurer que tout fonctionne

Utilise :

- **Postman**
    
- **cURL**
    
- **Jest + Supertest** pour tests auto
    

Exemple test d'une route :

```js
const request = require("supertest");
const app = require("../src/app");

test("GET /", async () => {
  const res = await request(app).get("/");
  expect(res.statusCode).toBe(200);
});
```

---

# ✅ **10. Documentation & versioning**

### 🎯 Objectif : Écrire le README, pousser sur GitHub

Commandes :

```bash
git add .
git commit -m "Base API + Auth"
git branch -M main
git remote add origin <url>
git push -u origin main
```

---

# 🧨 Résumé : ordre exact des étapes

Voici la version courte :

1. **Créer projet + npm init + Git**
    
2. **Installer dépendances**
    
3. **Architecture du projet**
    
4. **Configurer Express**
    
5. **Mettre en place la base de données**
    
6. **Créer l’authentification (bcrypt + JWT)**
    
7. **Faire les routes principales (users / match / messages)**
    
8. **Mettre Swagger**
    
9. **Tester Postman + Jest**
    
10. **Documenter + push GitHub**
    

---

# 🎁 Tu veux quoi ensuite ?

Je peux te produire :

✔️ _Le diagramme d’architecture Flowchart_  
✔️ _Un tableau Notion prêt à importer_  
✔️ _La checklist Dev complète_  
✔️ _Un README.md complet_  
✔️ _La structure de dossiers générée automatiquement_

Dis-moi ce que tu veux !