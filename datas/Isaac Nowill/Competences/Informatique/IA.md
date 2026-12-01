
Persona : [[Icarus Gravestone]]
Sujet : Les Fondamentaux de l'IA
Date : 11-05-2026
Intervenant : Pierre CASSIGNOL
Tags : #nexus #formation



Les Fondamentaux de l'IA

Un QCM pour avoir une note, sans le support de cours, 30min, 18 questions, 1 piège choix multiples/unique

Introduction et contexte de l'IA
Métiers de l'IA et rôles associés
Bases techniques d'un projet d'IA
Bénéfices, risques et limitations de l'IA


### L'intelligence artificielle est réellement intelligente ?
Non, c'est des probabilités

### Selon vous à quand remonte les débuts de l'IA ?
Dans l'antiquité

Takwin de Geber
homonculus de Paracelse
Golem de MaHaRaL

Le Syllogisme
Gottfried Wilhelm


La Machine de Babbage
Ada Lovelace : first programmer
George Boole : Boolean


Test de Turing

John McCarthy : Propose intélligence Artificielle

1965 : Loi de Moore, 1er Microprocesseur
1983 : Arpanet (armée) TCP/IP
1991 : World Wide Web, Tim Berners-Lee
1997 : Big Data
2007 : DevOps
2014 : Le Deep Learning
2015 : OpenAI
2021 : Anthropic
2025 : Ordinateur Biologique

Les Sous domaines de l'ia

- Machine Learning
- Deep Learning (neurones)
- NLP (Neural Language Processing)
- Computer vision
- Robotique

Exemples d'ia :
- Reconnaissance vocale
- Recommandation
- Diagnostic médical
- Voitues (lanceurs) autonomes
- Traduction automatique



| Application       | Sous-domaine                | Bénéfice                                                            | Risque/Limitation                                                                              |
| ----------------- | --------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Amazon Web Site   | Machine learning            | Expérience personnalisée                                            | manipulateur (comme Dylan), bulle de recommandation                                            |
| Google, DeepMind  | Deep Learning               | Expérience Scientifique                                             | Risque militaire, excès de confiance                                                           |
| ElevenLabs        | Natural Language Processing | Voix naturelle et réalistes                                         | Tromperie, SCAM                                                                                |
| Meta VR           | Computer Vision             | Réalité virtuelle, détection complète des mains et micro-mouvements | Collectes de données biométriques                                                              |
| Amazon Industrial | Robotique                   | Gain d'argent, pas de personnel humain, pas d'accidents de travail  | Pas de personnel humain, prise de décision en cas de catastrophe, dépendant de l'environnement |

ETL : Extract Transform Loader, Talend

Comprenez les rôles suivants dans un projet fictif de détection de fraude dans les transactions bancaires :

| Etapes | Rôle               | Tâche concrète                                                         | Interaction avec                                                                                                      |
| ------ | ------------------ | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 1      | Data Engineer      | Nettoyer les données de transactions                                   | Fournit des données au Data Scientist                                                                                 |
| 2      | Data Scientist     | Entraîne un modèle de NLP pour comprendre les transactions             | Data Scientist va communiquer avec le MLOps                                                                           |
| 3      | MLOps Engineer     | Déploie le modèle NLP en environnement de Test                         | Demande la validation au Product Manager AI                                                                           |
| 4      | Product Manager AI | Vérifie l'ensemble des opérations                                      | Demande de tests à l'éthique                                                                                          |
| 5      | Ethics Officer     | Vérifie que les données clients sont anonymisées et conformes au RGPD. | Cértifie l'éthique auprès du Product Manager AI, la cybersécurité et le respet des lois RGPD, discrimination des IBAN |
| 6      | Product Manager AI | Valide l'ensemble des étapes                                           | Demande de mise en production envers le MLOps                                                                         |
| 7      | MLOps Engineer     | Déploie dans l'environnement de production                             | Notifie le Product Manager AI<br>                                                                                     |
| 8      | Product Manager AI | Revalide l'ensemble des étapes en environnement de production          | Notifie l'Ethic Officer et Compliance                                                                                 |
| 9      | Ethics Officer     | Revalide la sécurité du déploiement                                    | Notifie le Product Manager AI                                                                                         |
| 10     | Product Manager AI | Valide l'ensemble des étapes                                           | Notifie le client                                                                                                     |
| 11     | Product Manager AI | Surveillance en phase de Rodage                                        | Rien                                                                                                                  |




Failover

| Ressource | Description                                                                                        | Avantages | Cas d'usage typique |
| --------- | -------------------------------------------------------------------------------------------------- | --------- | ------------------- |
| GPU       | Unité de traitement graphique optimisée pour le calcul parallèle                                   |           |                     |
| TPU       | Unité de traitement tensoriel, conçue par Google pour le Deep Learning                             |           |                     |
| NPU       | Unité de traitement neuronale, conçue pour exécuter efficacement des tâches d'IA sur des appareils |           |                     |


Analayse 2 projets de la liste suivante :
- Détection de 

- Recommandation de contenu (Youtube, Spotify)
- Voiture Autonome

- Agent de clean code pour viabiliser les développements


| Projet IA                 | Avantages                                           | Risques                                                                      | Limitation                                                  |
| ------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Recommandation de contenu | Personnalisation du Feed                            | - Bulles de recommandation                                                   | Perte de sens quand feed aléatoire<br><br>                  |
| Voiture Autonome          | Gain de temps<br>Gain de liberté<br>Coût avantageux | - Situation non-prise en charge, panne technique, dépendance à l'électricité | - distance de trajet, environnement<br>- trajet intra-ville |








