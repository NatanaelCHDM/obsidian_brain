

# Mini projet - License Management 

## 1. Contexte et Objectif 
- Suivi d’un parc de licences (avec ID et date de fin de validité). 
- Alerte proactive auprès du client en cas d’échéance proche. 
- Interface utilisateur pour visualiser et gérer les licences. 

## 2. Périmètre Fonctionnel 
### 2.1 Import des licences 
- Import manuel d’une ou plusieurs licences via : 
	- Interface graphique (upload CSV ou saisie manuelle). 
	- Champs obligatoires : ID Licence, Date de fin de validité, **Nom Client . 
- Validation des données (format date, unicité ID. 

### 2.2 Suivi et Visualisation 
- Écran principal : Tableau de bord des licences avec : 
	- Liste des licences ID, date d’expiration, statut). 
	- Filtrage par client, date, statut. 
- Statut calculé automatiquement : 
	- OK :  > 30 jours avant expiration. 
	- Alerte :  < 30 jours avant expiration. 
	- Expirée : date dépassée. 
- Graphiques (optionnel) : 
	- Répartition des licences par statut. 
	- Échéances à venir (timeline). 

### 2.3 Notifications / Alertes 
- Définir seuil d’alerte (par défaut  30 jours). 
- Envoi d’alerte : 
	- Email . 
	- Widget visuel (optionnel). 
- Possibilité d’exporter la liste des licences en CSV. 

## 3. Périmètre Technique
A définir par le partenaire 
Mise en place du MVC 

## 4. Interfaces Utilisateur 
- Écran 1 : Tableau de bord global 
	- Liste des licences + filtres. 
	- Indicateurs clés (nombre expirées, en alerte) (optionnel). 
- Écran 2 : Détail licence 
	- Informations complètes. 
	- Historique des alertes (optionnel). 
- Écran 3 : Import 
	- Upload CSV ou saisie manuelle. 

## 5. Alertes et Reporting 
- Fréquence de vérification : quotidienne. 
- Rapport mensuel : export CSV des licences expirées ou en alerte. 

## 6. Livrables 
- Modèle de données ThingWorx. 
- Mashups UI. 
- Services JavaScript / ThingWorx). 
- Documentation utilisateur et technique. 

## 7. Planning 
- Phase 1 : Conception (1 semaine). 
- Phase 2 : Développement (2/3 semaines). 
- Phase 3 : Tests et validation (1 semaine). 
- Phase 4 : Mise en production (1 semaine). 

## 8. Exemples de licence 
- Exemple 1 
	- ID Licence : "c41dfc30-e9854ff1-a83a-abce5607d0db" 
	- Date de fin de validité : "20251002" 
	- Nom Client : "4CAD / MES 03 l'ensemble"
