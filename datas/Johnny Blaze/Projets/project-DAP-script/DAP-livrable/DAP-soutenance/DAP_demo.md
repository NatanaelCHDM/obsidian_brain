


Les points à corriger :
- Hasher le mot de passer avant de le passer en BDD
- Validation de mot de passe
- new user ne choisi pas son status
- swagger /v1/
- regarder la couverture des tests, pour demander au moins 80% de couverture
- partir sur la mise en cache
- préparer des démonstration
- API tierce, connais les datas

# L’API REST est fonctionnelle


1. L'API REST est fonctionnelle
2. Les verbes et code HTTP sont correctement utilisés
3. Les messages d’erreurs sont clairs
4. L’API a un système d’authentification
5. L’API a un système d’autorisation
6. L’API est documentée
7. L’API est testée
8. L’API est optimisée pour avoir de bonnes performances
9. L’API implémente une API tierce
10. L’API est implémentée (Postman, UI, curl ...)
Savoir expliquer et analyser son propre code

- ouvrir VS Code
- terminal : npm run start-dev
- Postman
- montrer db.json, quels enregistrements je vais utiliser pour commencer
- auths REGISTER rory/12345678
- auths LOGIN rory/12345678
	- je récupère le token et le copie
- essaie du CRUD qui sera refusé
- auths LOGIN natanael/12345678
	- je récupère le token et le copie
- essaie du CRUD qui sera accepté
- terminal : npm test -- --coverage



1. L’API implémente une API tierce
2. L’API est implémentée (Postman, UI, curl ...)
Savoir expliquer et analyser son propre code



Je rappelle l'arborescence :
- coverage
- node_modules
- public
	- index.html
- src
	- controllers
		- authsController.js
		- machinesController.js
		- usersController.js
	- data
		- db.json
	- middlewares
		- authenticate.js
		- authorize.js
	- routes
		- adresses.js
		- auth.js
		- machines.js
		- users.js
	- services
		- adresseService.js
	- swagger
		- swagger.js
	- app.js
	- index.js
- tests
- .env
- .env.example
- .gitignore
- LICENSE
- package-lock.json
- README.md






Ludo, deux réunions dans l'année, la première vers janvier, et la deuxième en fin d'année


eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwidXNlcm5hbWUiOiJuYXRhbmFlbCIsImxldmVsQWNjZXNzIjoiYWRtaW4iLCJpYXQiOjE3NjMwNTU4ODIsImV4cCI6MTc2MzA1Njc4Mn0.QuO0VCMUHAE2-AZEdrBCsI41xxKunrmrDPOE8SbYadg

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywidXNlcm5hbWUiOiJyb3J5IiwibGV2ZWxBY2Nlc3MiOiJ1c2VyIiwiaWF0IjoxNzYzMDU1OTgxLCJleHAiOjE3NjMwNTY4ODF9.ASCQQECewwjxCvaqroYK0tpoOFBt8vn3V_gLyvdwVok





## **Démo API REST fonctionnelle avec JWT**
### **Pré-requis**
- Serveur lancé : `node src/index.js` → écoute sur `http://localhost:3000`
- Postman ou Swagger UI ouverts
- Base de données temporaire vide (pour tester création utilisateur)
- Tu as déjà configuré `.env` avec `JWT_SECRET` et autres variables.
---
### **Étape 0️⃣ : Créer un utilisateur pour tester**
1. **POST /auth/register**
    - URL : `http://localhost:3000/auth/register`
    - Body JSON :
        ```json
        {
          "username": "demoUser",
          "password": "1234"
        }
        ```
    - **À montrer :** code HTTP `201 Created` et retour JSON de l’utilisateur créé.
    - **À dire :** “POST est utilisé pour créer une ressource. L’API renvoie un code 201 et la ressource nouvellement créée.”
---
### **Étape 1️⃣ : Se connecter pour obtenir le JWT**
1. **POST /auth/login**
    - URL : `http://localhost:3000/auth/login`
    - Body JSON :
        ```json
        {
          "username": "demoUser",
          "password": "1234"
        }
        ```
    - **À montrer :** code HTTP `200 OK` et retour JSON avec :
        ```json
        {
          "accessToken": "<JWT>",
          "refreshToken": "<JWT>"
        }
        ```
    - **À dire :** “L’utilisateur est authentifié et reçoit un token JWT, qui sera utilisé pour toutes les routes sécurisées.”
