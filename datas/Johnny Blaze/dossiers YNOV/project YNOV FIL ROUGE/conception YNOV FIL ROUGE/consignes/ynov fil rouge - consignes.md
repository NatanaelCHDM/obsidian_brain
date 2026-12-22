


- Définition du projet
	L'objectif est de développer une API pour s'entrainer et apprendre à maitriser ce domaine



Outils choisis :
- Javascript
- Express js
- modules Node
- npm
- github


# Phase 1 : CRUD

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

# Phase 2 : Authentification et Autorisation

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

# Phase 3 : Maintenabilité d'une API

7. Swagger
	- Mettre en place le Swagger, sans oublier l'authentification
8. Commenter
	- Uniquement les fonctions et classes nécessaires
9. README.md
	- Ecrire un fichier README.me qui:
		-> décrit l'API
		-> explique comment lancer l'API
		-> comment tester l'API
10. Tests Unitaires
	- >80% couvertures sur fichiers contenant la logique métier concernant les utilisateurs
11. API Tierce
	- Implémenter une API tierce, par exemple l'API du gouvernement des adresses
12. Licence
	- Ajouter une licence à son API, utiliser http://choosealicense.com/


