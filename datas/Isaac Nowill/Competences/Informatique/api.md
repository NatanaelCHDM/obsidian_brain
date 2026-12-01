---
Sujet: Développement API
Type: Cours
Date: 2025-12-01T12:00:00
Source: Camille TOURON
Context: Ynov Toulouse Campus
Persona:
tags:
---



# 🎓 Développement d'API

## 🏫 Informations générales
- Intitulé : Développement d'API
- Institution / Plateforme : Ynov Toulouse Campus
- Formateur :
- Niveau : Bachelor 3

---
## 💡 Intervenant(e)
> Camille TOURON

Développeuse Back-End
Pour devenir intervenant Ynov : Major Promo
camille.touron31@ynov.com
camille.touron@ynov.com
github : https://github.com/CamilleTouron/todoapp
### Parcours
Diplomée Ynov Toulouse Campus ⟶ Mastère Expert Développement Web

| Entreprise | Durée | Poste                          |
| ---------- | ----- | ------------------------------ |
| LDNR       | 1 an  | formation dev web bac+2        |
| Capgemini  | 1 an  | travail full stack temps plein |
| Capgemini  | 1 an  | alternance full stack bac+3    |
| Easymile   | 2 ans | alternance back end bac+5      |


---

## 📚 Contenu du cours
> Résumé structuré / plan du cours

1. Introduction
	1. Objectifs du cours
	2. Evaluation
2. Cours 1
3. Cours 2
4. Cours 3
5. Cours 4

---

## 🧠 Notions clés
- 
- 
- 

---

## 🗂 Notes détaillées
> Notes de cours, concepts expliqués

### 1. Introduction

#### a) Objectif du cours
- Maitriser
- Utiliser
- Contribuer
Projet fil rouge
APT REST avec Framework
API sécurisé, maintenable, performante

---
#### b) Méthodologie d'évaluation
- QCM 1-2-3-4 (non noté)
- QCM 5 (papier)
- Soutenance fil rouge
- Code du projet fil rouge (dépot git)
- Participation séance
---
#### 2. Présentation

##### **a) Les principales API**
- Soap
- Rest
- GraphQL
- ...
---
**Pourquoi mettre en place une API**
- pour des raisons de sécurité (tous les utilisateurs pourrait)
- Maintenabilité : optimisation (gestion de la quantité de requêtes)
- Performance

##### **b) Protocoles**
Un ensemble de commandes
- **Protocole de communication** : comment structurer pour quelle soit bien
- **Protocole de transfert** : pour aller de A à B

**Les outils**
REST : Sur- ou sous-consommation
En comparaison, GraphQL te permet de récupérer l'information précise
##### **c) Les Principes REST**

1. **Architecture Client-Serveur**
Impose une séparation claire, ce qui implique que chacun évolue

2. **Communication sans état (stateless)**
chaque requête au serveur contient toutes les informations nécessaires à son traitement, il ne faut pas maintenir d'état

3. **Mise en Cache**
les réponses peuvent être temporairement mises en cache par le client, ça permet de gagner du temps et de l'énergie

4. **Interface Uniforme**
protocol / host / port / application_context / version / resource / parameter
   |                |           |                  |                       |                 |               |
http: // localhost / 9999 / restfulservice    /     v1     /     users    /    {id}

Endpoint : /resfulservice/v1/users/{id}

5. **Système à couches**
le principe d'architecture en couche signifie que le communication entre serveur et client passe par plusieurs intermédiaires (proxy...).

dans l'architecture client-serveur REST, le client gère l'interface
Load Balancer : ça permet de répartir 
##### **d) Codes HTTP**

##### **e) Les Langages et frameworks**

Python -> Django
PHP -> Laravel & Symfony
Ruby -> Rails
Java & Kotlin -> Spring
Typescript & Javascript -> NestJs & ExpressJS

##### Les Enjeux de sécurité de l'API
Les données sensibles :
L'authentification :
L'autorisation :
La disponibilité :

##### Les Failles de sécurité courantes & leur solution simple
Les types d'attaques :
- Injection de code
- CSS : Cross-Site Scripting
- CSRF : Cross-Site Request Forgery
- Bruteforce

