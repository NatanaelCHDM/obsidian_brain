
**  

### AF - Compétence 4 : Services d'accès aux données

  
----- J’AI FAIS – JE PEUX DECRIRE (je ne sais pas) -----  
Projet d’entreprise : Licence Management v2

Vos fonctions d'accès aux données doivent être INDÉPENDANTES du type  
de BDD (SQL/NoSQL/fichiers).  
Exemples : DAO/Repository pattern, ORM (SQLAlchemy, Hibernate),  
abstraction de la persistance  
Preuves : Code de classe DAO, diagramme de classes, capture BDD

Durant mon alternance au sein de l'équipe Data du groupe 4CAD, j'ai eu l'occasion de travailler sur un projet qui m'a permis d'appréhender la rédaction des besoins utilisateurs. Ce projet concernait le Licence Manager, une application web conçue pour faciliter la gestion des licences logicielles des employés et anticiper leurs dates d'expiration. Il s'agissait d'un besoin concret, exprimé par les équipes internes, et notre rôle consistait à transformer cette demande en un produit structuré, cohérent et fonctionnel. Pour le projet Licence Manager, nous avons eu pour consigne de mettre en place une gestion de BDD sous Postgres. J’ai développé sur le logiciel ThingWorx qui était connecté au serveur via Docker Desltop, nous avons utilisé le SGBD DBeaver afin de visualiser la BDD du projet Licence Manager qui possédait les tables suivantes :

CREATE TABLE prism.lm_client (

  id_client BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  client_name VARCHAR(255) NOT NULL,

  client_email VARCHAR(255),

  date_creation TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP

);

  
  

CREATE TABLE prism.lm_license (

  id_license BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  license_title VARCHAR(255) NOT NULL,

  license_key VARCHAR(255) NOT NULL UNIQUE,

  number_user INTEGER,

  date_creation TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

  date_last_update TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

  date_expiration TIMESTAMP,

  alert_threshold INTEGER DEFAULT 30,

  critical_threshold INTEGER DEFAULT 10,

  license_status VARCHAR(50),

  alert_email BOOLEAN DEFAULT FALSE,

  archived_at TIMESTAMP,

  archived_value VARCHAR(255),

  project_name VARCHAR(255),

  id_client BIGINT,

  uri_binary_file VARCHAR(255),

  CONSTRAINT fk_license_client

    FOREIGN KEY (id_client)

    REFERENCES prism.lm_client(id_client)

);

-----------------------------------

CREATE TABLE prism.lm_license_history (

  id_history        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  id_license        BIGINT NOT NULL,

  event_date        TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

  event_reason      VARCHAR(50) NOT NULL,

  license_title     VARCHAR(255),

  license_key       VARCHAR(255),

  license_status    VARCHAR(50),

  date_expiration   TIMESTAMP,

  days_remaining    INTEGER,

  alert_threshold   INTEGER,

  critical_threshold INTEGER,

  id_client         BIGINT,

  project_name      VARCHAR(255), -- si tu ajoutes ce champ à lm_license

  triggered_by      VARCHAR(100), 

  notes             TEXT,

  

  CONSTRAINT fk_history_license

    FOREIGN KEY (id_license)

    REFERENCES prism.lm_license(id_license)

);

  
  

CREATE INDEX idx_lmhist_license  ON prism.lm_license_history(id_license);

CREATE INDEX idx_lmhist_date     ON prism.lm_license_history(event_date DESC);

  
  
  

CREATE TABLE prism.lm_product (

  id_product BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  id_license BIGINT NOT NULL,

  product_name VARCHAR(255) NOT NULL,

  version VARCHAR(100),

  ref_entity VARCHAR(255),

  CONSTRAINT fk_product_license

    FOREIGN KEY (id_license) 

    REFERENCES prism.lm_license(id_license)

    ON DELETE CASCADE

);

  

CREATE TABLE prism.lm_users (

  id_user BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  user_email VARCHAR(255) NOT NULL UNIQUE,

  user_name VARCHAR(100),

  user_first_name VARCHAR(100)

);

  

CREATE TABLE prism.lm_group (

  id_group BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  group_name VARCHAR(100) NOT NULL UNIQUE

);

  

CREATE TABLE prism.lm_users_group (

  id_group BIGINT NOT NULL,

  id_user BIGINT NOT NULL,

  PRIMARY KEY (id_group, id_user),

  CONSTRAINT fk_ug_group

    FOREIGN KEY (id_group)

    REFERENCES prism.lm_group(id_group)

    ON DELETE CASCADE,

  CONSTRAINT fk_ug_user

    FOREIGN KEY (id_user)

    REFERENCES prism.lm_users(id_user)

    ON DELETE CASCADE

);

  

CREATE TABLE prism.lm_license_group (

  id_license BIGINT NOT NULL,

  id_group BIGINT NOT NULL,

  PRIMARY KEY (id_license, id_group),

  CONSTRAINT fk_lg_license

    FOREIGN KEY (id_license)

    REFERENCES prism.lm_license(id_license)

    ON DELETE CASCADE,

  CONSTRAINT fk_lg_group

    FOREIGN KEY (id_group)

    REFERENCES prism.lm_group(id_group)

    ON DELETE CASCADE

);

  

CREATE TABLE prism.lm_notification (

  id_notification BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

  id_license BIGINT NOT NULL,

  date_send TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

  status_send VARCHAR(50),

  type_notification VARCHAR(50),

  CONSTRAINT fk_notification_license

    FOREIGN KEY (id_license) 

    REFERENCES prism.lm_license(id_license)

    ON DELETE CASCADE

);

  

CREATE TABLE prism.lm_license_users (

  id_license BIGINT NOT NULL,

  id_user BIGINT NOT NULL,

  PRIMARY KEY (id_license, id_user),

  CONSTRAINT fk_lu_license

    FOREIGN KEY (id_license)

    REFERENCES prism.lm_license(id_license)

    ON DELETE CASCADE,

  CONSTRAINT fk_lu_user

    FOREIGN KEY (id_user)

    REFERENCES prism.lm_users(id_user)

    ON DELETE CASCADE

);

  
  

Quand j'ai écris des fonctions qui vont chercher ou modifier des données, elles ne dépendent pas du type de base de données utilisée.

Autrement dit, mon code ne doit pas “savoir” si j'utilise :

- une base SQL,
    
- une base NoSQL
    
- une API externe
    
- un fichier CSV
    
- ou même ThingWorx DataTables
    

Mon code doit juste demander des données, sans se soucier d’où elles viennent.

Pourquoi c’est important ?  
Parce que si demain l’entreprise change de base de données, mon application ne doit pas casser.  
Je dois pouvoir remplacer la BDD sans réécrire toute mon application.

C’est ça, une architecture fiable et évolutive.

Exemple concret dans mon contexte (ThingWorx / Licence Manager)  
J'ai :

- des services (Controller)
    
- qui allaient chercher des données dans les DataTables (Model)
    
- pour les afficher dans les Mashups (View)  
    Si mes services sont bien écrits, ils ne doivent pas dépendre du fait que les données viennent d’une DataTable ThingWorx.  
    Ils doivent juste appeler une fonction du type :  
    getLicences()  
    ou  
    saveLicence(licence)
    

Et derrière, le modèle se débrouille pour aller chercher les données dans la bonne source.

Il faut que je montre que j'ai compris :

- mes fonctions d’accès aux données doivent être isolées
    
- mon code métier ne doit pas dépendre du type de BDD
    
- je sépare bien Model / View / Controller
    
- je pense réutilisation et évolutivité  
    C’est exactement ce que j'ai fais dans Licence Manager v2.
    

**