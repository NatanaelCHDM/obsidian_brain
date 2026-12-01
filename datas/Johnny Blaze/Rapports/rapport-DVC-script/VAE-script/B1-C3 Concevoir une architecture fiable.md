Compétence 3 : Concevoir une architecture fiable 
----- J’AI FAIS – JE PEUX DECRIRE -----
        	Projet d’entreprise : Licence Management v2

Architecture en couches (présentation, métier, données). Montrez que vous 
pensez réutilisation et évolutivité. 
Exemples Dev : Architecture MVC/MVVM, séparation frontend/backend/BDD 
Preuves : Schéma d'architecture, diagramme de composants, code organisé en 
modules 


Durant mon alternance au sein de l'équipe Data du groupe 4CAD, j'ai eu l'occasion de travailler sur un projet qui m'a permis d'appréhender la rédaction des besoins utilisateurs. Ce projet concernait le Licence Manager, une application web conçue pour faciliter la gestion des licences logicielles des employés et anticiper leurs dates d'expiration. Il s'agissait d'un besoin concret, exprimé par les équipes internes, et notre rôle consistait à transformer cette demande en un produit structuré, cohérent et fonctionnel.



Pour le projet Licence Manager, nous avons eu pour consigne de mettre en place une gestion en MVC. J’ai développé sur le logiciel ThingWorx, j’ai pu séparer selon MVC en faisant ce qui suit : 
Modèle : l’appel à la base de donnée
Vue : Les Mashups, l’apparence, le front du site
Controller : les services (fonctions) qui fait le lien entre modèle et vue


Le modèle MVC expliqué
Passons maintenant au cœur du sujet : le modèle MVC. Derrière cet acronyme se cache une façon organisée et élégante de construire une application web en séparant les responsabilités en trois composants :

Modèle (Model)
Vue (View)
Contrôleur (Controller)
Le MVC permet de séparer les préoccupations : chaque composant a un rôle bien défini. Cette séparation offre de nombreux avantages et explique pourquoi le modèle MVC est largement utilisé en développement web. Si ces termes ne vous parlent pas encore, pas de panique. Décryptons-les ensemble, avec une petite touche d’humour gastronomique pour bien comprendre !

Modèle (Model)
C’est la partie qui gère les données et la logique métier. Pour faire simple, le Modèle s’occupe de tout ce qui touche à la base de données, aux règles de gestion et aux calculs. Analogiquement, imaginez que votre application est un restaurant : le Modèle, c’est la cuisine. C’est là que sont stockés et préparés les ingrédients (vos données du logiciel métier). Le Modèle s’assure que tout est prêt, frais et accessible quand on en a besoin.

Vue (View)
C’est la partie visible de l’iceberg, l’interface utilisateur. La Vue affiche les pages web, les formulaires, les jolis boutons et tout ce que l’utilisateur final voit à l’écran (autrement dit, l’UI du site ou application). Pour reprendre notre analogie du restaurant, la Vue, c’est l’assiette servie sur la table. C’est soigné, présenté de façon appétissante, prêt à être dégusté par l’utilisateur.

Contrôleur (Controller)
C’est le chef d’orchestre qui fait le lien entre la Vue et le Modèle. Il reçoit les actions de l’utilisateur (par exemple, un clic sur un bouton ou la soumission d’un formulaire), va demander au Modèle les données nécessaires, puis renvoie le tout à la Vue pour affichage. Dans notre restaurant imaginaire, le Contrôleur serait le serveur qui prend la commande en salle et va voir la cuisine. Il retourne ensuite vers le client avec le plat de données prêt à être consommé (presque comme un API, un couplage entre deux outils).

Pourquoi MVC est-il si populaire en développement web ?
Le pattern MVC a su s’imposer au fil du temps parce qu’il apporte une réponse élégante au chaos potentiel d’un projet mal structuré. Voici quelques raisons de sa popularité :

Organisation du code
Travail d’équipe facilité
Réutilisation et évolutivité
Adoption massive par les frameworks
Organisation du code
Avec MVC, le code est mieux organisé. Les fichiers relatifs aux données (Modèles), à l’affichage (Vues) et à la logique (Contrôleurs) sont rangés dans des tiroirs séparés. Résultat : on s’y retrouve plus facilement, et le code est plus lisible et maintenable.