ORM
Requêtes paramétisé
CSP
##### Authentification
le processus qui permet à l'API de savoir qui est l'utilisateur

Le Hashage et le chiffrement
- SSL
- TLS (new SSL)
- HTTPS (HTTP + TLS)
pourquoi est-ce que entre le client et le serveur on envoie le mots de passe en clair ?

Access Token 15min
	Le JWT : id user / 
Refresh Token 7 jours

| Action                    |     |
| ------------------------- | --- |
| Connexion                 |     |
| Déconnexion               |     |
| Rafraîchissement du token |     |
| Inscription               |     |
| Mot de sécurité / reset   |     |

Authentification et Autorisation

##### Autorisation




| RBAC | ABAC | ACL |
| ---- | ---- | --- |

Comment appliquer l'autorisation REST ?
- Au niveau de la route
- Au niveau du service
- Middleware / Guard / Filtre

Bonne pratiques
- Gestion des secrets (.env) 
	- fallback
	- système de clès valeurs
- Whitelisting / CORS
- ratelimiting (contre la bruteforce)

Cors policy, whitelister les clients


##### Fédérateurs d'identité

| IdP                                | Particularités | Open Source ? |
| ---------------------------------- | -------------- | ------------- |
| Azure Active Directory (Microsoft) |                |               |
| Okta                               |                |               |
| Keycloak                           |                |               |
| Auth0                              |                |               |
| SuperTokens                        |                |               |




---

## 🧪 Exercices / pratiques
> Exercices faits ou à faire

---
## 🔄 Révisions
> Quand revoir ce cours

---
## ✅ Validation / preuve
> Diplôme, certificat, projet final

---
## 🔗 Liens internes
> Liens vers concepts / fiches Isaac Nowill

- [[template_obs_class.in]]
- [1 - Contenu du Cours](focus%20dev%20api%201%20cours.md)	
- [2 - TP collectifs](class_api_2_tp.md)
- [3 - Projet API Fil Rouge](DAP_readme.md)


---

## 📎 Fichiers liés
> Slides, PDF, devoirs, supports


# Sommaire







Soutenance
Si c'est validé à l'oral pas besoin du code, 

# Introduction

L'objectif de ce cours c'est de maitriser le développement d'API, de savoir utiliser efficacement des APIs et enfin d'être capable d'apporter une contribution

| Compétences                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- |
| Savoir développer une API REST en utilisant un framework                                                                     |
| Savoir développer une API sécurisée                                                                                          |
| Savoir développer une API maintenable                                                                                        |
| Savoir développer une API performante                                                                                        |
| Savoir implémenter/utiliser une API                                                                                          |
| Savoir expliquer et analyser son propre code dans le cadre de la réalisation d’une API sécurisée, maintenable et performante |
 
## Programme des Séances


| SEANCE | DATE       | MATIN                                                                                           | APRES-MIDI                                                                                            |
| ------ | ---------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 01     | 20-10-2025 | Cours : <br>- Introduction au module.<br>- Introduction aux API.<br>- TP collectif.             | TP en autonomie :<br>- Installation poste de dev.<br>- Début du projet.<br>- CRUD & gestion d’erreur. |
| 02     | 21-10-2025 | Cours : <br>- Quizz non noté séance 1.<br>- Authentification & autorisation.<br>- TP collectif. | TP en autonomie :<br>- Authentification & autorisation.                                               |
| 03     | 24-10-2025 | Cours : <br>- Quizz non noté séance 2.<br>- Outils de maintenabilité.<br>- TP collectif.        | TP en autonomie :<br>- Outils de maintenabilité.                                                      |
| 04     | 13-11-2025 | Cours : <br>- Quizz non noté séance 3.<br>- Optimisation et performance.<br>- TP collectif.     | TP en autonomie :<br>- Optimisation et performance.                                                   |
| 05     | 14-11-2025 | Évaluations : <br>- QCM noté.<br>- Soutenance orale notée.                                      | Évaluations : <br>- Soutenance orale notée.                                                           |






## La Méthodologie d'évaluation

### La Pondération

