




Ce soir on rend le oral
présenter ce qu'on avait fait par rapport à nos objectifs,
demain on rend l'écrit (page individuelle, pas seulement décrire ce qu'il a fait, mais ce qu'il a vécu, les missions)

20min d'oral, 10min de questions
9h

rapport autour de 10 pages, on doit chacun faire une page d’analyse sur nous même avec notre expérience sur les y-days, c’est personnel, notre expérience, qu’est-ce que ça nous a apporté, est-ce que ça a pu faire le lien avec nos filières, est-ce que les nouvelles mises en place nous conviennent, si c’est négatif expliquer pk, quels sont les points positifs

Rendu du diapo
Rendu rapport + Annexe

Oral
Explique le projet, les objectifs, qu’est-ce qui aurait pu être mis en place, explique ce qu’on a fait, comment le projet à évolué

Blendora est bien plus qu'une plateforme de rencontres.

C'est un écosystème complet qui réinvente la manière de créer des liens authentiques en combinant intelligence digitale et expériences humaines inoubliables.

Notre mission ? Permettre aux célibataires de rencontrer l'amour ou de se reconstruire à travers des événements mémorables et un accompagnement personnalisé.

- Back-End
	- [ ] BDD
	- [ ] API
	- [ ] Logique Métier
- Front End

18 février : vrai ou faux couples
**vacataire**

première soutenance test
présentation oral : 15min pour le groupe, qui selectionne, une idée c'est de faire une personne par pôle


faire des slides (une dizaines de slides) :
- présentation du projet
- les objectifs
- un rétro-planning
- plein de choses, la DA, la charte graphique
- externe : whatsapp


Oral
1. Page de garde
2. Présentation du projet - **Flavie**
3. Objectifs - 
4. Sommaire - 
5. Equipe - **All group**
6. A) Créa/Design
7. B) Audiovisuel
8. C) Informatique - **Roberto, Rémi, Yanis, Natanael**
	1. Environnement 
		1. (choix des technos)
	2. Avancées
	3. La suite
9. D) Marketing Communication
10. Conclusion




cible
problématique

problématiques et solutions



manque de sous-effectif nous n'avons pas pu développer la partie communication 

Cette page doit être une **analyse personnelle** de votre expérience Ydays.  
Vous devrez notamment aborder :

- le lien entre votre filière et le projet (s’il n’y en a pas, expliquez pourquoi),
- les éventuels liens avec votre alternance,
- vos objectifs personnels au sein du projet,
- votre analyse globale des Ydays et vos attentes finales concernant ce projet. **(Ce sont des exemple)** 

**Une analyse claire, argumentée et personnelle est attendue.**



Je m'appelle natanael Chéreau de medina, je suis développeur dans le porjet Blendora, au départ le projet m'a paru intéressant pour le côté humain, les valeur du porteur de projet, j'aime l'idée de produire un outil pour les gens, pour les mettre en relation, domaine social est un domaine que j'affectionne, 

une fois dans le projet ce qui a été un peu compliqué a été le démarrage, la mise en place, mais avec mes deux camarades développeurs nous avons réussi à trouver une roadmap, nous avons définis la marche à suivre les documents à réaliser pour la conception dont je suis assez fier, et nous avons entamé le développement ensemble, notre équipe avance bien

Les difficultées rencontrées résides dans la communication et la coordination hors journées des Y-Days, nous sommes encore entrain de voir quand travailler, il est parfois compliquer de rester en contact avec les alternances à côté, mais globalement rien d'insurmontable, un simple écrou à resserrer,
Hélas, ce qui en ont souffert le plus c'est l'équipe audiovisuelle qui a manqué d'appuie de la part des membres (dont moi), objectif maintenant de s'impliquer plus dans la transmission sur les réseaux

Ce projet est directement en lien avec mon cursus Bachelor 3 Concepteur Développeur d'Applications, le projet mobilise mes connaissances que je vois en cours, API, Docker, application Mobile... des compétences plus transverses comme la vue des frameworks comme Node.js (utilisé ici), le projet concerne des données des utilisateurs (matchs) et cela rentre également en lien avec mon alternance que je réalise en tant que développeur Data

