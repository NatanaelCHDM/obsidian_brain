

Je vais d'abord lire ton dossier de validation pour comprendre ton support réel, puis je te construirai une structure adaptée. Commençons par consulter la méthode de lecture de fichiers.97 pages avec du texte extractible. Je vais extraire le contenu pour comprendre ton dossier.Excellent, le contexte est clair. Maintenant je lis le portefeuille de preuves pour comprendre comment tu traites chaque compétence. Je vais parcourir les 4 blocs.Je continue avec les blocs 2, 3 et 4.J'ai lu les deux documents en entier. Voici ce que j'en retire avant de te donner la structure.

Ta grille (PDF 1) valide **4 blocs de compétences**, pas 36 items isolés. Les 36 compétences sont le détail que le jury coche à l'intérieur de chaque bloc — mais leur décision finale est bloc par bloc. C'est capital pour ta stratégie.

Ton dossier (PDF 2) repose sur **deux projets** qui se complètent parfaitement :

- **Licence Manager (LM)** — ton projet pro chez 4CAD (équipe Data), une web app ThingWorx + PostgreSQL pour gérer l'expiration des licences clients. Il couvre à lui seul ~25 compétences : tout le cycle de vie (conception → pilotage Agile → dev → échange CSV).
- **Neural ES (NES)** — ton projet Fil Rouge Ynov, app desktop d'acquisition/analyse d'ondes EEG en temps réel (Python + Vue 3 + TS, CI GitHub Actions, pytest). Il porte la **profondeur technique et la fiabilité** : qualité, tests, algorithmes, scripts, rétro-doc.

## La règle d'or (à ne surtout pas rater)

Ne récite **jamais** tes 36 compétences une par une. En 20 minutes ça fait 33 secondes chacune : une check-list plate qui n'impressionne aucun jury, et qui répète un dossier qu'ils ont déjà lu. À la place :

1. **Tu racontes tes 2 projets** en suivant le cycle de vie d'une application. Les compétences émergent naturellement là où elles vivent.
2. **Tu balises pour le jury** : « Ici, je couvre le bloc 1, conception » — comme ça ils cochent leur grille sans effort pendant que tu parles.
3. **Tu gardes tes démonstrations techniques les plus solides pour les 10 min de questions** (le test EEG, l'abstraction des services ThingWorx, la pipeline CI). Ne dévoile pas tout : donne-leur envie de creuser là où tu es fort.

## Structure minutée (≈20 min)

**0 · Accroche + toi (≈2 min)** Nom, 22 ans, Bachelor 3, alternance 4CAD IoT équipe Data, spécialité ThingWorx. Ton accroche perso : le dessin → un site pour l'exposer → le déclic pour le dev (c'est authentique et mémorable, garde-le). Puis annonce du plan : _« Je vais présenter mes compétences à travers deux projets complémentaires : un projet d'entreprise complet, Licence Manager, et un projet technique exigeant, Neural ES. »_

