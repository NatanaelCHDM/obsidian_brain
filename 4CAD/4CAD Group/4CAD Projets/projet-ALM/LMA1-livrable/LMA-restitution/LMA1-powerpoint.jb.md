


Slide 1
référentiel  
4CAD GROUP fy25



1. Page de garde
2. La Solution
3. Sommaire
4. Démonstration Dashboard
5. Mashup Dashboard
6. Consultation d'une Licence
7. Gestion des Alertes
8. Mashup Détail
9. Import des Licenses
10. Mashup Import
11. Export et reporting
12. Architecture et Fiabilité
13. Liste des Livrables Finaux
14. Conclusion + questions
15. Merci




- [ ] 1. Page de garde
> Bonjour, merci d’être présent aujourd’hui.
> 
> L’objectif de ce rendez-vous est de vous présenter l’application de gestion des licences que nous avons développée ensemble, et de valider qu’elle répond bien au besoin initial.

> Le point de départ du projet était un besoin simple mais critique :  
> disposer d’un outil centralisé pour suivre un parc de licences, anticiper leur expiration et éviter toute rupture de service liée à une licence non renouvelée.

> L’enjeu principal était donc la **visibilité**, l’**anticipation**, et la **simplicité d’utilisation** pour les utilisateurs finaux.


- [ ] 2. La solution
	- [ ] Centralisation
	- [ ] Anticipation
	- [ ] Simplicité
	- [ ] Fiabilité
> Pour répondre à ce besoin, nous avons conçu une application complète de gestion des licences, intégrée dans ThingWorx, qui permet :
> 
> - de centraliser toutes les licences,
> - de visualiser rapidement leur statut,
> - d’être alerté avant les échéances critiques,
> - et d’exporter les données pour du reporting.

> L’idée directrice a été de proposer une solution claire, robuste, et orientée métier, sans complexité inutile pour l’utilisateur.


- [x] 3. Sommaire
	- Tableau de Bord
	- Consultation
	- Importation et Exportation
	- Architecture
	- Démonstration
	- Point d’échange


- [ ] 4. Démonstration du Tableau de Bord
	- [ ] Visibilité
	- [ ] Synthèse
	- [ ] Instantané

> Je vais commencer par vous montrer le tableau de bord principal, qui est le point d’entrée de l’application.

> Dès l’arrivée sur le tableau de bord, l’utilisateur dispose d’une vue globale de l’état du parc de licences.

> à gauche de l’écran, nous retrouvons les indicateurs clés :  
> le nombre total de licences, le nombre de licences opérationnelles, celles en alerte, et celles qui ont déjà expiré.  
> Cela permet d’identifier immédiatement la situation globale.

> Juste à droite, un graphique en pourcentage présente la répartition des licences par statut.  
> C’est une vue synthétique qui permet de comprendre en un coup d’œil où se situent les risques.

> Nous avons ensuite une frise chronologique qui met en avant les trois prochaines licences arrivant à expiration, afin de focaliser l’attention sur les échéances les plus proches.

> Enfin, la partie centrale du tableau de bord est le tableau des licences.  
> Il répertorie l’ensemble des licences avec leurs informations principales : identifiant, date d’expiration, statut, client, et paramètres d’alerte.

> Des filtres sont disponibles pour rechercher par client, par statut ou par plage de dates, ce qui facilite la navigation dans un parc de licences important.


- [ ] 5. Consultation d'une Licence
	- [ ] Lisibilité
	- [ ] Filtrage
	- [ ] Contrôle

> À partir de ce tableau, l’utilisateur peut cliquer sur une licence pour accéder à son détail.

> On arrive alors sur l’écran de détail de la licence, qui permet de vérifier que l’on travaille bien sur la bonne licence grâce au titre affiché.

> Les informations principales de la licence sont visibles ici.  
> Elles sont pré-remplies automatiquement et protégées par défaut afin d’éviter toute modification accidentelle.

> Si l’utilisateur souhaite modifier le nom du client ou la date de validité, il doit explicitement cliquer sur le bouton “Modifier”.  
> Le statut de la licence et son identifiant restent non modifiables, car ils sont calculés automatiquement par le système.