vos objectifs personnels au sein du projet : Je souhaite apprendre de nouvelles compétences et étendre mon réseau au niveau entreprenarial

L'équipe est vivante et polyvalente, adaptable et dynamique, discussion et bonne entante, je suis content de faire partie de cette équipe qui travaille dans le sourire et l'humour, j'aime découvrir de nouveaux horizons

On est là pour vous découvrir

pour la diapo
revu des objectifs


Objectif : 
- expliquer le contexte
- expliquer la situation, situer le lecteur dans notre pojet
- où est-ce qu’on en est



Infrastructure

Dans le cadre de Blendora, la partie infrastructure réseau a effectué plusieurs recherches afin de garantir une architecture fiable, sécurisée et évolutive :

- Sélection et comparaison de VPS économiques (Contabo, OVH) adaptés à l’hébergement du backend.  
      
    
- Étude des configurations serveur nécessaires pour Nest.js : Ubuntu 22.04, Node.js, sécurité via firewall, utilisateurs non-root, fail2ban.  
      
    
- Analyse des solutions de base de données cloud (MongoDB Atlas) pour assurer la scalabilité et la sécurité des données.  
      
    
- Recherche de solutions de stockage de fichiers médias (Firebase Storage) permettant de gérer photos et vidéos sans surcharger le serveur.  
      
    
- Évaluation des besoins en ressources pour le projet (100 utilisateurs de test) et anticipation de la montée en charge future.  
      
    

### Situation actuelle et perspectives

Le projet Blendora est actuellement dans une phase préparatoire, centrée sur :

- La définition des besoins techniques et fonctionnels.  
      
    
- La mise en place d’une infrastructure scalable et sécurisée.  
      
    
- La planification des prochaines étapes de développement et de tests internes.  
      
    

L’application sera d’abord testée avec un nombre limité d’utilisateurs en privé (amis et famille proche) pour valider le fonctionnement et l’expérience utilisateur. Ensuite, elle sera ouverte à un public restreint (environ 100 utilisateurs) et pourra évoluer progressivement en fonction de la croissance et des retours utilisateurs.

Cette approche garantit un développement maîtrisé, économique et évolutif, tout en mettant en avant la contribution technique de la partie infrastructure réseau.

  
  

### Développement

  

La Roadmap

1. environnement
    
2. Back App (Bdd, API)
    
3. Front App
    

  

1 - Environnement 

  
  

On a choisi Node.js avec le framework NestJS car c’est un environnement que l’on maîtrise bien et sur lequel on a déjà une bonne expérience. Travailler avec une technologie connue nous permet d’être plus efficaces, de limiter les erreurs et de nous concentrer davantage sur la qualité du code et la logique métier plutôt que sur l’apprentissage de nouveaux outils. Ce choix est donc à la fois technique et stratégique, orienté vers la fiabilité et la productivité.

  

Pour la partie stockage, on a décidé de partir sur MongoDB. C'est un choix qui nous a semblé naturel par rapport à notre utilisation de Node.js, car les deux technologies fonctionnent très bien ensemble. Comme MongoDB stocke les données sous forme de documents JSON, cela rend les échanges entre le serveur et la base beaucoup plus fluides. Ça nous donne aussi une certaine souplesse : si on doit ajouter un champ ou modifier la structure d'un profil utilisateur en plein milieu du projet, on peut le faire sans que cela ne devienne un casse-tête technique.

  

Pour la partie mobile, on a fait le choix de partir sur Flutter. L’avantage majeur, c’est de pouvoir gérer une seule base de code pour proposer l’application à la fois sur iOS et Android sans avoir à développer deux versions distinctes. On gagne énormément de temps sur l’interface utilisateur grâce à son système de widgets, ce qui nous permet d’obtenir un rendu très propre et fluide rapidement. C’est un framework qui s'intègre parfaitement avec notre backend NestJS, car la communication via des API se fait de manière très naturelle, nous permettant de garder une cohérence globale sur tout le projet.

