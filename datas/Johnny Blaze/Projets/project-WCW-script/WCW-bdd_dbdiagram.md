
momentos libres


MongoDB
username : natanaelchdm_db_user
password : sLsKmykeD93A7odY

// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs
// npm run db:seed

Table personnages {
  id int [pk, increment]
  nom varchar
  alias varchar
  type varchar
  description_courte text
  description_longue text
  statut varchar
  espece_id int
  canon_level varchar
  notes_auteur text
}

Table regions {
  id int [pk, increment]
  nom varchar
  type varchar
  description text
  climat varchar
  statut varchar
  canon_level varchar
}

Table especes {
  id int [pk, increment]
  nom varchar
  type varchar
  morphologie text
  organisation_sociale text
  niveau_technologique varchar
  statut varchar
  canon_level varchar
}

Table chroniques {
  id int [pk, increment]
  titre varchar
  synopsis text
  type varchar
  statut varchar
  canon_level varchar
}

Table continuum {
  id int [pk, increment]
  nom_evenement varchar
  description text
  type varchar
  date_relative varchar
  ere varchar
  importance int
  canon_level varchar
}

Table biodiversarium {
  id int [pk, increment]
  titre varchar
  domaine varchar
  contenu text
  niveau varchar
  canon_level varchar
  notes_auteur text
}
/*
------------------------------------------------
-- TABLES DE LIAISON
------------------------------------------------
*/
Table personnage_region {
  personnage_id int
  region_id int
}

Table personnage_chronique {
  personnage_id int
  chronique_id int
}

Table personnage_evenement {
  personnage_id int
  evenement_id int
}

Table espece_region {
  espece_id int
  region_id int
}

Table espece_chronique {
  espece_id int
  chronique_id int
}

Table chronique_evenement {
  chronique_id int
  evenement_id int
}

Table article_personnage {
  article_id int
  personnage_id int
}

Table article_region {
  article_id int
  region_id int
}

Table article_espece {
  article_id int
  espece_id int
}
/*
------------------------------------------------
-- RELATIONS
------------------------------------------------
*/
Ref: personnages.espece_id > especes.id

Ref: personnage_region.personnage_id > personnages.id
Ref: personnage_region.region_id > regions.id

Ref: personnage_chronique.personnage_id > personnages.id
Ref: personnage_chronique.chronique_id > chroniques.id

Ref: personnage_evenement.personnage_id > personnages.id
Ref: personnage_evenement.evenement_id > continuum.id

Ref: espece_region.espece_id > especes.id
Ref: espece_region.region_id > regions.id

Ref: espece_chronique.espece_id > especes.id
Ref: espece_chronique.chronique_id > chroniques.id

Ref: chronique_evenement.chronique_id > chroniques.id
Ref: chronique_evenement.evenement_id > continuum.id

Ref: article_personnage.article_id > biodiversarium.id
Ref: article_personnage.personnage_id > personnages.id

Ref: article_region.article_id > biodiversarium.id
Ref: article_region.region_id > regions.id

Ref: article_espece.article_id > biodiversarium.id
Ref: article_espece.espece_id > especes.id