La méthodologie d’évaluation suivra ces grandes lignes :
1. QCM séances 1,2,3 et 4 (non noté) : **0%**
2. QCM séance 5 (noté) : **50%**
3. Soutenance du projet fil rouge (noté) : **25%**
4. Code du projet fil rouge (noté) : **25%**
5. Participation et comportement appréciation : **0%**

### L'évaluation finale
QCM séance 5
- QCM sur le contenu des séances 1, 2, 3 et 4
- Ce QCM vise à évaluer les connaissances
- Les QCM non notés serviront d'entrainement pour vous préparer à ce QCM

Soutenance orale
- Soutenance orale sur le projet fil rouge de 10min
- Cette soutenance a pour objectif d'évaluer à la fois la réalisation et la compréhension du projet fil rouge

Code
- Rendu du code source du projet fil rouge via le partage du dépôt Git
- Cette évaluation a pour objectif d'évaluer les compétences en développement d'API







---
_A traiter_





Desktop
Bonne pratiques de conception

- Présentation
- Objectif de cours
- contenu des séances
- ...


Easymile



















# Le projet

API
NEST JS
JS
JEST + Supertest
## Introduction à NestJs

framework pour construire des applications côté serveur

Modules : unités d'organisation
Entités : classe représentant les modèles de données
DTO : Data Transfer Objects
Services : ...
Contrôleurs : ...

## Cahier des charges


`@Entity()`
Les tâches
- id : int
- nom : string
- description : string
- is_done : boolean

`DTO`

1 - Module Dépendances, 
2 - Module Service
3 - Module Contrôleur 

[[todoapp_repository]]


https://expressjs.com/en/starter/generator.html

https://moodle.learn.ynov.com/mod/assign/view.php?id=330829

ExpressJs -> Typescript 



{ 

    "nameMachine":"titi", 

    "statut" : "open", 

    "levelAccess" : "admin"

}



## Brainstorm

API pour la gestion de machines outils
- une base de données type
	- Les machines : 
		- id INT
		- nameMachine VARCHAR
		- statut VARCHAR (stand-by, offline, inuse)
		- levelAccess VARCHAR
	- Les utilisateurs : 
		- id INT
		- nameUser VARCHAR
		- password VARCHAR
		- levelAccess VARCHAR

Level Access : User / Admin

Fonctionnalités :
- Sign In : 
	POST : /v1/tasks/{nom:mail:(mdp)Hash}
- Log in
	GET : /v1/tasks/{}





Ressource USER :
- Create POST : /v1/user/{id_user}
	- userName (require) 5-32
	- password (require) 5
	- levelAccess : DEFAULT user
- Read GET : /v1/user/{id_user}
	- userName (require)
	- password (require)
- Update PATCH : /v1/user/{id_user}
	- levelAccess
	- userName
	- password
- Delete DELETE : /v1/user/{id_user}
	- userName
	- password

Resource MACHINE :
- Create POST : /v1/machine/{id_machine}
	- nameMachine
	- statut
	- levelAccess
- Read GET : /v1/machine/{id_machine} 
	- nameMachine
	- levelAccess
- Update PATCH : /v1/machine/{id_machine}
	- 
- Delete DELETE : /v1/machine/{id_machine}





- Ajout de machine
	Administrator
	POST : /v1/machine/
	DELETE : /v1/machine/{id_machine}
	Tokken et gestion

- Monitoring
	GET : /v1/machine/{id_machine}

- Request API pour les machines
	PATCH : /v1/machine/statut/{id_machine}

- RQPD
	DELETE : /v1/user/{id_user}






/v1/tasks/{id}



Gestion d'erreur



Développement
- Interface ou Postman/curl

- API REST
- BDD 


/!\ ne pas mélanger la logique métier avec la gestion d'utilisateur



Moonraker


d'accord, on a essayer d'épurer ton projet, de retirer ce qui n'était pas important, du coup nous voulions savoir si une architecture de cette façon pourrait fonctionner :

Admin_machine
├─ package.json
├─ .env 
└─ src/ 
   ├─ index.js # bootstrap express 
   ├─ app.js # config express, middlewares 
   ├─ routes/ 
   ├─ users.js 
   └─ machines.js 



