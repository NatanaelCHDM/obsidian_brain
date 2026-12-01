---
Auteur: Natanael Chéreau de Medina
Date: 05/01/2026
Source: YNOV TOULOUSE CAMPUS - M. BISTI
Sujet: Web Front Avancé
Type: Notes de cours
Localisation:
Objectif: Premier jet de cours
Tags:
---




Evaluation finale : 19 février

antoine.bisti31@ynov.com
evaluation de toute la journée

Compétences :
- [ ] Organisation claire et logique des dossiers du projet
- [ ] Création et utilisation de composants réutilisables
- [ ] Variables et fonctions nommées de façon explicites
- [ ] Communication entre composants (props, events, provide/inject)





# Mardi 17 Février 2026
Jeudi on a oral
aujourd'hui on va mettre un cache pour réduire les coûts

Pinia va nous servir de cache
Si on veut définir une durée dans Pinia

persistance avec localStorage

invalidation du cache

KeepAlive

Types de tests
- Tests unitaires
- Tests d'intégration
- Tests E2E

Le Test Unitaire
structure d'un test
1. Describe


Prettier qui va formater le code

il faut rendre le diapo sur le moodle
Documentation :
Outlook : antoine.bisti31@ynov.com


11h40






Oral :
- Présentation via diapo/démo
- Rendu de la diapo sur Moodle
- Mettre le projet sur git
- antoine.bisti31@ynov.com

Salle : 112
Type : FFP
Intervenant : Monsieur BISTI
Classe : Toulouse | INFO B3 DEV B

# Intervenant
BISTI
3 ans d'alternance sur vue.js
le groupe sentarelis

# Projet personnel
Consigne :
- Vous allez développer Votre propre application Vue.js
- Vous choisirez le thème et le style


# Jeudi 29 Janvier 2026


Composable useFetch réutilisable
Pagination
- beaucoup de retours
Infinite Sroll
- document.documentElement.scrollHeight
Upload de fichiers

npm install axios


## Exercice : Afficher des utilsateurs

API : https://jsonplaceholder.typicode.com/users

Tâches :
1. Créer un store usersStore
2. Action fetchUsers() avec gestion loading/error
3. Composant userList.vue qui :
	1. Affiche un loader pendant le chargement
	2. Affiche un message d'erreur si échec
	3. Affiche la liste des utilisateurs
	4. Chaque utilisateur : nom, email, ville

Bonus :
- Ajouter un bouton "Rafraichir"
- Afficher le nombre total d'utilisateurs
- Filtrer par ville

## Exercice : Formulaire de contact complet
Champs :
1. Nom (min 2 caractères)
2. Email (validation email)
3. Sujet (select : Bug, Question, Autre)
4. Message (min 20 caractères)

Fonctionnalités :
- Validation en temps réel
- Message d'erreur sous chaque champ
- Bouton désactivé si formulaire invalide
- Gestion de l'état de soumission
- Message de succès après envoi
- Reset du formulaire après succès

Ecrire la demande dans un fichier JSON



bdd
json
mysql
# Mardi 27 Janvier 2026

SPA : Single Page Application


Pinia


npm create vue@latest
- 
cd project_name
npm install
npm run dev


Créez un store de todos :
State :
- todo (tableau)

Actions :
- addTodo(text)
- toggleTodo(id)
- removeTodo(id)

Getters :
- completeTodos
- pendingTodos
- todosCount

Créez l'interface :
- Input pour ajouter un todo
- Liste des todos avec checkbox
- Bouton supprimer
- Afficher le nombre de todos





Evaluation Finale :
- [x] Organisation claire et logique des dossiers du projet
- [x] Création et utilisation de composants réutilisables
- [x] Variables et fonctions nommées de façon explicite
- [x] Communication entre composants (props, events, provide/inject, etc. )
- [x] Utilisation appropriée des directives Vue.js (v-for, v-if, v-model, etc. )
- [x] Utilisation d'au moins un formulaire fonctionnel
- [x] Navigation fonctionnelle entre les pages avec Vue Router
- [x] Au moins 1 store créé et fonctionnel (Pinia)
- [x] Appels API propres et fonctionnels (ou données mockées)
- [x] Gestion et affichage des erreurs (données manquantes, erreurs réseau, etc. )
- [x] Intéraction utilisateur fluides et intuitives
- [ ] Application fonctionnelle pendant la démo (pas de bugs majeurs)
- [ ] Capacité à expliquer et défendre les choix techniques
- [ ] Présence de tests fonctionnels (bonus)


- Administration
- Projets
- Compétences (apprentissages/cours)
- Sources de revenus (rapport de travail)
- Voyages
- Stats de Jeux
- Axe artistique



- walker_app
	- .vscode
	- node_modules
	- public
	- src
		- __test__
		- components
			- CharacterCard.vue
			- DashboardSection.vue
			- NavigationBar.vue
			- PreviewCard.vue
		- router
			- index.ts
		- services
			- mockApi.js
		- store
			- championStore.ts
			- contactStore.ts
			- counter.ts
			- encyclopediaStore.ts
		- views
			- AlmanachView.vue
			- AtlasView.vue
			- DashboardView.vue
		- App.vue
		- main.ts
	- .gitignore
	- env.d.ts
	- index.html
	- package-lock.json
	- package.json
	- README.md
	- tsconfig.app.json
	- tsconfig.app.json
	- tsconfig.json
	- tsconfig.node.json
	- tsconfig.vitest.json
	- vite.config.ts
	- package-lock.json
	- package.json





appel API sur les personnages de LOL

les héros
https://ddragon.leagueoflegends.com/cdn/14.1.1/data/fr_FR/champion.json