**1 · Le cadre : entreprise + métier (≈1 min 30)** 4CAD Group en deux phrases (intégrateur de solutions numériques pour l'industrie, le « connexateur », toi dans la filière IoT/Data sur ThingWorx). Ton métier : développeur full-stack, et _« les 4 blocs du titre correspondent en fait au cycle de vie d'une application : la concevoir, la piloter, la développer, la faire dialoguer avec d'autres logiciels. »_ Cette phrase-là structure toute la suite.

**2 · Projet Licence Manager — le fil rouge (≈9 min)** — suis le cycle de vie :

- _Conception (≈3 min)_ → « **Bloc 1** ». Le besoin flou du client, tes questions précises sur le filtre à date (excellent exemple concret, garde-le), les wireframes, les user stories avec points de complexité, le chiffrage (`chiffrage.xlsm`), l'architecture MVC et le schéma de contexte, la modélisation de la BDD PostgreSQL (`schema_bdd`). Tu glisses ici que la BDD tourne sous Docker, visualisée via DBeaver.
- _Pilotage DevOps (≈2 min 30)_ → « **Bloc 2** ». L'Agile (board, dailies, Kanban), l'estimation des délais (Gantt), la matrice RACI, la recette avec Squash_TM et le PV de clôture, la présentation client (`demo_oral`), la doc utilisateur FR + EN. C'est ton bloc le plus riche (13 compétences) : ne t'attarde pas sur chaque item, montre que tu as **piloté un projet de bout en bout**.
- _Développement (≈2 min 30)_ → « **Bloc 3** ». La décomposition d'un problème en sous-problèmes, la traduction algo → code dans ThingWorx, les **services d'accès aux données indépendants du stockage** (ton meilleur argument technique du projet : les Mashups ne touchent jamais la BDD, ils passent par des services), le principe DRY, le suivi d'activité sur le board.
- _Échange de données (≈1 min)_ → « **Bloc 4** ». L'import/export CSV des licences (flux entrants/sortants entre systèmes).

**3 · Projet Neural ES — la profondeur technique (≈5 min)** :

- _Contexte + exigence de fiabilité (≈2 min)_ → « **Bloc 1, qualité** ». Un EEG clinique : si l'algorithme interprète mal un signal, tous les résultats sont faux. D'où ta pipeline **CI GitHub Actions** (ruff sur le backend Python, vérification des types TS sur le front) qui bloque le code défectueux avant la branche main.
- _Tests unitaires — ta démo forte (≈1 min 30)_ → « **Bloc 3, tests** ». `test_eeg_processor.py` : cas normal, cas limite (signal trop court → retourne zéro), cas extrêmes (score de fatigue à 0 et 100). C'est là que tu montres que tu penses en développeur rigoureux. Décris ta démarche, garde le détail du code pour les questions.
- _Interfaces d'échange (≈1 min 30)_ → « **Bloc 4** ». Rétro-documentation d'un existant (`retro-ingenierie-architecture.md`), tables de correspondance, production de données par agrégation, scripts d'automatisation (`setup.ps1`, `ci.yml`).

**4 · Bilan + les 4 blocs (≈2 min)** Affiche un tableau de synthèse (voir ci-dessous) qui montre d'un coup d'œil que tes 36 compétences / 4 blocs sont couverts par tes 2 projets. Ce que tu as appris, ta projection métier (full-stack), et : _« Je me tiens à votre disposition pour approfondir. »_

Total ≈ 19 min 30 — tu as une petite marge de sécurité.

## Tableau de couverture des 36 compétences

À transformer en une seule slide de synthèse pour ta partie 4 — c'est ta preuve visuelle que rien n'est oublié.

|Bloc|Compétences (résumé)|Projet|Preuve clé|
|---|---|---|---|
|**BC01** Conception + sécurité|Besoins users, normes qualité, archi fiable, services de données, recherche d'erreurs, estimation charge, RGAA, risques sécurité, clean code, sécurité BDD (10)|LM (7) + NES (3)|wireframes, `ci.yml`, `schema_contexte`, `bdd_dbeaver`, `test_eeg_processor`, `chiffrage.xlsm`, `matrice_risques`|
|**BC02** Pilotage DevOps|Processus entreprise, réingénierie, workflow docs, modélisation BDD, urbanisation SI, DRY, estimation délais, Agile, clôture recette, présentation client, ITIL, collaboratif, comm FR/EN (13)|LM (13)|`capture_board`, `diag_gantt`, `matrice_RACI`, `squash_*`, `demo_oral`, `doc_user` + `doc_user_ang`|
|**BC03** Développement|Lever les doutes, décomposition algo, traduction→code, modif algo, debugging, intégration hétérogène, tests unitaires, suivi d'activité (8)|LM (7) + NES (1)|`algorithme_twx`, `test_eeg_processor`, `capture_board`|
|**BC04** Échange de données|Rétro-doc, tables de correspondance, agrégation, import/export, scripts (5)|NES (4) + LM (1)|`retro-ingenierie-architecture.md`, `data.csv`, `setup.ps1`, `ci.yml`|

## Les 10 min de questions — ce à quoi te préparer

Le jury cherche à vérifier que **tu as vraiment fait le travail** et que tu peux défendre tes choix. Prépare des réponses courtes et sûres à :

- « Pourquoi MVC plutôt qu'une autre architecture ? » — sépare les responsabilités, isole les bugs, facilite la reprise (ton argument alternant : retrouver tes repères après une semaine à l'école).
- « Concrètement, comment un Mashup accède-t-il à une donnée sans toucher la BDD ? » — décris le service intermédiaire ThingWorx.
- « Montre-moi / explique-moi un de tes tests EEG. » — le cas limite signal trop court est ta meilleure démo.
- « Comment as-tu estimé tes délais ? Étais-tu dans les temps ? » — le chiffrage brut + coefficient de réalisme, et le suivi quotidien sur le board.
- « Qu'est-ce que tu ferais différemment aujourd'hui ? » — question quasi systématique : prépare **une** réponse honnête (ex. gérer le RGAA dès la conception, pas après).

## Deux points de vigilance à corriger avant l'oral

1. **RGAA (compétence 2.1.7)** : dans ton dossier c'est écrit au conditionnel (« si l'on m'avait demandé… j'aurais… »). Un jury peut y voir une compétence non démontrée. Prépare de quoi la solidifier à l'oral : cite au moins un critère que tu as _réellement_ appliqué (ton code couleur des wireframes = contraste/lisibilité, navigation logique).
2. **Équilibre du temps** : le Bloc 2 a 13 compétences mais ne mérite pas 13/36 du temps. Traite-le comme « j'ai piloté un projet complet » et concentre tes minutes sur ce que tu peux _défendre techniquement_ (Blocs 1 et 3).

Veux-tu que je transforme ça en un **script minuté imprimable** (ce que tu dis, phrase par phrase, avec les tops de minutage) que tu pourras répéter, ou en un **plan de slides** ? Dis-moi aussi si les 20 min sont stricts et si une démo live est autorisée — j'ajusterai le découpage.