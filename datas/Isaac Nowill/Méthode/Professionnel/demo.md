12/01/2026



# 1️⃣ Liste des livrables professionnels (projet de cette ampleur)

Même pour un _mini-projet_, un client attend des livrables clairs, structurés et rassurants.  
Voici la **liste complète et réaliste** (sans sur-promesse).

---

## 📦 Livrables fonctionnels

### 1. Application fonctionnelle (livrable principal)
- Application déployée et utilisable
- Fonctionnalités conformes au cahier des charges :
    - Import des licences (CSV + saisie manuelle)
    - Calcul automatique des statuts
    - Tableau de bord avec filtres
    - Alertes (email / visuelles si implémentées)
    - Export CSV

➡️ **C’est ce que tu vas principalement démontrer**

---

## 🧠 Livrables techniques

### 2. Modèle de données (ThingWorx)
- Description des entités :
    - Licence
    - Client (si séparé)
    - Alertes (si existant)
- Champs, types, règles de validation
- Relations entre objets

📄 Format :
- Document PDF ou Word
- Schéma simple (table ou diagramme)
---

### 3. Architecture technique
- Présentation de l’architecture MVC mise en place :
    - Model : Things / DataShapes
    - View : Mashups
    - Controller : Services JavaScript
- Flux principaux :
    - Import CSV
    - Calcul du statut
    - Envoi d’alertes
    - Export CSV

📄 Format :
- 1–2 pages max
- Diagramme simple (même PowerPoint)
---

### 4. Code source
- Services JavaScript ThingWorx
- Mashups
- Scripts d’import/export
- Stocké dans :
    - Git (idéalement)
    - Ou export ThingWorx

➡️ Même si le client ne le lit pas, **il doit savoir qu’il existe**

---

## 📘 Livrables documentaires

### 5. Documentation utilisateur

**Centrée métier, pas technique**

Contenu :

- Objectif de l’application
    
- Accès à l’application
    
- Utilisation :
    
    - Importer une licence
        
    - Lire les statuts
        
    - Filtrer
        
    - Exporter
        
- Comprendre les alertes
    

📄 Format :

- PDF / Word
    
- Captures d’écran
    

---

### 6. Documentation technique

**Destinée à un futur mainteneur**

Contenu :

- Description du modèle de données
    
- Description des services clés
    
- Paramétrage des alertes
    
- Points d’extension possibles
    

---

## 📊 Livrables de validation

### 7. Cahier de tests / validation

- Tests fonctionnels réalisés
    
- Cas principaux validés :
    
    - Import valide / invalide
        
    - Calcul de statut
        
    - Déclenchement d’alertes
        
    - Export CSV
        

➡️ Très rassurant pour le client

---

### 8. Procès-verbal de validation (optionnel mais pro)

- Fonctionnalités validées
    
- Éventuelles remarques / axes d’amélioration
    
- Accord de passage à l’étape suivante
    

---

## 🚀 Livrables projet

### 9. Backlog / axes d’évolution (optionnel)

- Multi-clients avancé
    
- Historique des alertes
    
- Dashboard avancé
    
- Paramétrage des seuils par client
    

➡️ Montre que tu penses **au futur**, pas seulement à “livrer”

---

# 2️⃣ Déroulé de la démonstration client (Lead Dev)

Voici un **script de présentation** prêt à l’emploi.  
Tu peux quasiment le lire à l’oral.

---

## 🎯 1. Introduction (2–3 minutes)

> _“Bonjour, merci pour votre disponibilité.  
> L’objectif de ce point est de vous présenter l’application de gestion des licences que nous avons développée, de vous montrer comment elle répond au cahier des charges, et de recueillir vos premiers retours.”_

👉 Tu poses le cadre :

- Pas une démo technique
    
- Une validation fonctionnelle
    

---

## 🧩 2. Rappel du besoin (1 minute)

> _“Pour rappel, le besoin initial était de pouvoir suivre un parc de licences, anticiper les échéances, et disposer d’une interface simple pour importer, visualiser et alerter.”_

➡️ Tu montres que **tu as compris le métier**

---

## 🖥️ 3. Présentation globale de l’application (2 minutes)

> *“L’application s’articule autour de trois écrans principaux :

1. Un tableau de bord global
    
2. Un écran de détail d’une licence
    
3. Un écran d’import des licences”*
    

➡️ Vue macro avant le détail

---

## 📊 4. Démonstration fonctionnelle (le cœur)

### 4.1 Tableau de bord – Suivi des licences

> _“Ici, nous avons la vue principale.  
> On retrouve la liste des licences avec leur ID, leur date d’expiration et leur statut calculé automatiquement.”_

Tu montres :

- Statuts (OK / Alerte / Expirée)
    
- Filtres (client, statut, date)
    

> _“Le statut est recalculé automatiquement en fonction de la date courante et du seuil d’alerte.”_

---

### 4.2 Détail d’une licence

> _“En cliquant sur une licence, on accède à son détail :  
> les informations complètes et, le cas échéant, l’historique des alertes.”_

➡️ Valeur : traçabilité

---

### 4.3 Import des licences

> _“Les licences peuvent être importées soit via un fichier CSV, soit manuellement.”_

Tu montres :

- Validation des champs
    
- Gestion des erreurs
    
- Unicité de l’ID
    

> _“Cela permet d’éviter toute incohérence dans les données.”_

---

### 4.4 Alertes et export

> _“Un contrôle quotidien vérifie les échéances et déclenche les alertes selon le seuil défini.”_

> _“Il est également possible d’exporter la liste des licences en CSV, par exemple pour un reporting mensuel.”_

---

## 🧠 5. Architecture & qualité (très court)

> _“D’un point de vue technique, l’application repose sur une architecture MVC claire, ce qui facilite la maintenance et les évolutions futures.”_

➡️ Pas de code à l’écran  
➡️ Tu rassures sans ennuyer

---

## ✅ 6. Conformité au cahier des charges (1 minute)

> _“À ce stade, l’ensemble des fonctionnalités prévues dans le cahier des charges a été implémenté et testé.”_

Tu peux afficher un tableau de correspondance rapide :

- Besoin → Fonction
    

---

## 🚀 7. Axes d’évolution (bonus pro)

> _“Pour aller plus loin, plusieurs pistes d’évolution sont possibles :  
> – Historisation plus avancée  
> – Tableaux de bord graphiques  
> – Paramétrage des alertes par client”_

➡️ Tu montres une **vision produit**

---

## 🗣️ 8. Conclusion & feedback

> _“Je vous propose maintenant de recueillir vos retours :  
> est-ce que l’outil correspond à vos attentes métier ?  
> Souhaitez-vous des ajustements ou compléments ?”_

---

# 🎯 Ce que le client doit ressentir

À la fin :

- ✔️ “Le besoin est compris”
    
- ✔️ “L’outil est sérieux”
    
- ✔️ “Le développeur est fiable”
    
- ✔️ “Le projet peut évoluer”
    

---

Si tu veux, au prochain message, je peux :

- t’aider à préparer **un PowerPoint de démo**
    
- t’écrire **un script oral encore plus naturel**
    
- t’aider à préparer les **questions pièges du client** 😄