node -v
npm install
npm init -y
node run
node ./src/index.js

npx express generator



> set DEBUG=myapp:* & npm start


## 1. Installer le poste de dev
_fait_
## 2. Définir les ressources

```
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(64) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  level_access VARCHAR(32) NOT NULL DEFAULT 'user',
);

CREATE TABLE machines (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  status VARCHAR(16) NOT NULL DEFAULT 'stand-by',
  level_access VARCHAR(32) NOT NULL DEFAULT 'user',
);
```

## 3. Instancier le projet
_fait_
## 4. Endpoints CRUD des ressources
### Ressource USER
- **Create** : `POST /v1/users`
	-  Payload :
	    * `username` (required, 5-32 caractères)
	    * `password` (required, min 5 caractères)
	    * `levelAccess` (optionnel, default `"user"`)
	-  Retour : `201 Created` + `Location: /v1/users/:id`
* **Read** : `GET /v1/users/:id`
	- Retour : informations utilisateur (sans `password`)
* **Update** : `PATCH /v1/users/:id`
	- Payload : `username`, `password`, `levelAccess` (modifications partielles)
* **Delete** : `DELETE /v1/users/:id`
### Ressource MACHINE
* **Create** : `POST /v1/machines`
	- Payload : `nameMachine`, `statut`, `levelAccess`
	- Retour : `201 Created` + `Location: /v1/machines/:id`
* **Read** : `GET /v1/machines/:id`
	- Retour : informations machine
- **Update** : `PATCH /v1/machines/:id`
	- Payload : `nameMachine`, `statut`, `levelAccess` (modifications partielles)
* **Delete** : `DELETE /v1/machines/:id`
* **Accès utilisateur** : `POST /v1/machines/:id/access`
	- Vérifie si l’utilisateur peut accéder à la machine selon `levelAccess`
	- Retour : `200 { allowed: true }` ou `403 Forbidden`


Postman Token : vscode://Postman.postman-for-vscode?code=f55a5bd41cdc773947d6057e78b5a1f56cce30fab46a8850edda55cebe63706c
## 5. Tester le bon fonctionnement
## 6. Déposer l'URL du répository








# Cours

## Séance 3
Maintenabilité, pourquoi important ?
- Sécurité
- Performance
- Correction
- Evolution
- Onboarding

Qualité du code
- Nommage
- KISS (Keep It Simple Stupid)
- Organisation des fichiers
	- Exemple par couche
	- Exemple par module
- Linter (ESLint, sur IDE)
- Documentation
	- Swagger
	- Fonctionnelle

Tests Unitaires

Choix d'une librairie
1. Licence
2. Communauté
3. Sécurisé






# Notes

API : Application Programming Interface
C’est un moyen de communication entre deux logiciels, que ce soit entre différents composants d’une application ou entre deux applications différentes

Les types :
- API Publiques
- API Privées
- API REST
- API RESTful
REST signifie Representational State Transfer




Des câbles de Unsign INT
Uint_8




Les avis sur les cours




Beaucoup de ressources différentes
Bien organisé
node.js
nest
nosql
- GraphQL montée en compétence, simple à lire

Nest, bonne gestion des fichiers
Maintenable

Grosse communauté
des gens
de la doc












cette commande je l'éffectue à quel niveau du projet ? à la racine ?








# Links


[[Isaac Nowill/folders to clean/Focus/axis-git.in]]

[[Isaac Nowill/folders to clean/Focus/axis-.env]]

[[Isaac Nowill/folders to clean/Focus/axis-server]]
# FAQ







# Séance 4

Rappel : Séance 5
- 8h40 : qcm de 50 questions, 1h, stylo
- 10h : soutenance, 

Mini Train Quizz
- ESLint

Verbes : GET POST DELETE



Qu'est-ce que sont les performances d'une API ?
- Temps de réponse ()
- Débit (le nb de requètes)
- Disponibilité (Service Level Aggreement)
- Consommation des ressources

Comment connaitre les performances d'une API ?
- Monitoring
- Tests de performances

Comment maximiser les performances d'une API ?
- CPU : Central Processing Unit
- RAM : Random Access Memory
- Réseau

