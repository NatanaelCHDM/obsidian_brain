Noah, les questions à poser :
Sujet : le chiffrement chez 4CAD
- Confirmation : Le chiffrement englobe les temps pour la conception mais aussi les temps pour le développement, tests...
- Comment diviser les tâches ?


Tu facture la fonctionnalité ou la journée
C'est mieux de facturer la fonct


6 jours pour dev ça parait cours
voir le m

dans les wikis voir les règles de nommage
quand on met "__" ça veux dire qu'il faut le dégagé plus tard


#### 1. Périmètre du chiffrage
- Est-ce que le chiffrage chez 4CAD **inclut systématiquement** :
    - la conception fonctionnelle ?
    - la conception technique ?
    - le développement ?
    - les tests (unitaires / fonctionnels) ?
    - les temps de réunions et de suivi projet ?
- Y a-t-il des **postes souvent oubliés** dans les chiffrages débutants chez 4CAD ?
- Est-ce qu’on chiffre différemment un **POC**, une **V1 client**, et une **application industrialisée** ?
**faire comme on le sent**
#### 2. Découpage des tâches
- Quel est le **niveau de granularité attendu** pour un bon chiffrage ?
    - Epic
    - Feature
    - User Story
    - Tâche technique
- À partir de quel niveau le chiffrage devient-il **fiable** chez 4CAD ?
- Faut-il chiffrer :
    - chaque User Story individuellement ?
    - ou regrouper certaines tâches techniques ?
#### 3. Méthode d’estimation
- Quelle méthode est privilégiée chez 4CAD ?
    - Planning Poker ?
    - Estimation par complexité ?
    - Estimation en jours/homme directe ?
- Utilisez-vous une **échelle standard** (XS, S, M, L, XL) ?
- Comment se fait la **conversion complexité → charge réelle** ?
- Est-ce qu’une **marge de sécurité** est attendue dans le chiffrage ?
    - Si oui, de quel ordre ?
#### 4. Spécificités ThingWorx / MVC 4CAD
- Est-ce que le modèle **MVC façon 4CAD** impacte le chiffrage ?
    - Y a-t-il des temps “incompressibles” liés à l’architecture ?
- Est-ce qu’on distingue dans le chiffrage :
    - la création du modèle de données ?
    - les services ?
    - les Mashups ?
- Existe-t-il des **références de charges** pour des éléments courants :
    - CRUD ThingWorx
    - Mashup simple
    - Mashup complexe ?
#### 5. Chiffrage des tests et de la qualité
- Comment chiffre-t-on :
    - les tests unitaires ?
    - les tests fonctionnels ?
- Le temps de **code review** est-il inclus dans le chiffrage ?
- Faut-il prévoir un temps spécifique pour :
    - correction de bugs
    - refactoring
    - audit statique ?
#### 6. Organisation en sprints
- Le chiffrage doit-il être présenté :
    - globalement ?
    - par sprint ?
- Comment estime-t-on un **sprint équilibré** ?
- Le jour de préparation entre deux sprints est-il :
    - systématiquement chiffré ?
    - inclus dans le sprint précédent ou suivant ?
#### 7. Gestion des risques et des inconnues
- Comment intégrer les **risques techniques** dans un chiffrage ?
- Comment chiffrer les zones floues ou dépendantes du client ?
- Est-ce qu’on distingue dans le chiffrage :
    - ce qui est ferme
    - ce qui est estimatif ?
#### 8. Restitution du chiffrage
- Sous quelle forme le chiffrage est-il attendu chez 4CAD ?
    - tableau ?
    - backlog chiffré ?
    - planning ?
- Qu’est-ce qui fait qu’un chiffrage est jugé :
    - crédible ?
    - trop optimiste ?
    - trop pessimiste ?
- Quels sont les **points que le client challenge le plus** ?
#### 9. Retour d’expérience
- Sur les projets passés, quelles sont les **erreurs de chiffrage les plus fréquentes** ?
- Quels conseils donnerais-tu pour un **premier chiffrage réussi chez 4CAD** ?
💡 **Astuce** :  
Tu peux conclure en disant :
> « Mon objectif est de produire un chiffrage réaliste, défendable devant un client et cohérent avec les pratiques 4CAD. »

Si tu veux, je peux aussi :
- t’aider à **prioriser ces questions** (si tu as peu de temps)
- reformuler en version **plus orale / plus formelle**    
- ou te préparer un **support de restitution du chiffrage**

Story Point : Compléxité


Par idée (groupe de fonctionnalitée)
Sachant qu'on fait sur modèle MVC, tu as toujours 

Pour demain :
- revoir : le chiffrage 
- Commencer à faire des schémas
- on le voit demain : cadrage
