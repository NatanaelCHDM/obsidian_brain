## 1. Principe fondamental à respecter
### Une règle d’or

👉 **Une information ne doit exister qu’à un seul endroit.**  
Tout le reste doit être des références.

Concrètement :
- Un personnage n’existe qu’une fois dans l’almanach
- Une région n’existe qu’une fois dans l’atlas
- Une espèce n’existe qu’une fois dans le codex
- Un événement n’existe qu’une fois dans le continuum
Les autres tables **ne stockent jamais le contenu**, seulement des **liens** vers ces entités.

---
## 2. Vue d’ensemble de ton modèle
Tu peux penser ton univers comme ceci :
- **Le Continuum** est l’axe du temps
- **Les Chroniques** sont des narrations qui traversent le temps
- **L’Atlas** est l’espace
- **Le Codex** est le vivant intelligent
- **L’Almanach** est l’individu
- **Le Biodiversarium** est le savoir explicatif

👉 Le Biodiversarium ne raconte pas.  
👉 Les Chroniques racontent.  
👉 Le Continuum ordonne.

---
## 3. Tables et champs recommandés
### 🧍 Almanach (personnages)
**Rôle**  
Définir les individus uniques.
**Champs**
- id_personnage
- nom
- alias
- type (héros, vilain, civil, entité)
- description_courte
- description_longue
- statut (vivant, mort, disparu)
- date_naissance_continuum_id
- date_mort_continuum_id
- espece_id (clé étrangère vers Codex)
**Relations**
- many-to-many avec Atlas (via une table de liaison personnage_region)
- many-to-many avec Chroniques
- many-to-many avec Continuum
- many-to-many avec Biodiversarium
---
### 🗺️ Atlas (régions)
**Rôle**  
Définir les lieux physiques ou symboliques.
**Champs**
- id_region
- nom
- type (ville, continent, zone sauvage, ruine)
- description
- climat
- statut (habité, abandonné, interdit)
**Relations**
- many-to-many avec Personnages
- many-to-many avec Espèces
- many-to-many avec Chroniques
- many-to-many avec Continuum
- one-to-many avec Biodiversarium
---
### 🧬 Codex (espèces intelligentes)
**Rôle**  
Définir les espèces conscientes ou structurées.
**Champs**
- id_espece
- nom
- type (humaine, animale, hybride, artificielle)
- morphologie
- niveau_technologique
- organisation_sociale
- statut
**Relations**
- one-to-many avec Personnages
- many-to-many avec Régions
- many-to-many avec Chroniques
- many-to-many avec Biodiversarium
---
### 📖 Chroniques (récits)
**Rôle**  
Le fil narratif. Ce qui se lit.
**Champs**
- id_chronique
- titre
- synopsis
- type (arc, chapitre, légende, mythe)
- statut (canon, apocryphe)
**Relations**
- many-to-many avec Personnages
- many-to-many avec Régions
- many-to-many avec Espèces
- many-to-many avec Continuum
---
### ⏳ Continuum (temps)
**Rôle**  
La vérité chronologique.
**Champs**
- id_evenement
- nom_evenement
- description
- type (naissance, guerre, découverte, extinction)
- date_relative
- ere
- importance
**Relations**
- many-to-many avec Personnages
- many-to-many avec Régions
- many-to-many avec Espèces
- many-to-many avec Chroniques
👉 Une chronique peut couvrir plusieurs événements  
👉 Un événement peut apparaître dans plusieurs chroniques

---
### 🌿 Biodiversarium (savoir)
**Rôle**  
Expliquer le monde. Pas le raconter.
**Champs**
- id_article
- titre
- domaine (biologie, sociologie, politique, technologie)
- contenu
- niveau (grand public, expert, interdit)
**Relations**
- many-to-many avec toutes les autres tables
---
## 4. Tables de liaison indispensables
Pour éviter la redondance, tu auras **beaucoup de tables de jointure** :
- personnage_region
- personnage_chronique
- personnage_evenement
- espece_region
- chronique_evenement
- article_personnage
- article_region
- article_espece
Oui, ça fait beaucoup.  
Mais c’est **le prix de la cohérence à long terme**.

---
## 5. Astuce très importante pour un univers massif
Ajoute partout :
- un champ canon_level (canon, secondaire, hypothèse)
- un champ sources ou notes_auteur
- un champ visibilité (public, privé, spoiler)
Ça te sauvera la vie plus tard.