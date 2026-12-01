---
Sujet: Dév Mobile
Type: Cours
Date: 2026-01-06T12:00:00
Source: Camille Touron
Context: Ynov Toulouse Campus
Persona:
tags:
---


pour réaliser une bonne conception il faut pouvoir répondre aux questions suivantes :
1. C'est quoi le sujet, c'est quoi le projet ? est-ce que tu es sûr de pouvoir l'expliquer si jamais on te le demande ?
2. Avec quoi ?
3. Comment ça va fonctionner ?
4. Dans quel ordre

Salle : 112
Type FFP

Intervenant : Madame Camille Touron
Classe : Toulouse | INFO B3 DEV B

# Mardi 6 Janvier 2026 - Matin

La conception

SPOF
Single P Of Failure

1. Définir les fonctionnalitées : On veut faire quoi ?
2. la struture de données : avec quoi
3. les services : comment ? ex: UI, backend, serveur SMTP


Formaliser les idées
- cahier des charges
- UML
- Merise
- Schémas

SOLID : Single
KISS : Keep It Simple Stupide
YAGNI : You aren't gonna need it
DRY : **Don't Repeat Yourself**

Etude de cas :
- Cahier des charges

Questions fondamentales :
- Quel est le format ? Application mobile, site web, logiciel, embarqué ?
- Une interface utilisateur est-elle nécessaire ?
- Doit-on stocker/persister des données ? Si oui, sont-elles critiques ?
- Combien d'utilisateurs simultanés doit supporter la solution ?
- Quelles sont les localisation des utilisateurs ?
- ...

Scalabilité : augmenter les capacités d'une machine
Scalabilité verticale et horizontale


API : Rest, avec Nest, PostGree, Mail
Front : React avec Tailwind
Hébergement : Docker, OVH

Les principes SOLID
S : Single Responsability
	-> 
O : Open/Close
	-> Une entité logicielle (classe, module, service) doit être ouverte à l'extension mais fermée à la modification. Autrement dit : on doit pouvoir ajouter un comportement sans modifier le code existant
L : Liskov Substitution
	-> Toute instance d'une classe fille doit pouvoir remplacer une instance de sa classe parente sans altérer le comportement attendu du programme. Autrement dit : **si B hérite de A, alors B doit pouvoir être utilisé partout où A est attendue, sans surprise.**
I : Interface Segregation
	-> Les clients ne doivent pas dépendre d'interfaces qu'ils n'utilisent pas. Autrement dit : **mieux vaut plusieurs interfaces spécifiques qu'une seule interface générale trop lourde**
D : Dependency Inversion
	-> Les modules de haut niveau ne doivent pas dépendre des modules de bas niveau. Les deux doivent dépendre d'abstractions. Autrement dit : **on dépend d'interfaces, pas de classes concrètes.**


Interface = Classe
Interface =/= page web
Différence entre une interface et une classe abstraite, 


Pour le projet B3 il faudra présenter comment on a mis en place le projet

Design Pattern : Singleton (creational design pattern)
Singleton : une seule instance d'une classe, 
une bdd a un nombre de connexion limitée, donc

Design Pattern : Facade




# Mardi 6 Janvier 2026 - Aprem



Est-ce qu'on peut juste WebView pour l'application mobile

Arlo Kyro
Mendez Alvaro


Je suis délégué, je relaye des questions posée par mes camarades, pour l'administration de mon école, sujet : projet Unité Formation

nous avons un projet informatique dans lequel la consigne spécifie "Développer une application Android et/ou iOS", mais dans le tableau de compétences à valider il est inscrit "Développer une interface mobile", le tableau étant plus important que le paragraphe, je demande confirmation que ce qui est demandé est uniquement de réaliser une interface mobile (ou y a-t-il besoin de mettre en place toute une application Android et/ou iOS ?)

autre question : est-ce que le code source doit être remis où il n'y a que la présentation dont démo qui est notée ?
Est-ce que vous auriez la à laquelle nous passeront à l'oral, si ce n'est pas le cas, quand est-ce que nous pourrions avoir confirmation de cette date ?

Est-ce qu'un projet Y-Days peut être pris comme sujet libre pour ce projet Unité Formation (à condition que le projet Y-Days applique toutes les contraintes du projet UF) ?



la phrase par rapport aux cardinalités :

il peut y avoir entre 0 et n patients concernés par le consentement 
il y a 1 et 1 seul consentement qui concerne le patient 

ce n'est pas stocké en donné
seulement en mémoire pendant les calculs

ajouter le fait qu'on fait signer les droits, si quelqu'un arrive un an après pour te demander de supprimer la donnée, tu es dans l'obligation de supprimer la donnée


12/01/2026



Starter Pack


Les Diagrammes
- [x] DCU : diagramme de cas d'utilisation
- [ ] Diagramme d'activité : agencer tes 
- [ ] Diagramme de séquence
- [ ] Schéma de BDD


- [ ] Visuels des écrans


- Conception
	1. Vision
		1. Présentation du projet
	2. Cadrage
		1. Logique
	3. Plan
		1. Notes de suivi


4. Présentation du projet
5. Cadrage
6. Marche à suivre



il faut définir : QUOI ?
il faut définir : JUSQU'OU ?
il faut définir : COMMENT ? AVEC QUOI ?




Bon, je cherche à rédiger une méthode de conception, je dirais que pour n'importe quel projet, une bonne conception implique :
- présentation du projet clair et net
- cahier des charges (version brouillon du cadrage)
- arbre de référence (si référence il y a)
- un choix de ressources
- cadrage