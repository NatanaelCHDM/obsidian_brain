
# Soutenance CDAN — texte à lire (≈ 20 min)


---

[SLIDE 1 · Couverture · ~15 s]

Bonjour à toutes et à tous. Je m'appelle Natanael Chéreau de Medina, et je me présente aujourd'hui devant vous pour le titre de Concepteur Développeur d'Applications Numériques — la certification RNCP 36463, de niveau 6. Merci de m'accueillir.

---

[SLIDE 2 · Qui suis-je · ~1 min 45]

Avant de parler technique, quelques mots sur mon parcours. J'ai 22 ans et je termine mon Bachelor développeur.

Tout a commencé par le dessin. Je voulais créer un site pour exposer mes œuvres et les partager — et c'est comme ça, un peu par hasard, que j'ai découvert le développement web. J'ai tout de suite accroché : ce qui n'était qu'un moyen de mettre en valeur un hobby est vite devenu un domaine que je voulais maîtriser.

Mon parcours de formation est simple à suivre. J'ai découvert la programmation au lycée avec la spécialité NSI, et j'ai obtenu mon bac général mention Bien. J'ai ensuite intégré l'IMERIR à Perpignan, où j'ai obtenu le titre d'Analyste Développeur, avec une particularité : cette école mêlait informatique et robotique. Puis j'ai rejoint Ynov Toulouse pour mon Bachelor 3, une école tournée vers le monde professionnel, qui m'a permis de faire mon alternance chez 4CAD Group.

Ce qui me définit ? Je suis curieux et autonome : dans ce métier, de nouveaux langages et outils apparaissent sans cesse, et j'aime ça — je me forme en continu, en veille techno et via les communautés comme Stack Overflow. Et je considère qu'une difficulté n'est pas un obstacle, mais une occasion de progresser.

---

[SLIDE 3 · Le cadre · ~1 min 30]

Un mot sur mon entreprise. 4CAD Group est un intégrateur de solutions numériques pour l'industrie. Je travaille dans la filière IoT et Data, autour de l'outil ThingWorx, qui sert à organiser et exploiter les données des entreprises.

Maintenant, la clé de toute ma présentation, c'est cette idée simple : les quatre blocs du titre correspondent au cycle de vie d'une application. On commence par la **concevoir**, puis on **pilote** le projet, on la **développe**, et enfin on la fait **échanger** des données avec d'autres logiciels. Chaque bloc a sa couleur, et vous la retrouverez sur toutes mes slides.

Ces quatre blocs, je ne vais pas vous les réciter un par un : je vais vous les faire vivre à travers deux projets réels et complémentaires.

---

[SLIDE 4 · Mes deux projets · ~45 s]

Le premier, Licence Manager, est mon projet d'entreprise chez 4CAD. C'est une application web de gestion des licences logicielles de nos clients. Il me sert à démontrer le **cycle complet**, du bloc 1 au bloc 4.

Le second, Neural ES, est mon projet fil rouge à Ynov : une application desktop d'acquisition et d'analyse d'ondes cérébrales EEG. Lui me sert à montrer la **profondeur technique et la fiabilité** : la qualité, les tests, les échanges de données.

Je vais dérouler d'abord Licence Manager, puis Neural ES.

---

[SLIDE 5 · Projet 01 · ~5 s]

Commençons par mon projet d'entreprise : Licence Manager.

---

[SLIDE 6 · LM — le besoin & la conception · Bloc 1 · ~2 min 15]

Licence Manager répond à un vrai problème : anticiper l'expiration des licences pour éviter que nos clients se retrouvent bloqués. La demande venait des équipes internes, et avec mon binôme nous devions la transformer en quelque chose de clair.

Au départ, un besoin est rarement précis. J'ai par exemple questionné un client qui demandait un simple « filtre à date » : en creusant, je lui ai demandé s'il voulait encadrer deux dates, ou n'afficher que les licences avant ou après une date donnée — et j'ai ainsi cerné son besoin réel. À partir du cahier des charges, j'ai participé aux notes de cadrage, aux wireframes, puis aux user stories découpées et notées en points de complexité **(Formaliser les besoins utilisateurs)**.