Question : i/o ?

Diapo 22
- Une message queue
- (traitement synchone)






# Séance 1 - Introduction aux APIs

API signifie Application Programming Interface. Une API permet de « connecter » un logiciel ou un service à un autre logiciel ou service afin d’échanger des données et des fonctionnalités.
Des exemples d'API :
- API d’authentification 
- API de streaming en temps réel 
- API de calcul de chemin optimisé

### Les API sont essentielles 

**Sécurité**
Sans API, exposer directement la base de données ferait circuler les identifiants et les requêtes critiques côté client, ce qui augmente fortement le risque d’attaques ou le vol de données sensibles.
 ⟶ Une API sert de couche intermédiaire qui contrôle et sécurise l’accès aux données.

**Maintenabilité**
Sans elle, chaque interface ou client devrait gérer ses propres règles et connections à la base, rendant le code dupliqué difficile à maintenir et à faire évoluer, surtout si plusieurs applications utilisent la base.
 ⟶ L’API centralise la logique métier.

**Performance**
Sans API, les requêtes directes peuvent être extrêmement coûteuses en calcul, notamment pour des opérations complexes comme la recherche d’itinéraires optimisés dans un réseau routier dense. 
 ⟶ Les APIs permettent d'optimiser les échanges en limitant les données transférées et en autorisant la mise en cache.

---
### Qu'est-ce qu'un protocole ?

- Protocole : Ensemble de règles à suivre pour assurer le bon déroulement d'un processus
	
- Protocole de transfert : Protocole qui défini comment assurer le transport des données entre deux entités
	- ex: TCP
	
- Protocole de communication : Protocole qui défini comment structurer les données lors d'un échange entre deux entités
	- ex: HTTP, SMTP


---
### Outils de conception d'API

#### Grosses données

| SOAP                                                                                                                                                            | GRPC                                                                                                                                                               | GraphQL                                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Simple Object Access Protocol : protocole de communication                                                                                                      | Google Remote Procedure Call : framework Google                                                                                                                    | Graph Query Language : langage de requête et style d’API crée par Facebook                                                                                          |
| ++ Environnement réseaux multiples (http, TCP, SMTP)<br>++ Est supporté par plusieurs langages<br>++ Standardisation (XML avec balises envelop, header et body) | ++ Haute performance et faible latence grâce à HTTP/2 et Protobuf<br>++ Est supporté par plusieurs langages<br>++ Génération automatique de code client et serveur | ++Point d'entrée unique<br>++ Choix exacte en requête des données : évite la surexploitation<br>++  Facilite l’évolution des API (moins d’adhérence avec le client) |
| -- Messages lourd dû au format XML impactant les performances<br>--  Complexité d’implémentation<br>-- De moins en moins utilisé pour de nouveaux projets       | -- Mise en œuvre plus complexe (que REST)<br>-- Moins compatible avec les navigateurs web (HTTP/2)<br>-- Gestion de la sécurité plus technique (que REST)          | -- Complexité de mise en place initiale surtout dans des systèmes existant<br>-- Mise en cache complexe<br>-- Courbe d’apprentissage                                |
| Paypal / Salesforce                                                                                                                                             | Google / Netflix                                                                                                                                                   | FaceBook / Paypal                                                                                                                                                   |

| WebHooks                                                                                                                                             | WebSocket                                                                                                                                                            | REST                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mécanisme de communication en temps réel                                                                                                             | Protocole de communication bi-directionnel                                                                                                                           | REpresentational State Transfer : style architectural d’API définissant des principes/contraintes à appliquer                                       |
| ++ Communication en temps réel<br>++ Réduction de la charge serveur<br>++ Intégration et automatisation facilitées                                   | ++ Connexion en temps réel avec faible latence, bidirectionnel<br>++ Connexion persistante TCP<br>++ Support natif dans la plupart des navigateurs modernes          | ++ Simplicité et large adoption<br>++ Utilisation de HTTP natif (support universel)<br>++ Flexibilité dans les formats de données (JSON, XML, YAML) |
| -- Sécurité des données<br>-- Gestion des erreurs en cas de problème de transmission<br>-- Surveillance et récupération, ce n'est PAS bidirectionnel | -- Compléxité de mise en place de la connexion persistante<br>-- Besoin d’une gestion spécifique pour la reconnexion automatique<br>-- Maintient un état (statefull) | -- Manque de standardisation stricte (documentation nécessaire)<br>-- Limité à HTTP<br>-- Sur ou sous-collecte des données                          |
| Github / Discord                                                                                                                                     | Among Us / Slack                                                                                                                                                     | X / Spotify                                                                                                                                         |

