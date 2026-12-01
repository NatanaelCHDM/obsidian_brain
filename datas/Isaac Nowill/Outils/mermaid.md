
```mermaid

mindmap
  root((Firewatch))
    Origines
      Ferme
      Famille
    Motivation
      Devoir
      Ambition
    Caractère
      Douceur
      Empathie
    Force
      Musculature
      Discipline
    Obstacles
      Société
      Peur d'échouer
    Destin
      Pompière
      Héroïne
```



---
Voici exactement ce que tu veux, Natanael : 👉 **un schéma Mermaid prêt à coller dans Obsidian** 👉 **une carte mentale avec 6 points** 👉 **un mini‑cours clair et structuré pour que tu puisses écrire tes propres schémas Mermaid ensuite**

Aucune image, juste du code + pédagogie.

# 🧠 **Carte mentale Mermaid (6 points)**

_(Tu peux coller ça directement dans Obsidian)_

mermaid

```mermaid
mindmap
  root((Firewatch))
    Origines
      Ferme
      Famille
    Motivation
      Devoir
      Ambition
    Caractère
      Douceur
      Empathie
    Force
      Musculature
      Discipline
    Obstacles
      Société
      Peur d'échouer
    Destin
      Pompière
      Héroïne
```

Tu peux changer les mots comme tu veux. Chaque indentation crée une branche.

# 📘 **Cours : comprendre les bases de Mermaid pour écrire tes propres schémas**

## 🧩 **1. Mermaid fonctionne par “blocs”**

Tu écris un bloc comme ceci :

mermaid

``` -mermaid-
type_de_schema
  contenu
```

Les types les plus utiles pour Obsidian :

- **mindmap** — cartes mentales
    
- **flowchart** — schémas de flux
    
- **sequence** — interactions entre personnages
    
- **classDiagram** — structure de données / objets
    
- **stateDiagram** — états d’un système
    
- **timeline** — chronologies
    

Pour une carte mentale : `mindmap`.

## 🌳 **2. Mindmap : la logique d’indentation**

Mermaid lit les niveaux comme ceci :

- **Pas d’indentation** → le centre
    
- **Une indentation** → branches principales
    
- **Deux indentations** → sous‑branches
    
- etc.
    

Exemple :

mermaid

```mermaid
mindmap
  root((Centre))
    Branche1
      SousBranche1
      SousBranche2
    Branche2
      SousBranche3
```

## 🔗 **3. Flowchart : les flèches**

Si tu veux faire un schéma logique :

mermaid

```mermaid
flowchart TD
  A[Départ] --> B[Étape 1]
  B --> C[Étape 2]
  C --> D[Fin]
```

- `TD` = Top → Down
    
- `LR` = Left → Right
    
- `RL` = Right → Left
    
- `BT` = Bottom → Top
    

## 🧱 **4. Les formes dans les flowcharts**

Tu peux changer les formes :

- `[texte]` → rectangle
    
- `((texte))` → cercle
    
- `{texte}` → condition
    
- `>texte]` → terminator
    
- `((texte))` → noeud rond
    

Exemple :

mermaid

```mermaid
flowchart LR
  A((Départ)) --> B[Action]
  B --> C{Condition ?}
  C -->|Oui| D[Résultat]
  C -->|Non| E[Autre résultat]
```

## 🧬 **5. ClassDiagram : pour structurer tes idées**

Très utile pour tes projets de worldbuilding :

mermaid

```mermaid
classDiagram
  Firewatch <|-- Pompiere
  Firewatch : force
  Firewatch : empathie
  Pompiere : sauver()
```

## 🕒 **6. Timeline : pour raconter une histoire**

Parfait pour une origin story :

mermaid

```mermaid
timeline
  title Origin Story
  0 : Naissance
  5 : Vie à la ferme
  18 : Premier sauvetage
  20 : Devient pompière
  22 : Devient héroïne
```

## 🎯 **7. Règles d’or pour écrire tes propres schémas**

- **Toujours commencer par le type** (`mindmap`, `flowchart`, etc.)
    
- **Toujours respecter l’indentation**
    
- **Toujours tester dans Obsidian** (Mermaid est intégré nativement)
    
- **Toujours penser “structure” avant d’écrire**
    
- **Toujours garder les noms courts** (Mermaid n’aime pas les phrases longues)
    

Si tu veux, je peux t’aider à créer :

- **un schéma complet de l’origine de Firewatch**
    
- **un schéma de personnalité**
    
- **un schéma de son arc narratif**
    
- **un schéma de son univers**
    

Tu choisis ce qu’on construit ensuite.


```mermaid
---
config:
  pie:
    textPosition: 0.5
    donutHole: 0.8
    highlightSlice: Potassium
  themeVariables:
    pieOuterStrokeWidth: "5px"
---
pie showData
    title Key elements in Product X
    "Calcium" : 42.96
    "Potassium" : 50.05
    "Magnesium" : 10.01
    "Iron" :  5

```


```mermaid
quadrantChart
    title Reach and engagement of campaigns
    x-axis Low Reach --> High Reach
    y-axis Low Engagement --> High Engagement
    quadrant-1 We should expand
    quadrant-2 Need to promote
    quadrant-3 Re-evaluate
    quadrant-4 May be improved
    Campaign A: [0.3, 0.6]
    Campaign B: [0.45, 0.23]
    Campaign C: [0.57, 0.69]
    Campaign D: [0.78, 0.34]
    Campaign E: [0.40, 0.34]
    Campaign F: [0.35, 0.78]

```


```mermaid
block
  columns 3
  a["A label"] Hello:2 ![[Pasted image 20260415173604.png|100]]:2 d

```



| Image                       | Diagramme                                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Firewatch](firewatch.png) | ```mermaid<br>mindmap<br>  root((Firewatch))<br>    Origines<br>    Motivation<br>    Caractère<br>    Force<br>    Obstacles<br>    Destin<br>``` \|<br> |



> [!info] Firewatch
> ![[Pasted image 20260415173604.png]]

```mermaid
flowchart TD
  A[Firewatch] --> B([Voir image])

```


```mermaid
radar-beta
  title Restaurant Comparison
  axis food["Food Quality"], service["Service"], price["Price"]
  axis ambiance["Ambiance"]

  curve a["Restaurant A"]{4, 3, 2, 4}
  curve b["Restaurant B"]{3, 4, 3, 3}
  curve c["Restaurant C"]{2, 3, 4, 2}
  curve d["Restaurant D"]{2, 2, 4, 3}

  graticule polygon
  max 5


```




```mermaid
flowchart LR
  classDef naissance fill:#ffb3ba,stroke:#ff6f6f,stroke-width:2px,color:#000
  classDef ferme fill:#baffc9,stroke:#4caf50,stroke-width:2px,color:#000
  classDef sauvetage fill:#bae1ff,stroke:#2196f3,stroke-width:2px,color:#000
  classDef pompier fill:#ffffba,stroke:#f1c40f,stroke-width:2px,color:#000
  classDef heroine fill:#ffdfba,stroke:#e67e22,stroke-width:2px,color:#000

  A((Naissance)):::naissance --> B([Vie à la ferme]):::ferme --> C{{Premier sauvetage}}:::sauvetage --> D([Devient pompière]):::pompier --> E((Devient héroïne)):::heroine

```



