

# Projet


## Missions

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
| 10    | Swagger                       |      | Mettre en place le Swagger, sans oublier l'authentification                                                                                                                                                                                                                                                       | 24-10-2025         |
| 11    | Commenter                     |      | Uniquement les fonctions et classes nécessaires                                                                                                                                                                                                                                                                   |                    |
| 12    | README.md                     |      | - Ecrire un fichier README.me qui:<br>		-> décrit l'API<br>		-> explique comment lancer l'API<br>		-> comment tester l'API                                                                                                                                                                                        |                    |
| 13    | Tests Unitaires               |      | >80% couvertures sur fichiers contenant la logique métier concernant les utilisateurs                                                                                                                                                                                                                             |                    |
| 14    | API Tierce                    |      | Implémenter une API tierce, par exemple l'API du gouvernement des adresses                                                                                                                                                                                                                                        |                    |
| 15    | Licence                       |      | Ajouter une licence à son API, utiliser <br>http://choosealicense.com/                                                                                                                                                                                                                                            |                    |


[[DAP_suivi]]


## Séance 1

### Objectifs de la séance :

1. Installer le poste de dev
	- Si en duo, sur deux postes
2. Définir les ressources
	- Les faire valider
3. Instancier le projet
	- Pensez à créer le répository git public ou auquel je peux avoir accès
4. Endpoints CRUD des ressources
	- Pensez à respecter REST et les bons codes HTTP de retours
5. Tester le bon fonctionnement
	- A l'aide de Postman ou CURL
6. Déposer l'URL du répository
	- Avant la prochaine séance

## Séance 2

### Objectifs de la séance :
7. Mettre en place .env
	- Pour y mettre les secrets (salt, port, ...) pensez à faire un .env.example
8. Authentification
	- Pensez à utiliser les access et refresh token ou un fédérateur d'identité (utilisez .env)
		- /auth/login ou /auth/signin
		- /auth/register ou /auth/signup
		- /auth/logout
		- /auth/refresh
	- Gestion du mot de passe sécurisée
	- Gestion de session grâce aux access et refresh tokens
9. Autorisation
	- Faire au moins une route sur laquelle faire du RBAC
	- ex: un admin qui banni un user, un user n'aillant pas le rôle d'admin ne peux faire cette action


### Architecture

LEARN_BOX_API
├── node_modules/                # Dépendances npm installées automatiquement
├── public/
│   └── index.html               # Fichier statique servi par l'application
├── src/
│   ├── controllers/             # Logique métier associée à chaque route
│   │   ├── machinesControllers.js
│   │   └── usersControllers.js
│   ├── data/
│   │   └── db.json              # Données de test (mock database)
│   ├── middlewares/
│   │   ├── authenticate.js # Vérification de l’authentification
│   │   └── authorize.js      
│   ├── routes/                  # Définition des endpoints de l’API
│   │   ├── auth.js
│   │   ├── machines.js
│   │   └── users.js
│   ├── swagger/
│   │   └── swagger.js
│   ├── app.js                   # Instance Express + configuration middleware
│   └── index.js                 # Point d'entrée du serveur (launch)
├── .env                         # Variables d'environnement (sensible / non commit)
├── .env.example                 # Exemple de configuration environnement
├── .gitignore                   # Fichiers ignorés par Git
├── package-lock.json            # Verrouillage des dépendances installées
├── package.json                 # Métadonnées du projet + scripts + deps
└── README.md                    # Documentation du projet


http://localhost:3000/api-docs/
http://localhost:3000



Choisir une librairie pour faire du calcul de chemin

JEST + Supertest
- Licence : MIT (compatible usage commercial).
    
- Communauté : très mature, fort écosystème, doc officielle, intégré par défaut dans beaucoup de starter kits.
    
- Sécurité : projet actif avec politique de signalement/triage des vulnérabilités ; des vulnérabilités historiques existent (dépendances transitives) mais le projet maintient updates et processus de sécurité.


TURFJS


POC : Prouf Of Concept



## Séance 3

### Objectif de la séance :
10. Swagger
	- Mettre en place le Swagger, sans oublier l'authentification
11. Commenter
	- Uniquement les fonctions et classes nécessaires
