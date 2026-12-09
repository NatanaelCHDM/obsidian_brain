
Je veux créer la base de données la plus simple possible


Table Chronique
- id_chronique PK INTEGER
- titre STRING
- description JSON

Table Atlas
- id_atlas PK INTEGER
- titre STRING
- description JSON

Table Biodiversarium
- id_biodiversarium PK INTEGER
- titre STRING
- description JSON

Table Almanach
- id_almanach PK INTEGER
- titre STRING
- description JSON
- id_atlas FK INTEGER

Table Codex
- id_codex PK INTEGER
- titre STRING
- description JSON

Table Continuum
- id_continuum PK INTEGER
- titre STRING
- description JSON
