---
Sujet: Administration de Base de Données
Type: Cours
Date: 2025-12-01T12:00:00
Source: Florent PRADEL
Context: Ynov Toulouse Campus
Persona:
tags:
---



# 🎓 ADMINISTRATION DE BASES DE DONNEES

## 🏫 Informations générales
- Intitulé : Administration de Bases de Données
- Institution : Ynov Campus Toulouse
- Formateur : Florent PRADEL
- Niveau : Bachelor 3

---
## 💡Intervenant

oc  Florent PRADEL
- CEICOM Solutions
- ERP (app qui sert à tout faire dans la box)*
- Analyse de données
- BDD erp (1000 de tables)
- 500Go

SQL ou NoSql
le relationnel compte pour 95%

manipuler de l'information

"La semaine d'un jour"
Il faut maitriser l'IA
On développe des agents, on peut en déployer des milliers
La place des dev dans l'IA

Sur dev un recul de 75%, c'est le bordel partout
Polyvalence, archi, data ingénieur

Rédiger un **rapport d'étonnement**
- intégration d'une nouvelle personne
- noter tout ce qui le surprend, toutes les questions : se demander pourquoi ils font ça ?

Pour l'intégration IA =/= déterministe
- gestion de planning
- l'optimisation des transports, des horaires
- l'analyse de la documentation interne

>Statut
>auto-entrepreneur
>tu vends du service

- sur l'urssaf
- auto-entrepreneur
- modèle de facture

- ferme de bot


Processus ETL
il va devoir définir ce système ETL, il le définit à partir d'une simple discussion
un des métiers les plus compliqués
très pointue, connaissance technique et générale
communication, 
"le métier", juste en discutant il faut définir 



---

## 📚 Contenu du cours
> Résumé structuré / plan du cours

1. Administration
2. Installation & Configuration
3. Gestion des Utilisateurs et Droits
4. Concepts fondamentaux

---

## 🧠 Notions clés

- **Procédure stockée** : une requête sql, stockée, lignes de code qui permettent de renvoyer une table
- 
- 

---

## 🗂 Notes détaillées
> Notes de cours, concepts expliqués

### 1. Administration 
Il faut bien choisir la BDD, c'est compliqué de changer

MySQL
- 1995 : Création de MySQL
- 2008 : Rachat par Sun Microwaves
- 2010 : Sun acquis par Oracle
- Versions majeures et innovations principales

MariaDB c'est une copie de MySQL
conseil : si on a n'importe quelle BDD à choisir, prendre MariaDB

- Les Interfaces

### 2. Installation & Configuration

Outils et interface d'administration
Besoin d'un IDE :
- Mysql Workbench (permet de se connecter à Oracle) : immonde
- HeidiSQL (portable)

L'IDE 

Installation de Mysql
- il faudra modifier le fichier ini sinon 


### 3. Gestion des Utilisateurs et Droits
SELECT, INSERT, UPDATE, DELETE

- Bonne pratique de sécurité
1 user par fonctionnalité de la base et bloquer les fonctionnalités

### 4. Concepts fondamentaux

Delete cascade
Clé : Primary Key, Foreign Key, elles servent à faire des index : pour les recherches
Table
Relation

- Normalisation
réduire la redondance des données
objectif : conserver une visibilité
chaque jointure nous rajoute un délai incompréssible
disque dur NVME

- SQL : Structured Query Language
	pas un langage d'appel, langage de GESTION de données
	- DML : SELECT - INSERT - UPDATE - DELETE
		que les données (ex: case excelle)
	- DDL : CREATE - ALTER - DROP
		structure (ex: supprime la table)
	- DCL : GRANT - REVOKE
	- TCL : BEGIN - TRAN - COMMIT - TRAN - ROLLBACK

Les requêtes de sélection
- La sélection SELECT
	- SELECT _[nom du champ]_ FROM _[nom de la table]_ ;
	
- Les jointure JOIN
	_SELECT [nom du champ] FROM [nom de la table 1]_
	JOIN _[nom de la table 2]_ ON _[nom du champ 1]_ = _[nom du champ 2]_ ;
	
- Les conditions WHERE
	_SELECT [nom du champ] FROM [nom de la table 1]
	JOIN [nom de la table 2] ON [nom du champ 1] = [nom du champ 2]_
	WHERE _[nom du champ 1]_ = _"toto"_ ;

DML : Data Manipulation Language
	_a faire_
- Opérateurs de comparaison
	- _a faire_
- Les fonctions
	- SUM()
	- MAX()
	- _a faire_
- Aggrégation
	- GROUP BY me donne une table résultante
- La condition HAVING
	- va agir sur les colonnes créés

Les Jointures
INNER JOIN : lien entre deux tables qui récupère, je prends que s'il y a correspondance 
LEFT JOIN : ça prend aussi les colonnes, je prends tous dans la table 


La jointure interdite, le CROSS JOIN
	_SELECT [nom du champ] FROM [nom de la table 1]_
	JOIN [nom de la table 2]
ça va donner une table renvoyant le produit matriciel des deux tables


Les Mots clés, uniques à chaque SGBD
- UNION : il faut strictement que les deux colonnes soit identiques
- MINUS : soustraction de deux tables
- LIMIT 10 : permet de limiter le nombre de résultat d'une requête
- EXPLAIN : permet de voir si la requête passe bien par les index
	**EXPLAIN** SELECT * FROM ma_table ;

Les index
- permet d'acceder plus rapidement aux données
- occupe de l'espace dans la BDD
- Convention de nommage
	- PK_ (Primary Key)
	- FK_ (Foreign Key)
	- UK_ (Unique Key)
	- UX_ (Unique Index)
	- IX_ (IndeX)

Index vs key : Dans MySQL, les index et les clés sont liés mais distincts. **Un index est une structure de données qui optimise les recherches, tandis qu'une clé est une contrainte qui garantit l'unicité ou l'intégrité des données**.


Importation et exportation de données
- Utiliser mysqldump pour exporter
- Utiliser mysqlimport pour exporter


### Séance - 04/12/2025

jeremy CAPOT

Quelle méthode je pourrais utiliser pour maintenir une autre base de données qui me permet d'affirmer que lorsqu'un 

RAID : méthode de sauvegarde

TRIGGER : déclancheur, on va l'accrocher à une structure et je vais pouvoir le configurer, les évenements ce sont UPDATE, INSERT..., ex: quand il y a un UPDATE tu fais nanana

mettre une mise à jour d'une table ou d'une bases de données, 






---

## 🧪 Exercices / pratiques
> Exercices faits ou à faire

- https://fxjollois.github.io/cours-sql/

- [[focus admin bdd 1 consigne]]

ALTER TABLE Film ADD COLUMN... : on écrit ALTER parce qu'on crée une table alternative à laquelle on ajoute une colonne avant de remplacer

EXPLAIN (ou EXPLAIN PLAN en fonction du SGBD) il montre physiquement quel est le chemin des données



---

## 🔄 Révisions
> Connaissances acquises, prises de conscience

---

## ✅ Validation / preuve
> Diplôme, certificat, projet final

---
## 🔗 Liens internes
> Liens vers concepts / fiches Isaac Nowill

- [[template_obs_class.in]]

---

## 📎 Fichiers liés
> Slides, PDF, devoirs, supports