Concernant la gestion du projet et la collaboration, on centralise tout sur GitHub. Au-delà du simple stockage du code, cela nous sert de véritable tour de contrôle pour le suivi des versions et l'organisation du travail en équipe. On utilise les branches pour travailler sur chaque fonctionnalité de manière isolée avant de les fusionner sur la branche principale, ce qui sécurise notre progression. C’est aussi via GitHub qu’on peut garder un œil sur l’historique des modifications, ce qui est indispensable pour comprendre l'évolution du projet ou revenir en arrière si on rencontre un bug imprévu lors d'une intégration.

Enfin, pour que tout le monde puisse travailler dans les mêmes conditions, on a intégré Docker à notre flux de travail. L’idée est simple : on crée des conteneurs qui embarquent tout ce dont l’application a besoin pour tourner, que ce soit la base de données MongoDB ou l'environnement NestJS. Cela nous évite le fameux problème du « ça marche sur mon ordi mais pas sur le tien » à cause d'une différence de version de logiciel. En une seule commande, n'importe quel membre de l'équipe peut lancer tout l'écosystème du projet sur sa machine avec exactement la même configuration que les autres, ce qui rend le développement beaucoup plus serein et professionnel.

  
  

2 - Backend

  
  

L’architecture du projet est organisée par fonctionnalités. Chaque fonctionnalité est isolée dans son propre dossier avec une structure identique, ce qui rend l’application claire, modulaire et facilement évolutive. Cette organisation s’inspire de la Clean Architecture, et facilite aussi bien la maintenance que l’ajout de nouvelles fonctionnalités ou l’onboarding de nouveaux développeurs.

  

Afin d’industrialiser le développement et de garantir une cohérence sur l’ensemble du projet, on a créé deux scripts Bash. Le script feature.sh permet de générer automatiquement toute la structure d’une fonctionnalité, avec l’arborescence complète des dossiers. Cela nous évite les oublis, impose une convention claire et nous fait gagner un temps précieux lors de la création de nouvelles features.

  

Le script files.sh complète cette approche en générant automatiquement tous les fichiers nécessaires à une fonctionnalité CRUD complète : entités, DTO, schémas, interfaces, repositories, services, contrôleurs et modules. Le code généré est directement exploitable et respecte l’architecture définie. Grâce à ce script, on peut se concentrer sur la logique métier et les règles fonctionnelles plutôt que sur l’écriture répétitive de code.

Ce choix technologique et cette organisation traduisent une volonté de construire un projet professionnel, scalable et maintenable. L’utilisation de Node.js avec NestJS, combinée à une architecture claire et à des outils d’automatisation, nous permet de développer une application robuste tout en appliquant des bonnes pratiques proches de celles utilisées en entreprise.

  
  
  
  

Même si c'est une base de données flexible, on ne voulait pas que ce soit le "far-west" dans nos données. On a donc utilisé Mongoose pour bien cadrer les choses. Cela nous permet de définir des schémas clairs pour chaque fonctionnalité, comme pour les matchs ou la messagerie, afin de s'assurer que les informations enregistrées sont toujours correctes et complètes. En gros, on profite de la souplesse du NoSQL tout en gardant une structure sérieuse et organisée.

  

Côté organisation, on a essayé de rester logique par rapport aux besoins de l'application. On a une collection centrale pour les utilisateurs qui est reliée à tout le reste : les salons de discussion, les messages ou encore les événements. Pour les critères d'accès aux événements, comme l'âge ou le genre, on a préféré séparer ces règles de l'événement lui-même. Ça nous permet de modifier les conditions d'une activité très facilement sans toucher au contenu global de l'annonce.

  

Enfin, cette gestion de la base de données s'intègre parfaitement dans nos scripts d'automatisation. Dès qu'on lance la création d'une nouvelle "feature", le schéma de données est généré automatiquement avec le reste des fichiers. C'est un gain de temps énorme qui nous permet de ne pas nous soucier de la configuration technique à chaque fois qu'on ajoute une idée.