---
### **Étape 2️⃣ : Tester les routes sécurisées avec JWT**
- **Préparer :** dans Postman, ajouter dans l’onglet Authorization → Type `Bearer Token` → coller l’`accessToken`.
#### **2.1 GET /v1/users/:id**
- URL : `http://localhost:3000/v1/users/1`
- **Résultat attendu :** `200 OK` + JSON de l’utilisateur (sans mot de passe)
- **À dire :** “GET sert à récupérer des données, code HTTP 200 OK.”
#### **2.2 POST /v1/users**
- URL : `http://localhost:3000/v1/users`
- Body JSON :
    ```json
    {
      "username": "testUser",
      "password": "pass123",
      "levelAccess": "user"
    }
    ```
- **Résultat attendu :** `201 Created` + JSON utilisateur créé
- **À dire :** “POST sert à créer une ressource, code 201 Created.”
#### **2.3 PATCH /v1/users/:id**
- URL : `http://localhost:3000/v1/users/1`
- Body JSON :
    ```json
    {
      "username": "demoUserUpdated"
    }
    ```
- **Résultat attendu :** `200 OK` + JSON avec les modifications
- **À dire :** “PATCH met à jour partiellement une ressource.”
#### **2.4 DELETE /v1/users/:id**
- URL : `http://localhost:3000/v1/users/2`
- **Résultat attendu :** `204 No Content`
- **À dire :** “DELETE supprime la ressource. Le code 204 indique suppression réussie sans contenu.”
---
### **Étape 3️⃣ : Tester les erreurs et codes HTTP**
- **GET /v1/users/999**
    - Résultat attendu : `404 Not Found`
    - À dire : “Si la ressource n’existe pas, le serveur renvoie 404, cohérent avec REST.”
- **POST /v1/users** sans `username`
    - Résultat attendu : `400 Bad Request`
    - À dire : “Les validations sont en place, l’API retourne 400 pour les données invalides.”
---
### **Étape 4️⃣ : Tester les routes machines**
- **POST /v1/machines**
- **GET /v1/machines/:id**
- **PATCH /v1/machines/:id**
- **DELETE /v1/machines/:id**
- **POST /v1/machines/:id/access**
- Toujours avec le **Bearer token**.
- Montrer un exemple d’accès autorisé et refusé (`403`) pour l’accès aux machines.
---
### **Étape 5️⃣ : Vérification Swagger**
- Ouvrir `http://localhost:3000/api-docs`
- Vérifier que toutes les routes sont listées correctement, avec les bons verbes HTTP et paramètres.
- Montrer un **GET /v1/users/:id** directement depuis Swagger.
---
### **À dire à chaque étape**
1. Les **routes REST** suivent les conventions standards.
2. Les **codes HTTP** correspondent aux actions (`200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found`, `403 Forbidden`).
3. L’**authentification** est obligatoire pour les routes protégées (JWT).
4. L’**API répond correctement aux requêtes GET, POST, PATCH, DELETE**, avec ou sans 
















## **Vérifier que l’API REST est fonctionnelle**
**Objectif à montrer :** L’API répond aux requêtes avec les bonnes routes, verbes HTTP et données.
**Actions :**
- Ouvrir Postman ou Swagger UI.
- Montrer un GET sur `/v1/users` :
    - Explique que GET sert à récupérer les données.
    - Montrer le code HTTP `200 OK` et le retour JSON.
- Montrer un POST sur `/v1/users` pour créer un utilisateur :
    - Expliquer que POST sert à créer.
    - Montrer la requête avec un body JSON valide.
    - Montrer le code HTTP `201 Created`.
**À dire :** “Chaque route suit les conventions REST et retourne un code HTTP approprié.”


Parfait, par contre refait moi cette démo en sachant qu'il y a les tokens JWT qui sont dans le projet, il y a de l'authentification, donc il faut se connecter avant je crois, pour l'instant, ce que j'ai sur Postman c'est :

Adresses
- GET http://localhost:3000/v1/Adresses

Auth
- POST http://localhost:3000/auth/resgiter
- POST http://localhost:3000/auth/login
- POST http://localhost:3000/auth/refresh
- POST http://localhost:3000/auth/logout

Machines
- POST http://localhost:3000/v1/machines
- GET http://localhost:3000/v1/machines/{id}
- PATCH http://localhost:3000/v1/machines/{id}
- DELETE http://localhost:3000/v1/machines/{id}
- POST http://localhost:3000/v1/machines/{id}/access