---
#### Synthèse

| Outil         | Pourquoi le choisir                 | Pourquoi lui ? (résumé d’avantage clé)                                                             |
| ------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------- |
| **SOAP**      | Sécurisé, Standardisé, Fiable       | Fortes garanties (transactions, sécurité, conformité) dans secteurs critiques (banque, assurance). |
| **GraphQL**   | Flexible, Efficace, Ciblé           | Optimise les échanges : le client récupère **exactement** les données nécessaires, pas plus.       |
| **WebSocket** | Instantané, Bidirectionnel, Continu | Communication temps réel **persistante** idéale pour chat, jeux, notifications live.               |
| **WebHooks**  | Simple, Automatique, Événementiel   | Pas de polling : le serveur **pousse** l’info quand l’événement arrive → très économique.          |
| **REST**      | Simple, Universel, Scalable         | Standard de facto pour API web : facile à intégrer, documenter et maintenir.                       |
| **gRPC**      | Ultra-rapide, Typé, Distribué       | Performances réseau supérieures (Protobuf + HTTP/2) — microservices à grande échelle.              |

## L'API RESTful

### Les 5 Principes de l'API RESTfull

#### Principe 1 Architecture client-serveur
REST impose une séparation claire entre le client et le serveur, ce qui implique que chacun évolue indépendamment et gère ses responsabilités. Le client se concentre sur l’interface utilisateur tandis que le serveur gère les données et la logique métier. Cela facilite la maintenance et l’évolution des composants sans impact mutuel mais aussi l’ajout de nouveaux clients.

⟶ Exemple Spotify : Les applications mobiles, web et desktop Spotify affichent, tandis que l’API Spotify héberge et sert les données musicales.

---
#### Principe 2 Communication sans état (Stateless)
Chaque requête envoyée au serveur contient toutes les informations nécessaires à son traitement, sans que le serveur ne conserve le contexte entre les appels. Cela simplifie la scalabilité du serveur car il ne doit pas gérer la mémoire d’état des clients. 

⟶ Exemple Spotify : À chaque requête pour récupérer une playlist personnelle, Spotify reçoit dans l’en-tête le jeton d’authentification et autre informations nécessaires, sans se souvenir d’échanges précédents.

---
#### Principe 3 Mises en cache
Les réponses d’une API REST peuvent être temporairement mises en cache par le client, le serveur ou par des intermédiaires (proxys). Cela permet de réutiliser ces données pour des requêtes identiques ultérieures sans renvoyer la demande jusqu’au serveur, ce qui accélère la réponse et diminue la charge serveur.

⟶ Exemple Spotify : Spotify pourrait mettre en cache la réponse contenant les métadonnées d’une playlist (titre, description, nombre de morceaux). Lorsqu’un utilisateur consulte cette playlist plusieurs fois, la réponse mise en cache côté client ou proxy évite de renvoyer une requête complète au serveur, accélérant l’affichage et réduisant la charge réseau.

---
#### Principe 4 Interface uniforme
REST recommande une interface standardisée pour faciliter la compréhension, l’interopérabilité et la cohérence des échanges entre clients et serveurs. Cela implique généralement d’utiliser des URLs claires pour identifier les ressources, ainsi que les méthodes HTTP standards (GET, POST, PUT, DELETE) pour les manipuler. 

protocol / host / port / application_context / version / resource / parameter
   |                |           |                  |                       |                 |               |
http: // localhost / 9999 / restfulservice    /     v1     /     users    /    {id}

Endpoint : /resfulservice/v1/users/{id}