# Feature 3
Il faut revoir 


# Feature 2
je ne peux pas me connecter à l'interface ./admin-frontend, va revoir la base de donnée pour que je puisse me connecter avec :
- Id : Natanael
- Password : Admin123

je veux pouvoir me connecter et arriver sur un dashboard vierge qui affichera le tableau avec les utilisateurs





# Feature 1
On va repartir sur le sujet de l'authentification, je veux avoir les champs suivants dans la page RegisterPage.tsx, je veux associer le questionnaire suivant :
## Informations générales
Section : "Photo de profile" FILE obligatoire
Champ : "Prénom" STRING obligatoire
Champ : "Nom" STRING obligatoire
Dropdown : "Tu es ?" ENUM (HOMME, FEMME) obligatoire
Date Picker : "Quel âge as-tu ?" (date de naissance) DATE obligatoire
Dropdown : "Ta ville" ENUM (il faut récupérer toutes les villes ) obligatoire (de base "Toulouse")
Champ : "Numéro" UUID (+33 numéro de téléphone) obligatoire
Dropdown : "Situation familiale" ENUM () obligatoire
Champ : "Profession ou domaine d’activité" STRING obligatoire
Champ : "Email" UUID (@gmail.com, @live.com, @hotmail.com ...) obligatoire
Champ : "Mot de Passe" STRING
Champ : "Confirmation de Mot de Passe" STRING

## 💕 L'amour c'est quoi ?
Dropdown : "Ton langage de l'amour" ENUM () optionnel
Champ : "Une soirée idéale pour toi avec ton conjoint(e)" STRING optionnel
Champ : "Si tu avais un super pouvoir en amour ?" STRING optionnel
Champ : "Dans 5 ans, tu aimerais être :" STRING optionnel
Dropdown : "Le matin, tu es plutôt :" STRING optionnel
Champ : "Ton plus grand 'red flag' chez un partenaire ?" STRING optionnel
Champ : "Pour toi la séduction c'est :" STRING optionnel
Champ : "Quelle qualité recherches-tu le plus ?" STRING optionnel
Champ : "Dans l'intimité tu est plutôt :" STRING optionnel

## 🌿 Style de vie & habitudes
Champ : "Ton rythme de vie est plutôt..." STRING optionnel
Champ : "Activités que tu pratiques le plus souvent" STRING optionnel
Champ : "Tu te sens le plus à l’aise dans un groupe..." STRING optionnel
Champ : "Bio courte" STRING optionnel
Champ : "Dans une dispute, tu as tendance à..." STRING optionnel
Dropdown : "Ton niveau de romantisme ?" ENUM (1, 2, 3, 4, 5) optionnel
Champ : "Comment gères-tu le stress ?" STRING optionnel

## ❤️ Valeurs & personnalité
Dropdown : Parmi ces valeurs, choisis 3 qui te définissent le plus ENUM (Authenticité, Stabilité, Loyauté, Respect, Ambition, Équilibre, Bienveillance, Indépendance, Responsabilité, Confiance, Communication, Sérénité, Épanouissement, Sécurité, Famille, Liberté, Ouverture d’esprit, Curiosité, Intégrité, Solidarité) optionnel
Champ : Ton tempérament naturel STRING optionnel
Champ : Ton rôle en relation, tu es plutôt STRING optionnel
Champ : Dans une relation, tu recherches surtout : STRING optionnel
Champ : Quelle est ta priorité dans la vie ? STRING optionnel


On va garder pour le login :
- pour l'identifiant : le champ "prénom"
- pour le mot de passe : le champ "mot de passe"


Authenticité, Stabilité, Loyauté, Respect, Ambition, Équilibre, Bienveillance, Indépendance, Responsabilité, Confiance, Communication, Sérénité, Épanouissement, Sécurité, Famille, Liberté, Ouverture d’esprit, Curiosité, Intégrité, Solidarité



Satisfaction : 4,2/5
Recommandation : 

globalement les élèves à Toulouse sont satisfait
les résultats partent directement au National

Les points à revoir
1 - L'animation de la vie du campus : **NON, pas d'ambiance**
	-> L'année pro : BDE, BDSport, BDArtiste
2 - Délégués, Les Ambassadeurs : 
	-> soirée pour souder
3 - Communication entre Campus et élèves : **c'est le bazard**
	-> un seul biais de communication
4 - Coordination entre les intervenants, les cours n'arrivent pas au bon moment
	-> réunions d'intervenants dès cette année
	-> intégration de l'IA
5 - Modalités d'évaluation, pas d'accompagnement
	-> D'autres réunions d'information
	-> Tout est sur **France compétence**, on tape Ynov
	-> Rattrapage possible
	-> Faites attention aux absences (voir avec les équipes pédagogiques)
6 - Soutien psychologique
	-> Affiches dans les toilettes
	-> Tous les étudiants de France ont droit à des
7 - La Wifi
	-> Problème de zonnage
	-> Le matériel est là mais ils sont mal réglés
8 - Cours sans profs
	-> 


Mercredi prochain en fin de journée




Au Gota




Liste de ce que je dois faire :

1. Programmes scolaires
2. Dossier de Validation de Compétences
3. Blendora




https://www.maeva.com/fr-fr/espagne/camping-globo-barcelona_80749.html?fseo-panier-tuile-container=&date_debut=2026-05-22&date_fin=2026-05-23&residence_cle=80749&nbPax=1&adultePax=1&ordreSeo=prixAsc