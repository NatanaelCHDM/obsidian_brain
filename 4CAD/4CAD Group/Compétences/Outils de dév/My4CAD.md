
# Guide d'utilisation Interne - My4CAD version 2

Portail de suivi, gestion et résolution d'incidents 

# Introdction
My4CAD Version 1 :
- Contrat HOTLINE -> My4CAD Maintenance
- Contrat EVOLUTION -> My4CAD Support
- Facturation en temps réel
- 3 niveaux de contrats (options adaptées et évolutives)
- 4 niveaux de support (responsabilités définies)
- Flux processés
- Vocabulaire unique

My4CAD Version 2 :
- Facturation prépayée
- Date de validité limitée dans le temps, définie lors de la signature du contrat
- Suivi de la consommation en temps réel



---
---
---

# Les offres et les niveaux de service

## Deux types de contrats :

### Contrat Maintenance

- INC simple (dysfonctionnement ou anomalie)
- Conseil (recommandations fournies aux utilisateurs finaux)
	- Au-delà du 1/4 d'heure, il s'agit d'assistance

---
### Contrat Support

- Expertise
- INC Complexe
- Demande de service
- Problem management
- MCO
- Care

---

### 3 niveaux de services

My4CAD Support niveau 1
- services : déclaration des incidents, new progiciel, connaissances SAGE, déclaration des anomalies, correctifs, conseil, expertise, incidents complexes, demande de service
- outils : ERP, PLMn CRM, SIMU, ESB, BI, DEMAT, IOT
My4CAD Support niveau 2
- service++ : problem management
My4CAD Support niveau 3
- service++ : Avantages SLA, priorisation, ressources dédiées




---
---
---

# Les responsables et les pilotes
## Le responsables
Supervision du processus de gestion des tickets jusqu'à sa facturation

---
## Le Pilote
2 types de pilotes
- Pilote de niveau 1 et 2 - consultant support
- Pilote de niveau 3 - consultant fonctionnel

---
## Les niveaux de support
Support niveau 1
- premier diagnostic
- restauration des services rapide
Support niveau 2
- identification et correction des sources d'erreur récurrentes
Support niveau 3
- appelé que si : compléxité élevé
Support niveau 4
- support éditeur

---
## Les différents rôles
3 différents rôles
- Rôle du responsable :
	- opérations quotidiennes
	- amélioration continue
	- gestion qualité
	- coordination et communication
	- gestion des connaissances
	- gestion des escalades (problèmes critiques)
	- suivi, reporting et consommation
- Rôle du helpdesk :
	1. Reception et enregistrement de l'incident
	2. Qualification de l'incident
	3. Diagnostic et résolution de premier niveau
	4. Escalade si nécessaire
	5. Communication avec l'utilisateur
	6. Clôture de l'incident
- Rôle du L2 :
	1. Reception et analyse des incidents
	2. Diagnostic approfondi
	3. Résolution des incidents
	4. Documentation et communication
	5. Escalade au niveau supérieur





---
---
---

# Les SLA et la priorisation

## Déterminer le SLA
Service Level Agreement
Accord du Niveau de Service

---
## Comment Déterminer le SLA
Deux facteurs :
- le type de fonction 
	- critique
	- non-critique
- niveau de perturbation
	1. utilisation perturbée
	2. utilisation fortement perturbée
	3. utilisation impossible

---

|                       | UTILISATION IMPOSSIBLE | UTILISATION FORTEMENT PERTURBEE | UTILISATION PERTURBEE |
| --------------------- | ---------------------- | ------------------------------- | --------------------- |
| Fonction critique     | BLOQUANT               | MAJEUR                          | STANDARD              |
| Fonction non-critique | MAJEUR                 | STANDARD                        | STANDARD              |

---
## Priorisation des Tiquets

| URGENCE / IMPACT BUSINESS | FORT | MOYEN | FAIBLE |
| ------------------------- | ---- | ----- | ------ |
| FORT                      | P1   | P2    | P3     |
| MOYEN                     | P2   | P2    | P3     |
| FAIBLE                    | P3   | P3    | P4     |




---
---
---

# L'interface utilisateur

## La page d'accueil
Composée de :
1. Barre de navigation
2. Paramètres et notifications
3. zone centrale (solde, contrats, nombre d'incidents, services en cours)
4. boutons d'action
5. raccourcis utiles

---
## Côté Connexateur
Acceder au portail My4CAD
se connecter avec le compte Salesforce (avec le SSO)
https://login.salesforce.com/

- Regarder les SLA
	
- Jouer avec les filtres
	
- /!\ IL EST INTERDIT DE MODIFIER UNE REQUETE EXISTANTE. Pour personnaliser votre vue, vous devez préalablement cloner la requête.
	
- Personnaliser l'interface en fonction des colonnes qui m'intéressent




---
---
---

# Le traitement des incidents simples (à revoir)

## La Procedure

Quand on rentre dans une requête :
- L'objet de la requête
- La qualification de la requête
- Le traitement (plusieurs onglets)
- ...

Escalader sert à transmettre le problème à un membre supérieur




---
---
---

# Le traitement des incidents complexes (à revoir)

L'affection / le temps / le status de la requête sont des éléments de suivi prépondérents

Doivent évoluer au grès du traitement





---
---
---

# Les demandes de service (a revoir)

Si la demande dure moins de 4h, c'est un L2
Supérieur à 4h la demande est escaladée au niveau L3

/!\ Dans une démarche d'amélioration continue, les feedbacks des clients ainsi que les données des tickets résolus sont analysés afin d'identifier les tendances et les axes d'amélioration





---
---
---

# Les règles de facturation

## My4CAD Version 1 :

image à upload

---

## My4CAD Version 2 :

la facturation repose sur l'achat par le client d'un nombre d'heures, lesquelles alimentent le solde de son contrat de support.