Méthodes 
	HTTP POST ⟶ Create (créer la ressource) 
	GET ⟶ Read (lire la ressource) 
	PUT ⟶ Update (modifier la ressource) 
	DELETE ⟶ Delete (supprimer la ressource)
 
⟶ Exemple Spotify : L’endpoint GET /v1/playlists/{playlist_id} permet d’obtenir les détails d’une playlist et POST /v1/playlists permet d’en créer une nouvelle. Ce style standardisé est un choix volontaire facilitant la consommation de l’API par les développeurs externes ou internes.

---
#### Principe 5 Système à couches
Le principe d’architecture en couches dans REST signifie que la communication entre client et serveur peut passer par plusieurs intermédiaires, comme des proxys, des caches ou des  équilibreurs de charge. Ces couches supplémentaires améliorent la scalabilité, la sécurité et la gestion du trafic, tout en restant invisibles pour le client.

⟶ Exemple Spotify : Lorsque vous demandez des informations sur un artiste, la requête peut être servie par un cache intermédiaire pour accélérer la réponse, sans que l’utilisateur voie cette infrastructure complexe derrière. 

---


### Les Codes HTTP

_"Le protocole de communication informatique HTTP définit une liste de codes HTTP. Ces codes sont des numéros de 3 chiffres. La plupart des codes correspondent chacun à un type d'erreur, quelques-uns correspondent à un type de succès. Ces codes sont envoyés par le serveur HTTP au client HTTP afin de permettre à ce dernier de déterminer automatiquement si une requête a réussi, et sinon de connaître le type d'erreur."_

| INFORMATION                | SUCCESS                | REDIRECT                  | CLIENT ERROR        | SERVER ERROR                 |
| -------------------------- | ---------------------- | ------------------------- | ------------------- | ---------------------------- |
| 100-199                    | 200-299                | 300-399                   | 400-499             | 500-599                      |
| 100<br>Continue            | 200<br>OK              | 300<br>Multiple choices   | 400<br>Bad request  | 500<br>Internal Server Error |
| 101<br>Swtiching protocols | 201<br>Created         | 301<br>Moved Permanently  | 401<br>Unauthorized | 501<br>Not Implemented       |
| 102<br>Processing          | 202<br>Accepted        | 304<br>Not modified       | 403<br>Forbidden    | 502<br>Bad Gateway           |
| 103<br>Early hints         | 204<br>No Content      | 307<br>Temporary Redirect | 404<br>Not Found    | 503<br>Service Unavailable   |
|                            | 206<br>Partial Content | 308<br>Permanent Redirect | 409<br>Conflict     | 504<br>Gateway Timeout       |

---
### Langages et Frameworks
_Pour le développement d'API_

- Python ⟶ Django
- PHP ⟶ Laravel & Symfony
- Ruby ⟶ Rails
- Java & Kotlin ⟶ Spring
- Typescript & Javascript ⟶ NestJs & ExpressJs


---








# Séance 2 - Authentification et Autorisation

Les Enjeux de sécurité dans l'API se réunissent sur les points suivants qu'il faut proteger :
- Les **DONNEES SENSIBLES**
	- noms
	- identifiants
	- mots de passe
	- données personnelles
	- secrets d’application. 
 - L’**AUTHENTIFICATION**
	 vérifier que l’utilisateur ou le service qui fait la requête est bien celui qu’il prétend être.
 - L’**AUTORISATION**
	 s’assurer que que le client a le droit d’accéder à la ressource ou d’exécuter l’opération demandée.
- La **DISPONIBILITE**
	protéger l’API contre les attaques visant à la rendre indisponible (ex: déni de service, brute force)


## Failles de sécurité courantes & leur solution simple 