Users
- POST http://localhost:3000/v1/users
- GET http://localhost:3000/v1/users/{id}
- PATCH http://localhost:3000/v1/users/{id}
- DELETE http://localhost:3000/v1/users/{id}



---
## **2️⃣ Vérification des verbes et codes HTTP**
**Objectif :** L’API utilise correctement GET, POST, PUT/PATCH, DELETE et les codes HTTP associés.
**Actions :**
- GET `/v1/users/:id` → `200 OK`
- POST `/v1/users` → `201 Created`
- PUT `/v1/users/:id` → `200 OK` ou `204 No Content`
- DELETE `/v1/users/:id` → `204 No Content`
- Exemple d’erreur : GET `/v1/users/999` → `404 Not Found`
**À dire :** “Les verbes HTTP et codes renvoyés sont cohérents avec le standard REST.”

---
## **3️⃣ Messages d’erreurs clairs**
**Objectif :** Montrer que l’API renvoie des messages explicites.
**Actions :**
- POST `/v1/users` avec un email déjà utilisé → `400 Bad Request` avec message : `"Email already exists"`
- GET `/v1/users/abc` (id invalide) → `400 Bad Request` ou `404 Not Found`
**À dire :** “Chaque erreur est documentée et compréhensible pour le client.”

---
## **4️⃣ Système d’authentification**
**Objectif :** Montrer que l’API sécurise les routes.
**Actions :**
- Essayer GET `/v1/users` sans token → `401 Unauthorized`
- Ajouter le token JWT dans l’header Authorization → `200 OK`
**À dire :** “L’authentification empêche tout accès non autorisé.”

---
## **5️⃣ Système d’autorisation**
**Objectif :** Montrer que certaines actions sont réservées à certains rôles.
**Actions :**
- Token avec rôle “user” → essayer DELETE `/v1/users/2` → `403 Forbidden`
- Token avec rôle “admin” → DELETE `/v1/users/2` → `204 No Content`
**À dire :** “L’autorisation limite l’accès selon le rôle de l’utilisateur.”

---
## **6️⃣ Documentation de l’API**
**Objectif :** Montrer que Swagger ou un autre outil décrit correctement l’API.
**Actions :**
- Ouvrir Swagger UI `/docs` ou `/swagger`
- Montrer : routes, paramètres, corps de requête, réponses possibles
**À dire :** “Toutes les routes sont documentées, ce qui permet à un développeur tiers de consommer l’API facilement.”

---
## **7️⃣ Tests automatisés**
**Objectif :** Montrer que l’API est testée pour garantir sa fiabilité.
**Actions :**
- Ouvrir le fichier de tests (`tests/users.test.js`)
- Montrer un test de GET et POST réussi.
- Lancer `npm test` ou `yarn test` → tous les tests passent
**À dire :** “Les tests assurent le bon fonctionnement et la stabilité de l’API.”

---
## **8️⃣ Optimisation / performances**
**Objectif :** Montrer que l’API est performante et réactive.
**Actions :**
- Tester avec Postman ou curl : plusieurs requêtes GET → temps de réponse < 200ms
- Éventuellement mentionner l’utilisation de :
    - Pagination (`/v1/users?page=1&limit=10`)
    - Caching si implémenté
**À dire :** “L’API est optimisée pour un grand nombre de requêtes.”

---
## **9️⃣ Intégration d’une API tierce**
**Objectif :** Montrer que ton API peut consommer des données externes.
**Actions :**
- Exemple : GET `/v1/weather?city=Paris` → récupère la météo via API OpenWeather
- Montrer la requête et la réponse JSON
**À dire :** “L’API peut interagir avec d’autres services pour enrichir ses données.”
10+rue+de+Paris

---
## **🔟 Utilisation concrète de l’API**
**Objectif :** Montrer l’API en action dans différents outils.
**Actions :**
- Postman : GET, POST, DELETE
- Swagger UI : tester en direct
- curl : `curl -H "Authorization: Bearer <token>" http://localhost:3000/v1/users`
**À dire :** “L’API est facilement testable depuis plusieurs interfaces.”

---
## **1️⃣1️⃣ Analyse du code**

**Objectif :** Montrer que tu maîtrises ton code.
**Actions :**
- Expliquer l’architecture : `routes`, `controllers`, `services`, `middlewares`
- Montrer l’implémentation de l’authentification JWT et des rôles
- Mentionner la validation des données (ex: `Joi` ou `express-validator`)
**À dire :** “Chaque partie du code est modulable, testable et maintenable.”