12. README.md
	- Ecrire un fichier README.me qui:
		-> décrit l'API
		-> explique comment lancer l'API
		-> comment tester l'API
13. Tests Unitaires
	- >80% couvertures sur fichiers contenant la logique métier concernant les utilisateurs
14. API Tierce
	- Implémenter une API tierce, par exemple l'API du gouvernement des adresses
15. Licence
	- Ajouter une licence à son API, utiliser http://choosealicense.com/





[Tuto_Découvert_Youtube](https://www.youtube.com/watch?v=1VHhxEjsNU4)
npm i express
npm i mongoose
npm i nodemon
npm i body-parser
npm i cors

package.json
```
  "dependencies": {
    "bcrypt": "^6.0.0",
    "dotenv": "^17.2.3",
    "express": "^5.1.0",
    "jsonwebtoken": "^9.0.2",
    "body-parser": "^1.20.2",
    "cors": "^4.18.2",
    "mongoose": "^8.1.0",
    "nodemon": "^3.0.3"
  }
```

Log Postman









http://localhost:3000/v1/users
{

    "username" : "elon",

    "password" : "helloworld",

    "levelAccess" : "admin"

}



Test Brooklyn ADMIN
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkJyb29rbHluIiwibGV2ZWxBY2Nlc3MiOiJhZG1pbiIsImlhdCI6MTc2MTMxMTA4NCwiZXhwIjoxNzYxMzExOTg0fQ.bRF0DNSKtszMyVA5k0xN9xeBCci-dkZ3MHl_v-TCWo0",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkJyb29rbHluIiwibGV2ZWxBY2Nlc3MiOiJhZG1pbiIsImlhdCI6MTc2MTMxMDM2NCwiZXhwIjoxNzYxOTE1MTY0fQ.d1pw107X0lrthvXNnHfvT4ML_O9iNAtLlYNyvWS_4GA"
}


Authorization
	Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Ik9ybGVhbiIsImxldmVsQWNjZXNzIjoidXNlciIsImlhdCI6MTc2MTMxNTk4MCwiZXhwIjoxNzYxMzE2ODgwfQ.Plfnj2iTgEyWpWmMDIPiCMLO_7vXjS7bvnOUClwfqY4


Il faut faire une table (moyen de persistance) avec les refresh token
Set en cookie le refreshtoken
http enlice
tu vas le set depuis le back, et à chaque fois que tu vas te connecter
récupérer le hash en base de donnée, et si il est toujours valide 






Vendredi 14 :
- QCM noté sur feuille
- oraux








# Swagger


C'est quoi un swagger en informatique ?
editor swagger






source github : https://github.com/NatanaelCHDM/learn_box_api/tree/main/src/middlewares
source github de camille : https://github.com/CamilleTouron/todoapp
express tuto : https://expressjs.com/en/starter/generator.html
Nest : https://nestjs.fr/cli/usages
Youtube : https://www.youtube.com/watch?v=1VHhxEjsNU4 (# Node JS API - Créer une API REST pour l'authentification sécurisée des utilisateurs - Partie I)






# New Plan


---

## 1️⃣ Définir l’objectif du projet

## 2️⃣ Lister les livrables finaux

## 3️⃣ Étude et définition des ressources (modèles de données)

## 4️⃣ Diagramme de contexte et modèle de données

## 5️⃣ Instanciation du projet technique

## 6️⃣ Développement du CRUD (Phase 1)

## 7️⃣ Authentification et Autorisation (Phase 2)

## 8️⃣ Maintenabilité et Documentation (Phase 3)

### 8.1 Swagger
### 8.2 Commentaires
### 8.3 README.md
### 8.4 Tests unitaires
### 8.5 API Tierce
### 8.6 Licence

## 9️⃣ Tests et validation finale

## 🔟 Bonus / Améliorations possibles


# Diagrammes à Gogo

- Diagramme de contexte
- Diagramme d'utilisation
- Vue d'ensemble
- Diagramme de séquence CRUD-POST
- Diagramme de séquence CRUD-GET
- Diagramme de séquence ressource
- Diagramme de séquence authentification
- Diagramme de séquence API tierce
- Diagramme de classes
- Architecture logique
- Modèle de données principal
- Modèle de données global
- Diagramme de visualisation