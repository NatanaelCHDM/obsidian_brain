![[LMA-diag-mashup-tree.png]]





![[LMA-wireframes-ui-mc.png]]


- **Menu principal** (en haut ou à gauche) :
    - Tableau de bord licences
    - Détail d’une licence
    - Importer des licences
> Navigation : via boutons ou onglet (Tab / Menu Widget)
---
## Écran 1 — Tableau de bord global (Vue synthétique)
### 🔹 Données brutes à afficher :
- ID Licence
- Nom Client
- Date de fin de validité
- Statut licence (OK / Alerte / Expirée)
- Jours restants avant expiration
- Seuil d’alerte configuré (30 jours par défaut)
- Nombre total de licences
- Nombre de licences en alerte
- Nombre de licences expirées
- Nombre de licences valides
- Répartition par statut (OK / Alerte / Expirée)
- Liste des licences triée par date d’expiration
### ⚙️ Actions / Boutons :
- Bouton **Actualiser les données**
- Bouton **Filtrer par client / statut / date**
- Bouton **Exporter en CSV**
- Bouton **Accéder au détail d’une licence** (ex : clic sur ligne du tableau)
- (Optionnel) **Afficher / masquer graphiques**
### 🧩 Blocs logiques :
1. **Bloc “Indicateurs clés”**
    - Nombre total, en alerte, expirées (Value Display / KPI Widget)
2. **Bloc “Tableau principal”**
    - DataGrid avec filtres (Nom Client, Statut, Date)
3. **Bloc “Visualisation”**
    - Graphique circulaire (Répartition par statut)
    - Timeline ou histogramme (échéances à venir)
4. **Bloc “Actions globales”**
    - Export CSV, Actualiser

---
## Écran 2 — Détail d’une licence (Vue individuelle)

### 🔹 Données brutes à afficher :
- ID Licence
- Nom Client
- Date de fin de validité
- Statut actuel
- Date de création / d’import
- Jours restants avant expiration
- Seuil d’alerte applicable
- Historique des notifications envoyées (date, type d’alerte, état d’envoi)
- Historique des modifications (si gestion manuelle activée)
### ⚙️ Actions / Boutons :
- Bouton **Modifier les informations** (si autorisé)
- Bouton **Supprimer la licence**
- Bouton **Retour au tableau de bord**
- (Optionnel) Bouton **Renvoyer alerte email**
- (Optionnel) Bouton **Afficher journal complet**
### 🧩 Blocs logiques :
1. **Bloc “Informations principales”**
    - ID, Nom Client, Date fin, Statut, Jours restants
2. **Bloc “Paramètres d’alerte”**
    - Seuil, dernier envoi, statut de la notification
3. **Bloc “Historique”**
    - Liste des alertes ou actions passées
4. **Bloc “Actions de gestion”**
    - Modifier / Supprimer / Retour

---
## Écran 3 — Import de licences (Gestion de l’entrée de données)

### 🔹 Données brutes à afficher / saisir :
- Fichier CSV à importer
- (ou) Saisie manuelle :
    - ID Licence
    - Nom Client
    - Date de fin de validité
- Résumé des données importées (prévisualisation avant validation)
- Message de validation ou d’erreur (format date, doublon ID, etc.)
### ⚙️ Actions / Boutons :
- Bouton **Sélectionner un fichier CSV**
- Bouton **Importer**
- Bouton **Ajouter manuellement une licence**
- Bouton **Enregistrer**
- Bouton **Annuler / Réinitialiser**
- Bouton **Retour au tableau de bord**
### 🧩 Blocs logiques :
1. **Bloc “Import de fichier”**
    - Upload CSV + prévisualisation
2. **Bloc “Saisie manuelle”**
    - Champs individuels + validation
3. **Bloc “Validation et contrôle”**
    - Message d’erreur ou succès
    - Résumé des lignes valides / invalides
4. **Bloc “Actions de retour”**
    - Retour / Annulation

---

## Synthèse d’ensemble (vue conceptuelle)

|Écran|Objectif principal|Type de données|Composants clés ThingWorx|
|---|---|---|---|
|**1. Tableau de bord global**|Supervision & pilotage|Agrégées + listes|Grid, KPI, Chart, Timeline|
|**2. Détail licence**|Consultation individuelle|Unique (1 licence)|Labels, Value Display, DataGrid|
|**3. Import licences**|Entrée de données|Saisie ou fichier|FileUpload, TextBox, Grid preview|


