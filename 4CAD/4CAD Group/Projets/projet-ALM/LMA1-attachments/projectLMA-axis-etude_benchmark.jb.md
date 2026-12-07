
# Benchmark – Interfaces de gestion de licences

| Critère / Fonction                         | Exemples observés (SaaS / Open Source)                                         | Analyse et enseignements pour ThingWorx                                                                      | Application concrète dans le projet                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard principal**                    | ServiceNow ITSM, GLPI, ManageEngine                                            | Tableau central avec colonnes ID Licence, Client, Date expiration, Statut ; filtres par client et par statut | Mashup Dashboard ThingWorx : Grille avec colonnes ID, Client, DateFin, Statut. Filtres dynamiques par client, date et statut              |
| **Statut des licences**                    | Couleurs : vert = OK, orange = Alerte, rouge = Expirée                         | Codes couleur simples pour alerter visuellement l’utilisateur                                                | Calcul automatique du statut dans ThingWorx via service JS. Couleurs appliquées dans grille ou widget KPI                                 |
| **Filtrage et tri**                        | Tableau interactif, possibilité de filtrer par client, date, statut            | Filtres visibles en haut du tableau, tri clic-colonne                                                        | Mashup : filtres dynamiques avec DataGrid ThingWorx et possibilité de tri par colonne                                                     |
| **Import licences**                        | CSV upload avec validation (Flexera, ManageEngine)                             | Vérification des champs obligatoires et unicité ID avant intégration                                         | Mashup Import : bouton upload CSV + service de validation JS + messages d’erreur/succès                                                   |
| **Export / Reporting**                     | Export CSV ou Excel                                                            | Permet au client de récupérer ses données pour analyse externe                                               | Service ThingWorx : export CSV filtré selon les critères du tableau                                                                       |
| **Alertes / notifications**                | Emails automatiques avant expiration, badge visuel (ServiceNow, Snow Software) | Alerte proactive visible dans dashboard + notification email                                                 | Timer ThingWorx quotidien → calcul statut → envoi email si licence en alerte. Optionnel : widget visuel pour nombre de licences en alerte |
| **Graphiques / visualisation optionnelle** | PowerBI, Tableau, dashboards GLPI                                              | Diagramme répartition par statut, timeline des expirations                                                   | Widget ThingWorx : graphique camembert ou histogramme pour répartition statuts, timeline simple pour échéances                            |
| **Navigation / ergonomie**                 | Menu clair, accès rapide au détail licence                                     | Un clic pour accéder au détail d’une licence, bouton retour dashboard                                        | Mashup : bouton “Voir détail” dans DataGrid → Mashup Détail Licence                                                                       |
### Synthèse pour le projet ThingWorx

1. **Dashboard central (Mashup 1)**
    - Grille DataGrid avec ID, Client, DateFin, Statut
    - Filtres dynamiques par client, date et statut
    - Statut coloré automatiquement (vert / orange / rouge)
    - Possibilité de cliquer sur une ligne pour voir le détail
2. **Détail licence (Mashup 2)**
    - Affichage complet des informations de la licence
    - Historique des alertes (optionnel)
3. **Import licences (Mashup 3)**
    - Upload CSV ou saisie manuelle
    - Validation des champs obligatoires (ID unique, date valide)
    - Messages d’erreur ou succès visibles à l’écran
4. **Alertes et notifications**
    - Timer quotidien ThingWorx pour vérifier les échéances
    - Envoi automatique d’emails si seuil d’alerte atteint (30 jours avant expiration)
    - Widget KPI optionnel pour visualiser le nombre de licences en alerte
5. **Export / Reporting**
    - Service pour générer un CSV des licences filtrées ou en alerte
    - Possibilité de créer un rapport mensuel automatique