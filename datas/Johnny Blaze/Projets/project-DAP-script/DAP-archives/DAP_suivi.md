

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