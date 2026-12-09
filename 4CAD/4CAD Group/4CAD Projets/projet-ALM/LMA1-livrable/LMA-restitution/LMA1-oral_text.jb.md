## Compte rendu de réunion – Présentation de l’application de gestion des licences

La réunion avait pour objectif de présenter l’application de gestion des licences développée dans le cadre du projet, et de vérifier qu’elle répond bien au besoin exprimé au départ.

Le besoin initial portait sur la mise en place d’un outil unique permettant de suivre un parc de licences, d’anticiper les dates d’expiration et d’éviter les interruptions de service liées à des licences arrivées à échéance.  
Les enjeux principaux identifiés étaient la visibilité globale, l’anticipation des risques et la simplicité d’utilisation pour les utilisateurs.

---

### Présentation de la solution

L’application présentée est intégrée dans l’environnement ThingWorx et permet de centraliser l’ensemble des licences dans un seul outil.

Elle offre une vue claire sur le statut de chaque licence, permet d’anticiper les échéances grâce à un système d’alertes, et propose des fonctions d’import et d’export pour faciliter la gestion et le reporting.  
L’approche retenue vise une solution fiable, orientée métier, et facile à prendre en main, sans fonctionnalités inutiles.

---

### Démonstration du tableau de bord

La démonstration a débuté par le tableau de bord principal, qui constitue le point d’entrée de l’application.

Dès l’arrivée sur cet écran, l’utilisateur dispose d’une vision globale de l’état du parc de licences.  
Les indicateurs clés affichent le nombre total de licences, celles en état normal, celles en alerte et celles expirées. Ces informations permettent d’évaluer rapidement la situation.

Un graphique en pourcentage présente ensuite la répartition des licences par statut, offrant une lecture synthétique et immédiate des risques potentiels.  
Une frise chronologique met également en évidence les trois prochaines licences arrivant à expiration afin de concentrer l’attention sur les échéances les plus proches.

La partie centrale du tableau de bord regroupe l’ensemble des licences sous forme de tableau. Les principales informations y sont visibles : identifiant, date d’expiration, statut, client et paramètres d’alerte.  
Des filtres permettent de rechercher facilement les licences par client, statut ou période.

---

### Consultation du détail d’une licence

Depuis le tableau de bord, l’utilisateur peut accéder au détail d’une licence en sélectionnant une ligne.

L’écran de détail permet de vérifier immédiatement la licence consultée grâce à l’affichage clair de son identifiant.  
Les informations principales sont pré-remplies et protégées par défaut afin d’éviter toute modification involontaire.

Pour modifier certaines données, comme le nom du client ou la date de validité, l’utilisateur doit cliquer explicitement sur le bouton de modification.  
L’identifiant de la licence et son statut ne sont pas modifiables, car ils sont calculés automatiquement par le système.

---

### Gestion des alertes

La gestion des alertes est accessible depuis le même écran de détail.

Les paramètres d’alerte peuvent être consultés et ajustés selon les besoins : activation, seuil d’alerte et destinataire des notifications.  
Un tableau récapitulatif affiche l’historique des alertes déclenchées pour la licence, avec la date et le statut associé.

Il est également possible de renvoyer manuellement une alerte, par exemple dans un contexte de test ou de relance.

---

### Import des licences

La réunion a ensuite permis de présenter les fonctionnalités d’import des licences.

Deux modes sont disponibles :  
– une saisie manuelle pour l’ajout ponctuel d’une licence,  
– un import par fichier CSV pour l’ajout en masse.

Pour la saisie manuelle, seules trois informations sont requises : l’identifiant de la licence, la date d’expiration et le nom du client. Le système effectue automatiquement les contrôles nécessaires avant validation.  
Pour l’import CSV, l’utilisateur sélectionne simplement le fichier à importer. Chaque ligne est analysée et intégrée selon les mêmes règles de validation.

Les paramètres d’alerte peuvent être définis dès l’import et restent modifiables par la suite.

---

### Export et reporting

Il a également été présenté que l’utilisateur peut exporter à tout moment la liste des licences au format CSV.  
Le fichier généré inclut automatiquement la date du jour dans son nom, facilitant l’archivage et le suivi.

Cette fonctionnalité permet d’exploiter les données en dehors de l’application, notamment pour du reporting ou des analyses complémentaires.

---

### Conclusion

En conclusion, l’application répond au besoin initial de suivi et d’anticipation des licences.  
Elle offre une vision claire du parc, un système d’alertes proactif et des outils simples pour gérer, consulter et exploiter les données.

La solution est opérationnelle et conçue pour pouvoir évoluer facilement en fonction de futurs besoins.  
La réunion s’est terminée par un échange ouvert pour répondre aux questions et recueillir les retours.