Sur ces wireframes, j'ai aussi soigné la présentation : un code couleur clair pour distinguer d'un coup d'œil ce qui est cliquable, une navigation logique du tableau de bord vers le détail. Et j'ai pensé à l'accessibilité — contraste texte/fond, navigation possible au clavier — pour respecter des normes de type RGAA **(Respecter une norme de présentation des écrans et l'accessibilité)**.

Enfin, pour cadrer la charge, j'ai construit un tableau de chiffrage complet : j'ai découpé le projet en blocs puis en tâches, estimé chaque tâche en jours, appliqué un coefficient de réalisme, et partagé le tout avec l'équipe pour valider la cohérence **(Estimer la charge de traitement)**.

Ce que je retiens : un besoin, ce n'est pas une phrase qu'on note — on creuse, on découpe, on chiffre.

---

[SLIDE 7 · LM — données & architecture · Bloc 1 · 2 · ~2 min 15]

Une fois le besoin cadré, place à la conception technique.

J'ai structuré l'application selon une logique MVC : la vue, la logique, les données, chacune dans son rôle. L'intérêt, c'est la solidité : un défaut reste isolé dans sa zone, et on peut faire évoluer une partie sans casser les autres **(Concevoir l'architecture d'une solution fiable)**.

J'ai aussi veillé à ce que les fonctions qui lisent ou modifient les données restent indépendantes du stockage. Concrètement, dans ThingWorx, les Mashups — la vue — ne touchent jamais la base directement : ils passent toujours par des services dédiés. Si demain on change de source de données, il suffit d'adapter un seul service **(Concevoir des services d'accès aux données indépendants du stockage)**.

Côté base, elle tournait sous PostgreSQL dans Docker. Je me suis appuyé sur les clés et les contraintes d'intégrité pour garantir la cohérence et éviter toute corruption des données **(Garantir un accès sécurisé aux données par des contraintes et des déclencheurs)**. Et pour anticiper, j'ai formalisé une matrice des risques, en évaluant la probabilité et la criticité de chacun afin de mieux les prévenir **(Identifier les risques et leur niveau de criticité)**.

Tout cela repose sur un modèle de données que j'ai conçu à partir des règles de gestion : les licences, les clients, les groupes, les notifications, l'historique, et leurs liens **(Modéliser une base de données adaptée)**. Et j'ai pensé cette architecture en couches réutilisables, pour qu'elle s'insère proprement dans le système d'information présent et futur de l'entreprise **(S'insérer dans l'urbanisation du SI par une architecture en couches)**.

---

[SLIDE 8 · LM — piloter de bout en bout · Bloc 2 · ~2 min 15]

Concevoir ne suffit pas : il a fallu piloter. Et sur ce projet, j'ai touché à tout le pilotage d'un projet DevOps.

Ma première mission a d'ailleurs été une montée en compétence sur ThingWorx, en respectant le management et les processus déjà en place dans l'entreprise **(Respect des processus de l'entreprise)**. J'ai aussi été amené à repenser un processus existant pour améliorer les résultats et les conditions de travail **(Réingénierie d'un processus)**, et à formaliser la circulation des documents générés, en identifiant les acteurs, leurs rôles et l'origine des informations **(Formaliser la circulation des documents)**.

Pour le planning, je me suis appuyé sur l'expérience et sur un Gantt pour estimer des délais réalistes, en tenant compte de la disponibilité réelle et des dates de livraison **(Estimer les délais de réalisation)**. Au quotidien, nous avons coordonné le projet en Agile, avec un board Scrum/Kanban et des dailies, pour respecter les coûts, les délais et la qualité tout en limitant les risques **(Coordonner un projet en méthode Agile)**.

En fin de mission, j'ai clôturé proprement : validation du livrable par les parties concernées et campagne de recette dans l'outil Squash, avec un PV **(Clôturer une mission par un PV de recette)**. J'ai ensuite dirigé la réunion de présentation et fait la démo de la plateforme, en adaptant mon discours pour emporter l'adhésion des décideurs **(Adapter son discours pour la présentation client)**.

J'ai aussi réalisé la procédure d'intégrabilité d'un correctif dans l'environnement de test, selon les bonnes pratiques ITIL, en vérifiant chaque point de contrôle **(Réaliser la procédure d'intégrabilité selon ITIL)**. Tout cela dans un cadre collaboratif, en reformulant les demandes et en adaptant mon discours à chaque interlocuteur **(Interagir dans un environnement de travail collaboratif)**. Et parce que nos échanges se font aussi à l'international, j'ai produit la documentation à la fois en français et en anglais **(Communiquer en français comme en anglais)**.

Autrement dit : sur ce bloc, mon réflexe a toujours été le même — livrer, mesurer, communiquer.

---

[SLIDE 9 · LM — développer & échanger · Bloc 3 · 4 · ~2 min 15]

Vient enfin le développement lui-même.

J'ai cherché à produire un code lisible, maintenable et robuste, avec une approche objet propre **(Orienter son style de programmation vers un code propre)**, et à ne jamais dupliquer une même logique, en appliquant le principe DRY et en réutilisant l'existant plutôt que de tout réécrire **(Choisir le bon degré de réutilisation de code)**.

Face à une difficulté, je m'appuie sur mes ressources et, si besoin, sur un expert pour lever un doute technique **(Utiliser les ressources ou un expert pour lever les doutes techniques)**. Ma méthode : décomposer un problème complexe en sous-problèmes plus simples **(Décomposer un problème complexe)**, puis traduire la solution algorithmique en code avec l'outil adapté **(Traduire une solution algorithmique en code)**. Il m'est aussi arrivé de reprendre et de modifier un algorithme existant sans introduire de dysfonctionnement, en m'adaptant à la logique de son auteur **(Modifier un algorithme existant)**, et de corriger mes erreurs en interprétant les messages du compilateur ou du système **(Remédier aux erreurs par le debugging)**.

J'ai également intégré des éléments logiciels hétérogènes et réutilisé des services externes pour produire des livrables cohérents **(Intégrer des éléments logiciels hétérogènes)**, tout en rendant compte de mon avancement chaque jour dans notre outil de suivi, pour situer ma tâche dans l'ensemble du projet **(Estimer sa disponibilité et rendre compte via le suivi d'activité)**.

Et pour finir sur le bloc 4 : Licence Manager échange des données avec l'extérieur grâce à l'import et l'export de licences au format CSV, entre systèmes émetteurs et récepteurs **(Permettre l'import et l'export de données entre logiciels)**.

---

[SLIDE 10 · Projet 02 · ~5 s]

J'en viens maintenant à mon projet technique : Neural ES.

---

[SLIDE 11 · NES — fiabilité & qualité · Bloc 1 · ~2 min]

Neural ES est une application desktop qui acquiert et analyse des ondes EEG en temps réel, pour un usage clinique. Le backend est en Python, le frontend en Vue 3 et TypeScript. L'enjeu est fort : si l'algorithme interprète mal un signal, tous les résultats deviennent faux.

Comme c'est un projet développé à plusieurs, il fallait garantir un code propre et homogène. J'ai donc mis en place une pipeline d'intégration continue avec GitHub Actions : à chaque push, elle lance ruff sur le back Python — qui vérifie le respect de la norme PEP8 et des conventions — et un build qui contrôle les types côté TypeScript. Si une étape échoue, le check passe au rouge et le code défectueux est bloqué avant d'atteindre la branche principale. C'est ainsi que je prends en compte les recommandations qualité de la norme en vigueur pour l'architecture logicielle **(Prendre en compte les impératifs et recommandations qualité)**.

L'intérêt, c'est qu'on n'attend plus la fin du cycle pour corriger : la norme est imposée automatiquement à toute l'équipe, ce qui réduit la dette technique et stabilise le projet.

---

[SLIDE 12 · NES — tests unitaires EEG · Bloc 3 · ~1 min 30]

Sur ce même projet, j'ai poussé la rigueur des tests, sur le fichier de calcul du signal, eeg_processor.

J'ai préparé des jeux d'essai couvrant plusieurs catégories, dans le but de livrer un logiciel déverminé, exempt d'anomalies **(Préparer des jeux d'essai)**. Et surtout, j'ai adopté une démarche systématique de recherche d'erreurs, en envisageant toutes les possibilités, même les plus improbables **(Rechercher systématiquement l'erreur en envisageant toutes les possibilités)** : le cas normal, où je génère une onde alpha à 10 Hz plus forte qu'une thêta à 6 Hz et je vérifie que les deux sont détectées dans le bon ordre ; le cas limite, un signal trop court, où je m'assure que la fonction renvoie zéro sans planter ; et les cas extrêmes, où je pousse le score de fatigue jusqu'à 0 puis 100.

Je garde le détail du code pour vos questions, mais tous mes tests passent au vert.

---

[SLIDE 13 · NES — interfaces d'échange · Bloc 4 · ~1 min 30]

Enfin, Neural ES m'a permis de travailler les interfaces d'échange de données.

J'ai d'abord procédé à une analyse organique d'un logiciel existant, par l'étude de son code et de ses données, pour reconstituer une documentation technique qui n'existait pas **(Analyse organique et rétro-documentation)**. J'ai ensuite fait des analogies et des différenciations entre les données à échanger, à l'aide de dictionnaires de données, pour permettre leur échange entre logiciels **(Établir des tables de correspondance entre données)**. Quand certaines données manquaient, je les ai produites en les agrégeant ou en les calculant à partir de l'existant, dans le respect du RGPD **(Produire des données par agrégation)**.

Et pour fiabiliser l'environnement, j'ai écrit des scripts système — en shell et en PowerShell — pour automatiser l'installation et la configuration, afin de simuler l'environnement d'exécution du logiciel à tester **(Écrire des scripts système d'automatisation)**.

---

[SLIDE 14 · Synthèse · ~1 min 30]

Pour résumer. À travers ces deux projets, mes 36 compétences se répartissent sur les quatre blocs. Le bloc 1, concevoir : besoins, architecture, qualité et sécurité. Le bloc 2, piloter : Agile, DevOps, relation client, communication bilingue. Le bloc 3, développer : algorithmique, code, debugging et tests. Et le bloc 4, échanger : rétro-documentation, correspondances, flux et scripts.

Licence Manager couvre le cycle complet, Neural ES apporte la profondeur technique. Ensemble : 36 compétences, 2 projets, 4 blocs — rien n'est laissé de côté.

---

[SLIDE 15 · Merci · ~30 s]

Ce que je retiens de ces deux ans, c'est qu'être développeur, ce n'est pas seulement coder : c'est penser tout le cycle de vie d'une application. Mon objectif est de continuer dans cette voie, comme développeur full-stack.

Je vous remercie de votre attention, et je suis prêt à répondre à vos questions.

---

## Vérification : les 36 compétences, citées une seule fois

**Bloc 1 — Concevoir (10)** — slides 6, 7, 11, 12

1. Formaliser les besoins utilisateurs — S6
2. Prendre en compte les recommandations qualité — S11
3. Concevoir une architecture fiable — S7
4. Services d'accès aux données indépendants du stockage — S7
5. Recherche systématique de l'erreur — S12
6. Estimer la charge de traitement — S6
7. Norme de présentation des écrans / accessibilité (RGAA) — S6
8. Identifier les risques et leur criticité — S7
9. Style de programmation / code propre — S9
10. Sécurité BDD (contraintes, déclencheurs) — S7

**Bloc 2 — Piloter (13)** — slides 7, 8, 9

1. Respect des processus de l'entreprise — S8
2. Réingénierie d'un processus — S8
3. Circulation des documents — S8
4. Modéliser une base de données — S7
5. Urbanisation du SI / architecture en couches — S7
6. Réutilisation de code (DRY) — S9
7. Estimer les délais — S8
8. Coordination Agile (Scrum/Kanban) — S8
9. Clôture de mission (PV de recette) — S8
10. Présentation client / adhésion des décideurs — S8
11. Intégrabilité (ITIL) — S8
12. Travail collaboratif — S8
13. Communication FR/EN — S8

**Bloc 3 — Développer (8)** — slides 9, 12

1. Lever les doutes techniques — S9
2. Décomposer un problème complexe — S9
3. Traduire l'algorithme en code — S9
4. Modifier un algorithme existant — S9
5. Debugging — S9
6. Intégration d'éléments hétérogènes — S9
7. Préparer des jeux d'essai (tests unitaires) — S12
8. Suivi d'activité — S9

**Bloc 4 — Échanger (5)** — slides 9, 13

1. Rétro-documentation (analyse organique) — S13
2. Tables de correspondance — S13
3. Production de données par agrégation — S13
4. Import / export de données — S9
5. Scripts d'automatisation — S13