| INJECTION DE CODE<br><br>QUOI : injection de scripts JavaScript dans des pages vues par d’autres utilisateurs.<br> <br>IMPACT : vol de cookies, usurpation de session, actions non autorisées.<br><br>SOLUTION SIMPLE : échapper/encoder toute sortie HTML et Content Security Policy (CSP). | CROSS-SITE SCRIPTING (XSS)<br><br>QUOI : l’attaquant injecte du code dans des champs pour modifier/consulter la BDD.<br><br>IMPACT : fuite, modification ou suppression de données.<br><br>SOLUTION SIMPLE : utiliser un ORM ou des requêtes paramétrée avec une validation stricte des inputs. |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BRUTE FORCE<br><br>QUOI : essais massifs de combinaisons mot de passe/login.<br><br>IMPACT : prise de comptes si mots de passe réutilisés.<br><br>SOLUTION SIMPLE : rate limiting, CAPTCHA, MFA.                                                                                             | CROSS-SITE REQUEST FORGER (CSRF)<br> <br>QUOI : des requêtes malicieuses effectuées au nom d’un utilisateur authentifié.<br><br>IMPACT : actions non souhaitées (transfert, changement de mot de passe…).<br><br>SOLUTION SIMPLE : configuration du cookie d’authentification : SameSite=strict |

---
## L'authentification

L’authentification, c’est le processus qui permet à l’API de savoir qui est l’utilisateur. Le plus courant dans une API REST :
- le client envoie ses identifiants (email + password) une seule fois,
	
- le serveur vérifie et, s’ils sont valides, il renvoie un token d’accès (JWT),
	
- ensuite, chaque requête à l’API porte ce token dans le header, le serveur lit le token, identifie l’utilisateur et autorise ou non.

---
### Chiffrement
Stockage des mots de passe : Ne jamais stocker les mots de passe en clair !
	
-> **Le chiffrement transforme les données pour les rendre illisibles, mais réversibles grâce à une clé.**
	
-> Si la clé de chiffrement fuite, on peut retrouver les données chiffrées. C’est utile pour des données que l’on veut pouvoir relire.
	
-> Dans le cas d’un mot de passe souvent il n’est pas nécessaire de pouvoir relire le mot de passe.

---
### Le HASH
Transformer le mot de passe en une empreinte non réversible. Particularités :
- Le hash est à sens unique
	impossible de retrouver le mot de passe original.
	
 - On ajoute un salt (valeur aléatoire) 
	pour éviter que deux mots de passe identiques aient le même hash.
	
- Fonctions sécurisées : 
	- bcrypt
	- argon2
	- PBKDF2

Même si le mot de passe est hashé côté serveur, le mot de passe circule en clair depuis le client lors de la connexion, sans protection réseau, quelqu’un pourrait l’intercepter. C’est pour ça qu’on utilise HTTPS (TLS/SSL) : 
- **SSL (Secure Sockets Layer)** → ancien protocole qui servait à chiffrer la communication entre un client et un serveur pour éviter qu’un tiers lise ou modifie les données. 
	
- **TLS (Transport Layer Security)** → la version moderne et sécurisée de SSL, aujourd’hui utilisée partout à la place (SSL est obsolète). 
	
- **HTTPS (HyperText Transfer Protocol Secure)** → c’est le protocole HTTP qui passe à l’intérieur d’une connexion TLS, donc une version chiffrée et authentifiée du web (HTTP + TLS). 

⟶ Du coup, on n’a pas besoin de chiffrer nous-mêmes les données dans la requête.

---
### Access Token (JWT)

Le JWT (utilisé en REST) contient :
- l’identité de l’utilisateur (ex: id, email, rôle)
- une date d’expiration (courte)
- une signature faite avec une clé secrète

Le JWT est envoyé au client après authentification et transmis dans chaque requête :
Authorization: Bearer `<jwt>`

Le serveur ne garde pas d’état : il vérifie juste la signature et la validité du token à chaque appel*

| Avantages                                                               | Inconvénients                                                        |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Léger et stateless Facile à distribuer entre services Rapide à vérifier | Une fois émis, le token est valide jusqu’à expiration ⟶ pas facile à |
 “révoquer” sans liste noire
 Si volé, il donne accès jusqu’à sa fin de validité    |


# Séance 3


# Séance 4


# Révisions

- 6 outils pour dev des API
- Les 5 principes de l'API RESTFull
- Qu'est-ce qu'il faut protéger dans l'API
- 4 exemples de failles de sécurité

Glossaire
- JWT

DOM : Flutter dart, react, tu prends une page, et tu mets juste les blocs que 
