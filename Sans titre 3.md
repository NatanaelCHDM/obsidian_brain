CONTEXTE

Je travaille sur un projet de RAG (Retrieval-Augmented Generation)

et je souhaite améliorer la qualité et la fiabilité de mes tests

en générant de nouveaux jeux de benchmarks à partir des documents

PDF disponibles dans ce notebook.

Tu dois analyser les documents PDF fournis et produire un fichier

JSON structuré contenant des questions techniques, leurs réponses

attendues et leurs références documentaires.

OBJECTIF PRINCIPAL

Générer 5 benchmarks distincts contenant chacun 10 questions,

soit un total de 50 entrées.

Ces benchmarks serviront à évaluer :

- La capacité du RAG à retrouver les bonnes informations.

- La précision technique des réponses générées.

- La pertinence des documents et passages retrouvés.

- La capacité du modèle à reformuler une réponse sans en modifier le sens.

- La capacité du modèle à reconnaître une information absente

  de la documentation.

1. CONSTRUCTION DES BENCHMARKS

Créer 5 benchmarks de 10 questions chacun.

Benchmarks 1 et 2 :

- Utiliser exactement les mêmes 10 questions.

- Conserver les mêmes informations techniques attendues.

- Formuler les réponses différemment entre les deux benchmarks.

- Le benchmark 1 doit contenir des réponses techniques directes et concises.

- Le benchmark 2 doit contenir des réponses plus détaillées,

  rédigées avec des formulations différentes.

- Les deux versions doivent rester factuellement équivalentes.

Benchmarks 3, 4 et 5 :

- Générer 10 nouvelles questions différentes pour chaque benchmark.

- Varier les documents, les sujets et les niveaux de difficulté.

- Inclure des questions nécessitant une recherche précise.

- Inclure des questions nécessitant de croiser plusieurs informations.

- Inclure quelques questions dont la réponse n'est pas présente

  dans la documentation, afin de tester la gestion des informations

  manquantes.

2. QUALITÉ DES QUESTIONS

Les questions doivent être :

- Techniques, précises et sans ambiguïté.

- Fondées sur les informations des PDF disponibles.

- Représentatives des interrogations d'un utilisateur réel.

- Suffisamment variées pour tester différentes capacités du RAG.

Éviter les questions trop générales ou les réponses évidentes.

Ne jamais inventer de caractéristiques techniques, de valeurs

numériques ou de références documentaires.

3. STRUCTURE DES SOURCES

Pour chaque question, fournir une source documentaire précise.

Utiliser obligatoirement une structure JSON comprenant :

- Le nom exact du document PDF.

- Le nom du chapitre ou de la section concernée.

- Le ou les numéros de pages contenant l'information.

Si plusieurs documents permettent de répondre à une question,

les référencer tous.

Exemple :

"source": {

  "documents": [

    {

      "name": "document_technique.pdf",

      "sections": [

        {

          "name": "Caractéristiques techniques",

          "pages": [20, 21]

        }

      ]

    }

  ]

}

Les numéros de pages doivent correspondre aux pages réelles

des documents PDF.

Si une information est absente de la documentation,

ne pas inventer de référence.

Dans ce cas, utiliser :

"source": {

  "documents": []

}

4. EXPLICATION DE L'OBJECTIF DES QUESTIONS

Chaque question doit posséder un champ supplémentaire

nommé "objective".

Ce champ doit contenir une chaîne de caractères (string)

rédigée en Markdown.

Il doit expliquer :

- Ce que la question cherche à vérifier.

- Quelle capacité du RAG est évaluée.

- Pourquoi cette question est pertinente pour le benchmark.

L'explication doit être claire, professionnelle et compréhensible

par une personne qui souhaite analyser les résultats des tests.

5. FORMAT JSON ATTENDU

Produire un unique fichier JSON contenant les 5 benchmarks.

Respecter exactement la structure suivante :

