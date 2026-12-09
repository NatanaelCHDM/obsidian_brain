


# Note de Cadrage & Spécifications Fonctionnelles – Projet License Management

## 1. Note de cadrage

### 1.1 Contexte

Décrire le contexte général du projet. Exemple : suivi et gestion d’un parc de licences logicielles pour des clients internes ou externes.

### 1.2 Objectifs du projet

Lister les objectifs principaux du projet : visualiser, suivre, alerter, importer/exporter les licences.

### 1.3 Périmètre fonctionnel

Définir le périmètre des fonctionnalités couvertes (import CSV, tableau de bord, alertes, export CSV, etc.).

### 1.4 Enjeux et bénéfices attendus

Décrire les gains pour les utilisateurs et pour l’entreprise (meilleur suivi, réduction des oublis, automatisation des alertes, etc.).

### 1.5 Livrables attendus

• Modèle de données ThingWorx  
• Mashups (UI)  
• Services (JavaScript)  
• Alertes email  
• Documentation utilisateur et technique

### 1.6 Planning prévisionnel

Phase 1 – Conception : 1 semaine  
Phase 2 – Développement : 2 à 3 semaines  
Phase 3 – Tests / Validation : 1 semaine  
Phase 4 – Mise en production : 1 semaine

  

## 2. Spécifications Fonctionnelles

### 2.1 Description générale

Le système permet de gérer des licences logicielles identifiées par un ID unique, une date de fin de validité et un nom de client. Les licences expirées ou proches de l’expiration génèrent des alertes automatiques.

### 2.2 Données manipulées

• ID Licence (unique)  
• Nom Client  
• Date de fin de validité  
• Statut (calculé automatiquement)  
• Email client (optionnel)

### 2.3 Règles de gestion

• Statut = 'OK' si la date d’expiration > 30 jours.  
• Statut = 'Alerte' si la date d’expiration ≤ 30 jours.  
• Statut = 'Expirée' si la date d’expiration est dépassée.  
• Seuil d’alerte configurable.  
• ID Licence doit être unique.

### 2.4 Fonctionnalités principales

1. Import manuel (CSV ou formulaire)  
2. Validation des données (format date, unicité ID)  
3. Tableau de bord (liste, filtres, statut)  
4. Détail licence (édition, suppression)  
5. Notifications automatiques (email)  
6. Export CSV des licences

### 2.5 Interfaces utilisateur

• Écran 1 – Tableau de bord global : liste, filtres, indicateurs clés.  
• Écran 2 – Détail licence : informations complètes, édition.  
• Écran 3 – Import licences : upload CSV, saisie manuelle.

### 2.6 Scénarios d’usage

Exemple :  
1. L’utilisateur importe un fichier CSV de licences.  
2. Le système valide les données et met à jour la base.  
3. Un service planifié vérifie chaque jour les licences proches de l’expiration.  
4. Des alertes sont envoyées par email aux clients concernés.

### 2.7 Exigences non fonctionnelles

• Vérification quotidienne automatique.  
• Interface responsive et claire.  
• Temps de réponse inférieur à 2 secondes.  
• Sécurité des données clients.

### 2.8 Documentation et tests

• Guide utilisateur (import, filtrage, export).  
• Guide technique (services, modèle de données).  
• Plan de tests : validation de chaque service et écran.