- [ ] 6. Gestion des Alertes
	- [ ] Proactivité
	- [ ] Sécurisation
Sur ce même écran, on retrouve la gestion des alertes associées à la licence.

> Les paramètres d’alerte sont affichés et peuvent être ajustés selon les besoins : seuil, activation ou désactivation, et destinataires.

> Un tableau de bord des alertes affiche l’historique des alertes déclenchées pour cette licence, avec la date, la définition et le statut associé.

> Il est également possible de renvoyer manuellement une alerte si nécessaire, par exemple pour un test ou une relance.


- [ ] 7. Import des Licenses
	- [ ] Flexibilité
	- [ ] Rapidité
	- [ ] Fiabilité
> Je vais maintenant vous montrer l’écran d’import des licences.

> L’application propose deux modes d’import :  
> une saisie manuelle pour l’ajout ponctuel d’une licence, et un import par fichier CSV pour un ajout en masse.

> Pour la saisie manuelle, seules trois informations sont obligatoires :  
> l’identifiant de la licence, la date d’expiration et le nom du client.  
> Une fois ces champs renseignés, le système effectue automatiquement les vérifications nécessaires avant validation.

> Pour l’import CSV, l’utilisateur sélectionne simplement le fichier à importer.  
> Chaque ligne est analysée et intégrée dans le système, avec les mêmes règles de validation.

> Les paramètres d’alerte peuvent être définis dès la création et restent modifiables par la suite.


- [ ] 8. Export et reporting
	- [ ] Exploitation
	- [ ] Traçabilité
> À tout moment, l’utilisateur peut exporter la liste des licences au format CSV.  
> Le fichier généré porte automatiquement la date du jour, ce qui facilite le suivi et l’archivage.

> Cela permet d’exploiter les données en dehors de l’application, par exemple pour du reporting ou des analyses complémentaires.


- [ ] 9. Conclusion
> Pour conclure, l’application répond pleinement au besoin initial de suivi et d’anticipation des licences.  
> Elle offre une vision claire du parc, des alertes proactives et des outils simples pour gérer et exploiter les données.

> La solution est prête à être utilisée et peut évoluer facilement en fonction de futurs besoins.

> Merci pour votre attention, je suis à votre disposition pour répondre à vos questions.


- [ ] 10. Merci

Ce que j'en tire comme remarques et axes d'améliorations pour l'oral





Il va falloir que je choisisse les bons mots
- pour la slide présentation du projet donne moi les mots 4 clés que je dois mettre sur le diapo pour bien le présenter
- 3 mots clés pour la démonstration du dashboard
- 3 mots clés pour la consultation des licences
- 2 idées pour la gestion des alertes
- 3 mots clés pour l'import des licences (manuels ou par fichier .csv)
- 2 mots clés pour l'export et reporting
- 4 mots pour l'architecture et fiabilité sans parler du code (peut être parler de la méthode AGILE et des principes SMART)



j'ai fais une diapo qui récapitule les livrables finaux :
- Application
	- via export ThingWorx
- Recherches
	- diagramme de contexte
	- diagramme mashup arborescence
	- diagramme de séquence
	- diagramme de séquence fonctionnel
	- modèle de données
	- modèle ThingWorx
	- Wireframes et UI
- Suivi
	- Cartographie Fonctionnelle
	- Notes de suivi hebdomadaires (à la demande)
- Architecture
	- Architecture technique
- Documentation
	- Documentation Technique
	- Documentation Utilisateur

Pour chaque point principal, il faut que tu me résumes en 1 ou 2 points, mais pas plus


### 🔹 Application
- Solution opérationnelle prête à l’usage
- Projet exportable et déployable via ThingWorx
### 🔹 Recherches
- Formalisation complète du besoin et des flux
- Conception visuelle et fonctionnelle avant développement
### 🔹 Suivi
- Alignement continu entre besoin et réalisation
- Traçabilité des décisions et évolutions du projet
### 🔹 Architecture
- Structure claire, robuste et évolutive
- Séparation nette entre logique métier, données et interface
### 🔹 Documentation
- Prise en main rapide pour l’utilisateur
- Compréhension et maintenance facilitées côté technique




Gangplank
Viego
Lissandra
Leblanc