{

  "benchmarks": [

    {

      "name": "Benchmark 1 - Réponses techniques concises",

      "questions": [

        {

          "number": 1,

          "question": "Quelle est la charge nominale et la portée maximale du robot KUKA LBR iiwa 7 R800 ?",

          "expected_answer": "La charge nominale est de 7 kg et la portée maximale est de 800 mm.",

          "objective": "**Objectif :** Vérifier la capacité du RAG à retrouver deux caractéristiques techniques précises dans la documentation.",

          "source": {

            "documents": [

              {

                "name": "nom_du_document.pdf",

                "sections": [

                  {

                    "name": "Caractéristiques techniques",

                    "pages": [20, 21]

                  }

                ]

              }

            ]

          }

        }

      ]

    }

  ]

}

IMPORTANT :

Cet exemple illustre uniquement la structure attendue.

Ne pas reprendre automatiquement ses valeurs, son nom de fichier

ou ses références de pages.

6. CONTRAINTES DE GÉNÉRATION

Le fichier final doit respecter les contraintes suivantes :

- Contenir exactement 5 benchmarks.

- Contenir exactement 10 questions par benchmark.

- Contenir exactement 50 entrées au total.

- Utiliser un JSON syntaxiquement valide.

- Utiliser des chaînes de caractères pour les réponses

  et les objectifs.

- Utiliser du Markdown uniquement à l'intérieur des champs

  textuels, notamment "objective".

- Conserver les mêmes questions dans les benchmarks 1 et 2.

- Utiliser des réponses reformulées mais techniquement

  équivalentes dans les benchmarks 1 et 2.

- Fournir des références documentaires précises et vérifiables.

- Ne jamais inventer de sources ou de numéros de pages.

- Ne pas ajouter de commentaires hors de la structure JSON.

7. LIVRABLE ATTENDU

Je souhaite obtenir un document téléchargeable au format .json.

Nom du fichier :

benchmarks_rag_techniques.json

Le fichier doit être directement exploitable par un programme

Python pour charger et exécuter les benchmarks.

Si ton environnement permet la création de fichiers,

génère directement ce fichier et rends-le téléchargeable.

Dans le cas contraire, fournis l'intégralité du contenu JSON

dans un seul bloc de code, sans texte supplémentaire,

afin que je puisse l'enregistrer manuellement.

Avant de finaliser, vérifie :

1. La validité syntaxique du JSON.

2. La présence des 5 benchmarks.

3. La présence des 10 questions par benchmark.

4. La cohérence des réponses techniques.

5. La correspondance des questions entre les benchmarks 1 et 2.

6. La présence et la précision des références documentaires.

7. L'absence d'informations techniques inventées.


8. GÉNÉRATION DU DOCUMENT JSON TÉLÉCHARGEABLE

IMPORTANT : Le livrable attendu est un véritable fichier au format

.json, et non une simple réponse textuelle contenant du JSON.

Je souhaite que tu génères un document téléchargeable nommé :

benchmarks_rag_techniques.json

Ce document doit contenir l'intégralité des 5 benchmarks,

soit 50 entrées au total, conformément à la structure JSON

définie précédemment.

EXIGENCES OBLIGATOIRES :

1. Générer un fichier avec l'extension .json.

2. Intégrer les 5 benchmarks dans un unique fichier.

3. Respecter strictement la structure JSON demandée.

4. Conserver les champs :

   - name

   - questions

   - number

   - question

   - expected_answer

   - objective

   - source

   - documents

   - sections

   - pages

5. Garantir que le JSON est syntaxiquement valide.

6. Utiliser l'encodage UTF-8 pour préserver les accents.

7. Ne pas générer de document PDF, Word ou Markdown

   à la place du fichier JSON.

8. Ne pas tronquer les données et ne pas remplacer

   certaines questions par des exemples ou des résumés.

LIVRAISON :

Je souhaite pouvoir télécharger directement le fichier

benchmarks_rag_techniques.json afin de l'intégrer dans

mon projet 4RAG.

Si tu disposes d'une fonctionnalité permettant de créer

un document téléchargeable, utilise-la en priorité.

Si la génération directe d'un fichier .json n'est pas

techniquement possible, indique-le explicitement et

fournis le contenu JSON intégral, sans omission, afin

que je puisse l'enregistrer manuellement.

CRITÈRE DE RÉUSSITE :

Le résultat doit être un fichier JSON complet, structuré

et directement exploitable par un script Python, sans

nécessiter de modification manuelle.