les images
https://ddragon.leagueoflegends.com/cdn/14.1.1/img/champion/Ahri.png


# Lundi 5 Janvier 2026 - Matin

## Introduction théorique

Les extensions qu'il est pratique d'avoir
1. Vite
2. Pinia
3. Vue Router : pour avoir une single page
4. Vue DevTools

## Installation et configuration

Vérifier la version node
node.js et npm

Créer un projet Vue.js avec Vite

npm create vue@latest
cd mon-projet-vue
npm install
npm run dev

Anatomie d'un fichier vue
...

La réactivité dans vue.js
les bases : ref() et reactive()
ref : pour les variables
reactive : utiliser pour décrire les objets


Les Directives



| Directive | Usage | Exemple                 |
| --------- | ----- | ----------------------- |
|           |       | ```<img : src="url">``` |
|           |       | button                  |

v-bind
v-on
v-model
v-if / v-else
v-for
v-show

Un exemple avec template et script


TP-1 : créer son premier composant
	créer un composant compteur qui affiche un nombre et permet de le modifier avec trois boutons :
	- +1 : Incrémente le compteur
	- -1 : Décrémente le compteur
	- Reset : Remet le compteur à zéro

Ce que j'ai fais :
1. Créer .src/view/CompteurView.vue
2. Allé dans .src/App.vue, ajouter le bouton
	```	<RouterLink to="/compteur">Compteur</RouterLink>```
3. Allé dans .src/router/index.ts, ajouter la route :
```
	{
	      path: '/compteur',
	      name: 'compteur',
	      component: () => import('../views/CompteurView.vue'),
	    },
```


TP2 : Exercice Pratique

**Objectif :**
Créer un composant UserCard.vue qui affiche les informations d'un utilisateur

**Le composant doit recevoir en props :**
- nom (String, obligatoire)
- age (Number, obligatoire)
- email (String, obligatoire)
- role (String, par défaut "utilisateur")
- avatar (String, optionnel)

**Affichage :**
- Nom en grand Titre
- Age et email en sous-titre
- Role avec un badge coloré
- Avatar si fourni, sinon afficher les initiales


Rédige moi le contenu de UserCard.vue qui est une view dans .src/view

un code qui va demander demander à l'utilisateur les données suivantes


Donc bon, ./src/index.html fait appel à ./src/App.vue qui a les boutons vers les routes suivantes :
- ./src/view/AboutView.vue (défaut)
- ./src/view/CardView.vue
- ./src/view/CompteurView.Vue
- ./src/view/HomeView.vue (défaut)

l'idée c'est de travailler sur ./src/view/CardView.vue, je vais avoir besoin des inputs pour les informations suivantes :
- nom (String, obligatoire)
- age (Number, obligatoire)
- email (String, obligatoire)
- role (String, par défaut "utilisateur")
- avatar (String, optionnel)
et un bouton pour confirmer les informations

puis ./src/view/CardView.vue fera appel au composant ./src/components/CardComponent.vue
qui affichera les informations de la page parent (./src/view/CardView.vue)

Est-ce que ma façon de procéder te parait cohérente, et si oui quel est le code à mettre pour les pages suivantes :
- ./src/view/CardView.vue
- ./src/components/CardComponent.vue
  
Etape 2 : faire que les composants se répètent
a chaque fois que l'utilisateur va appuyer sur le bouton confirmer, un nouveau ./src/components/CardComponent.vue va être afficher avec les nouvelles données, où

https://img.freepik.com/vecteurs-libre/bonjour-bande-dessinee_53876-26585.jpg?semt=ais_hybrid&w=740&q=80




Administration
Focus
Services
Santé
Objectifs

Les événements personnalisés

les v-models
pour les formulaires ou les inputs

1. Création du composant
2. onBeforeMount
3. onMounted <- Moment idéal pour les appels API
4. onBeforeUpdate (à chaque modification)
5. onUpdated (à chaque)
6. ...

Les Slots
Un slot est comme un "trou" dans votre composant que le parent peut remplir

Provide / Inject
Le problème : Props drilling
La solution : Provide / Inject



Exercice Pratique Complet
Créer un système de panier d'achat

Composant à créer :
1. ProductCard.vue
	- Props : product (object avec un nom, prix, image)
	- Emit : add-to-cart quand on clique sur "Ajouter"
	- Slot : pour une description personnalisée
2. ShoppingCart.vue
	- Props : items (tableau de produit)
	- Affiche la liste des produit et calcule le total
	- Emit : remove-item pour supprimer un produit
3. App.vue
	- Gère l'état des produits et du panier
	- Utilise les deux composants ci-dessus


Donc : dans ./src/App.vue je dois avoir une liste json avec des produits tests (5 produits tests),
./src/App.vue va afficher les boutons "Products Card" et "Mon Panier", respectivement les fichiers ./src/view/ProductsView.vue et ./src/view/ShoppingView.vue

./src/view/ProductView.vue aura un titre et surtout il fera appel au composant ./src/component/ProductCard.vue autant de fois qu'il y aura de produits (à partir de la liste dans ./src/App.vue)

./src/view/ShoppingView.vue aura un titre et il affichera uniquement les produit aui auront été ajoutés dans le panier grâce au composant ./src/component/ShoppingCart.vue


Est-ce que cette logique te parait cohérente et surtout si c'est le cas comme le mettre en place ?



faire avec un back ou avec une api externe
faire un appel au back donc
ex: 
- e-shop



# Lundi 5 Janvier 2026 - Aprem

Suivi du TP - exercice 3


# Sources

documentation : https://vuejs.org/

Des frameworks :
- symfony
- react
- vue.js

