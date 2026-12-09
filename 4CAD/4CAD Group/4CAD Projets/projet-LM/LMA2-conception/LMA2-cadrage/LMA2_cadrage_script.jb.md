

pas besoin de déploiement
mais on le garde parce que Christopher ourrait nous demander de faire une documentation sur le déploiement en local


Maintenant nous passons à la phase de Cadrage, donc on cherche sur Internet, pour faire les schémas (schémas de base, tout ce qu'on a en tête), l'objectif c'est de poser
le design comprenne
l'outil 4CAD c'est draw.io

excalidraw


Alors de quoi y a-t-il besoin besoin pour un bon cadrage

# Exemple de sommaire
### Description du fondement et explication du besoin
### Détermination des objectifs et des buts
### Liste des livrables majeurs
### Fixation des limites
### Explicitation des contraintes et des risques
### Identification et analyse des parties prenantes / modalités de communication
### Mise en œuvre du management de projet et gouvernance
#### La gouvernance
#### Les étapes du projet avec les responsabilités
#### Les méthodes et outils utilisés
### Construction de l’équipe projet
### Fixation des échéances
### Validation des ressources dédiées
### Rédaction de la note de cadrage
### Tenue de la réunion de lancement



# Exemple de contenu :
### Description du fondement et explication du besoin
_**Exemple**_

L’entreprise souhaite centraliser et optimiser la gestion des relations clients. Pour cela elle veut mettre en place un outil unique pour l’équipe commerciale. Cette initiative répond à un besoin clair de structurer et de digitaliser les processus de vente.
### Détermination des objectifs et des buts
_**Exemple**_

Le but est d’augmenter la productivité des commerciaux et d’améliorer la satisfaction client. Les KPI :

- Réduction du temps de traitement des données clients
- Augmentation du taux de conversion des prospects.
### Liste des livrables majeurs
_**Exemple**_

Livrables :

- Livraison d'un logiciel avec les champs personnalisés adaptés aux besoins de l’équipe commerciale.
- Formation des utilisateurs pour s’assurer de la bonne prise en main de l’outil.
- Guide d’utilisation et documentation sur les bonnes pratiques.
- Mise en place des rapports et tableaux de bord pour le suivi des performances.
### Fixation des limites
_**Exemple**_

Le projet concerne uniquement l’équipe commerciale. Les intégrations avec les systèmes de comptabilité ou les processus de support client ne sont pas couvertes. Cela garantit que l'équipe reste focalisée sur les besoins spécifiques du département commercial, sans risquer d'être distrait par des enjeux techniques ou organisationnels liés à d'autres départements.
### Explicitation des contraintes et des risques
_**Exemple**_

Contraintes et risques du projet Customer Relationship Management :

- Disponibilité limitée des commerciaux pour les sessions de formation en raison de leur activité commerciale.
- Risque de résistance au changement, nécessitant un accompagnement personnalisé.
- Contraintes techniques liées à la migration des données clients depuis d’anciens systèmes.
### Identification et analyse des parties prenantes / modalités de communication
_**Exemple**_

Parties prenantes :

- [**Sponsor**](https://www.manager-go.com/gestion-de-projet/glossaire/sponsor) : directeur commercial, garant des ressources et du soutien nécessaire.
- **Utilisateurs finaux** : commerciaux et responsables des ventes, principaux bénéficiaires du système.
- **Équipe IT** : support technique pour l'installation et la configuration.
- **Organisation de la communication** : réunions hebdomadaires de suivi, newsletters internes pour informer de l’avancement, documentation partagée sur l’intranet.
### Mise en œuvre du management de projet et gouvernance
_**Exemple**_

- Méthodologie Agile pour permettre des ajustements en fonction des retours des utilisateurs.
- Chef de projet dédié pour coordonner les différentes phases et assurer le respect des échéances.
#### La gouvernance

#### Les étapes du projet avec les responsabilités

#### Les méthodes et outils utilisés

### Construction de l’équipe projet
_**Exemple**_

- Chef de projet, responsable de la coordination globale.
- Consultant CRM pour la configuration de l’outil.
- Formateur pour l’accompagnement des utilisateurs.
- Représentants des commerciaux pour remonter les besoins et valider les configurations.
### Fixation des échéances
_**Exemple**_

- Début du projet : semaine 1.
- Configuration initiale de l'outil: semaines 2 à 4.
- Formation des utilisateurs : semaines 5 à 6.
- Go-live (mise en production) : semaine 7.
- Support post-déploiement et ajustements : semaines 8 à 10.
### Validation des ressources dédiées
_**Exemple**_

- Budget alloué pour l’achat des licences.
- Salle de formation réservée pour les sessions utilisateurs.
- Expert externe pour la configuration avancée.
### Rédaction de la note de cadrage

### Tenue de la réunion de lancement


# Liste des Schémas :
- **Schéma de contexte fonctionnel** montrant les utilisateurs, l’application LMA et les flux principaux (import, consultation, alertes).
- **Diagramme de composants / architecture logique (MVC)** pour illustrer la séparation Front / Services / Données.
- **Matrice des risques** (probabilité / impact) pour prioriser les actions de mitigation.
- **RACI simplifié** pour clarifier les rôles et responsabilités.
- **Planning macro (diagramme de Gantt)** pour visualiser les phases et jalons.
- **Présentation synthétique** incluant vision, périmètre, planning et architecture macro.


Parfait — voici **l’ensemble des livrables demandés**, en version **ASCII / tableaux**, prêts à être intégrés dans un document de cadrage, un support de soutenance ou expliqués à l’oral.

---

# 1️⃣ Schéma de contexte fonctionnel (ASCII)

Objectif : montrer **qui utilise quoi** et **quels sont les flux principaux**.

```
+--------------------+
|  Utilisateur       |
|  (Client / Métier) |
+---------+----------+
          |
          | Consultation / Actions UI
          v
+-------------------------------+
|   Application LMA             |
|   (License Management App)    |
|-------------------------------|
| - Tableau de bord             |
| - Détail licence              |
| - Import / Export             |
+---------+----------+----------+
          |          |
          | Import   | Alertes
          | CSV      | (Email / Visuel)
          v          v
+----------------+   +-------------------+
| Fichiers CSV   |   | Service Email     |
| (Import/Export)|   | / Notifications  |
+----------------+   +-------------------+
```

📌 **Quand l’utiliser**  
➡️ Début de cadrage, pour expliquer rapidement **le périmètre fonctionnel et les interactions**.

---

# 2️⃣ Diagramme de composants – Architecture logique (MVC)

Objectif : illustrer la **séparation des responsabilités**.

```
+----------------------+
|        VIEW          |
|  Mashups ThingWorx   |
|----------------------|
| - Tableau de bord    |
| - Détail licence     |
| - Import CSV         |
+----------+-----------+
           |
           | Bindings / Appels services
           v
+----------------------+
|      CONTROLLER      |
|  Services ThingWorx  |
|----------------------|
| - CRUD Licences      |
| - Calcul statuts     |
| - Alertes            |
| - Import / Export    |
+----------+-----------+
           |
           | Accès données
           v
+----------------------+
|        MODEL         |
|  DataShapes / Things |
|----------------------|
| - Licence            |
| - Client             |
| - Paramètres alerte  |
+----------------------+
```

📌 **Quand l’utiliser**  
➡️ Partie **périmètre technique / conception**, pour rassurer sur la robustesse et la maintenabilité.

---

# 3️⃣ Matrice des risques (probabilité / impact)

Objectif : prioriser les risques et montrer une **démarche proactive**.

| ID  | Risque identifié                          | Probabilité | Impact | Niveau    | Action de mitigation       |
| --- | ----------------------------------------- | ----------- | ------ | --------- | -------------------------- |
| R1  | Données CSV incorrectes ou incomplètes    | Élevée      | Moyen  | 🔴 Haut   | Validation + contrôles     |
| R2  | Évolution du périmètre en cours de projet | Moyen       | Élevé  | 🔴 Haut   | Cadrage validé / arbitrage |
| R3  | Mauvaise adoption par les utilisateurs    | Moyen       | Moyen  | 🟠 Moyen  | UI simple + doc            |
| R4  | Sous-estimation de la charge              | Faible      | Élevé  | 🟠 Moyen  | Marge d’erreur intégrée    |
| R5  | Problème d’envoi d’alertes email          | Faible      | Moyen  | 🟢 Faible | Tests + logs               |

📌 **Quand l’utiliser**  
➡️ Lors de la validation du cadrage / GO-NO GO.

---

# 4️⃣ RACI simplifié

Objectif : clarifier **qui fait quoi**, éviter les zones grises.

|Activité / Rôle|Sponsor / Client|Chef de projet|Dev|Utilisateurs|
|---|---|---|---|---|
|Cadrage & périmètre|A|R|C|C|
|Conception fonctionnelle|C|R|C|C|
|Conception technique|C|A|R|I|
|Développement|I|A|R|I|
|Tests & recette|A|R|C|R|
|Mise en production|A|R|C|I|

Légende :

- **R** = Responsable
    
- **A** = Accountable (valide)
    
- **C** = Consulté
    
- **I** = Informé
    

📌 **Quand l’utiliser**  
➡️ Gouvernance & organisation projet.

---

# 5️⃣ Planning macro – Diagramme de Gantt (tableau)

Objectif : visualiser **les phases et jalons**, sans micro-détail.

|Phase|Semaine 1|Semaine 2|Semaine 3|Semaine 4|Semaine 5|Semaine 6|
|---|---|---|---|---|---|---|
|Conception|████████||||||
|Développement||████████|████████|████████|||
|Tests & validation||||████████|||
|Mise en production|||||████████||
|Support / Ajustements||||||████████|

📌 **Quand l’utiliser**  
➡️ Présentation planning, soutenance, validation client.

---

# 6️⃣ Présentation synthétique – Liste des sujets à aborder

👉 **Structure recommandée pour une prestation synthétique (10–15 min)**

### 1. Contexte & vision

- Problématique de gestion des licences
    
- Objectifs du projet LMA
    
- Valeur apportée
    

### 2. Périmètre fonctionnel

- Fonctions clés (import, suivi, alertes)
    
- Ce qui est inclus / exclu
    
- Vision V1
    

### 3. Architecture & principes techniques

- Choix ThingWorx
    
- MVC
    
- Séparation Front / Services / Données
    

### 4. Organisation & gouvernance

- Parties prenantes
    
- Rôles et responsabilités
    
- Méthodologie projet
    

### 5. Planning & charge

- Phases
    
- Jalons clés
    
- Charge globale (~25 j)
    

### 6. Risques & sécurisation

- Principaux risques
    
- Actions de mitigation
    
- Marge d’erreur
    

### 7. Conclusion

- Validation du cadrage
    
- Décision de lancement
    
- Prochaines étapes
    

---

## 💡 Conseil soutenance / client

👉 Explique **les schémas**, ne les lis pas.  
👉 Montre que **tout est maîtrisé avant de développer**.

Si tu veux, je peux :

- transformer tout ça en **slides prêts à projeter**,
    
- t’aider à préparer un **discours oral** associé à chaque schéma,
    
- ou vérifier que tout est **parfaitement aligné avec ton chiffrage**.