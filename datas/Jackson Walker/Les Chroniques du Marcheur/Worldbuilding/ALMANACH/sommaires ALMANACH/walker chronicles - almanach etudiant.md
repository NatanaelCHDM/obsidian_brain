---
charactersFolders:
  - datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/ALMANACH/atelier ALMANACH
---


datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/ALMANACH/atelier ALMANACH

```dataviewjs
const config = dv.page("datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/ALMANACH/walker chronicles - almanach");
const folders = config.charactersFolders;


const characters = dv.pages()
    .where(p =>
        !p.file.name.startsWith("_") &&
        p.statut === "etudiant" &&
        folders.some(folder => p.file.path.startsWith(folder + "/"))
    )
    .sort(p => p.file.name, "asc");

dv.table(
    ["Lien", "Nom", "Chronique", "Atlas"],
    characters.map(p => {
        const parts = p.file.path.split("/");
        const univers = parts[parts.length - 3];

        return [
            p.file.link,
            p.name,
            p.chronicle,
            p.atlas,
        ];
    })
);


```









---
---
---


| Lien         | Nom                      | Chronique  | Atlas         |
| ------------ | ------------------------ | ---------- | ------------- |
| **Ismael**   | SAIDI Ismael             | volume 000 | AL-DHIKRAAL   |
| **Ravi**     | KUTRAPALI Ravi (Kirian)  | volume 000 | VISHMA VALLEY |
| **Olivia**   | IBARA Olivia (Olivier)   | volume 000 | MESUMBUJIA    |
| **Amalia**   | RODRIGUEZ Amalia (Gabin) | volume 000 | PYRENEOS      |
| **Emilie**   | PERALTA Emilie           | volume 000 | PYRENEOS      |
| **François** | VERDIER François         | volume 000 | PYRENEOS      |
| **Elise**    | DENEUVE Elise            | volume 000 | PYRENEOS      |
| **Victoria** | DA SILVA Victoria        | volume 000 | PYRENEOS      |
| **Yasmine**  | BERRADA Yasmine          | volume 000 | AL-DHIKRAAL   |
| **Alvaro**   | KOBAYASHI Hiro           | volume 000 | NEOKYTO       |
| **Meryem**   | ALTALAB Meryem           | volume 000 | AL-DHIKRAAL   |
| **Hamza**    | BRAHIMI Hamza            | volume 000 | AL-DHIKRAAL   |
| **Nikodem**  | HOFFMAN Nikodem          | volume 000 | VODAKYA       |
| **Charles**  | ROUSSEAU Charles         | volume 000 | PYRENEOS      |
| **David**    | DOUAWI David             | volume 000 | MESUMBUJIA    |
| **Danvers**  | ANDERSON Steve           | volume 000 | GALWOODS      |
| **Ezio**     | POULAIN Ezio (Zoé)       | volume 000 | PYRENEOS      |
| **Manon**    | GODEFROY Manon           | volume 000 | PYRENEOS      |
| **Mavis**    | NGOMA Mavis              | volume 000 | MESUMBUJIA    |
| **Atlas**    | DELANO Tassanee          | volume 000 | NEOKYTO       |
| **Gabriel**  | DIAZ Gabriel (Chloé)     | volume 000 | PYRENEOS      |
| **Iris**     | MALANDA Iris             | volume 000 | MESUMBUJIA    |
| **Paloma**   | OBAMI Paloma             | volume 000 | MESUMBUJIA    |
| **Ines**     | ALAM Ines                | volume 000 | AL-DHIKRAAL   |
| **Johanna**  | WILLIAMS Johanna         | volume 000 | GALWOODS      |
| **Jaiden**   | MOUKASSA Jaiden (Lola)   | volume 000 | MESUMBUJIA    |
| **Mahé**     | GARCIA Mahé              | volume 000 | PYRENEOS      |
| **Nathan**   | LEMAIRE Nathan           | volume 000 | PYRENEOS      |
| **Unagi**    | MAKITA Grâce             | volume 000 | MESUMBUJIA    |
| **Julien**   | MA-SEOK Jun-Seok         | volume 000 | NEOKYTO       |
| **Faustine** | FAUBERT Faustine         | volume 000 | PYRENEOS      |
| **Alex**     | LAZERAS Alexandre        | volume 000 | PYRENEOS      |
| **Manu**     | DIOP Emmanuel            | volume 000 | MESUMBUJIA    |
| **Kev**      | FRANCOIS Kevin           | volume 000 | PYRENEOS      |
| **Daniel**   | SANTIAGO Daniel          | volume 000 | PYRENEOS      |
| **Mehdi**    | HASSAN Mehdi             | volume 000 | AL-DHIKRAAL   |
| **Leo**      | PUJOL Leo                | volume 000 | PYRENEOS      |
| **Agathe**   | BUSQUET Agathe           | volume 000 | PYRENEOS      |
| **Juju**     | VARONA Giulia            | volume 000 | PYRENEOS      |
| **Efia**     | MBANI Efia               | volume 000 | MESUMBUJIA    |
| **Alyssia**  | VALIER Alyssia           | volume 000 | PYRENEOS      |
| **Livia**    | PATEL Livia              | volume 000 | VISHMA VALLEY |
| **Rayan**    | MAHMOUDI Rayan           | volume 000 | AL-DHIKRAAL   |
| **Pheobe**   | BLAKE Pheobe             | volume 000 | GALWOODS      |
| **Yelena**   | KOWALSKI Yelena          | volume 000 | VODAKYA       |
| **Masine**   | SETIAWAN Masine          | volume 000 | RECIF DAMOA   |




---

# Inspiration








| id  | OC prénom        | OC nom    | origin name | Genre | Orientation | Palette   | taille | Cheveux             |
| --- | ---------------- | --------- | ----------- | ----- | ----------- | --------- | ------ | ------------------- |
| 1   | Jackson          | WALKER    | UK          | M cis | Hétéro      | Orange    | 1,66   | roux                |
| 2   | Kaleb            | DIALLO    | AFR         | M cis | Hétéro      | Vert      | 1,66   | brun frisé          |
| 3   | Matthieu         | DUBOIS    | FR          | M cis | Hétéro      | Jaune     | 1,66   | chatain             |
| 4   | Jacob            | COTLER    | FR          | M cis | Ace         | Rouge     | 1,66   | blond platine       |
| 5   | Laila            | ORTEGA    | ESP         | F cis | Homo        | Bleu/Rose | 1,6    | blond platine       |
| 6   | Ismael           | SAIDI     | ARA         | M cis | Ace         | Vert      | 1,66   | roux frisé          |
| 7   | Ravi (Kirian)    | KUTRAPALI | IND         | F t   | Hétéro      |           | 1,66   | blond clair         |
| 8   | Olivia (Olivier) | IBARA     | AFR         | F t   | Bi          |           | 1,66   | brun frisé          |
| 9   | Amalia (Gabin)   | RODRIGUEZ | ESP         | F t   | Bi          |           | 1,66   | blond platine       |
| 10  | Karina           | PERALTA   | ESP         | F cis | Homo        | Rouge     | 1,6    | blond platine       |
| 11  | Sacha            | VERDIER   | FR          | M cis | Homo        |           | 1,66   | blond foncé         |
| 12  | Elise            | DENEUVE   | FR          | F cis | Hétéro      |           | 1,6    | blond foncé         |
| 13  | Victoria         | DA SILVA  | ESP         | F cis | Homo        |           | 1,6    | blond foncé         |
| 14  | Yasmine          | BERRADA   | ARA         | F cis | Bi          |           | 1,6    | blond foncé frisé   |
| 15  | Hiro             | KOBAYASHI | ASI         | M cis | Hétéro      |           | 1,66   | blond foncé lisse   |
| 16  | Meryem           | TALEB     | ARA         | F cis | Hétéro      |           | 1,6    | blond foncé frisé   |
| 17  | Hamza            | BRAHIMI   | ARA         | Nb    | Bi          |           | 1,66   | blond foncé frisé   |
| 18  | Nikodem          | HOFFMAN   | RUS         | M cis | Homo        |           | 1,66   | blond clair         |
| 19  | Charles          | ROUSSEAU  | FR          | M cis | Hétéro      |           | 1,66   | blond clair         |
| 20  | David            | DOUAWI    | AFR         | M cis | Homo        |           | 1,66   | chatain frisé       |
| 21  | Steve            | ANDERSON  | UK          | M cis | Hétéro      |           | 1,66   | blond clair         |
| 22  | Ezio (Zoé)       | POULAIN   | FR          | M t   | Homo        |           | 1,6    | teint               |
| 23  | Manon            | GODEFROY  | FR          | F cis | Homo        |           | 1,6    | chatain             |
| 24  | Mavis            | NGOMA     | AFR         | F cis | Bi          |           | 1,6    | chatain frisé       |
| 25  | Tassanee         | DELANO    | ASI         | F cis | Bi          |           | 1,6    | blond clair lisse   |
| 26  | Gabriel (Chloé)  | DIAZ      | ESP         | M t   | Bi          |           | 1,6    | blond platine       |
| 27  | Iris             | MALANDA   | AFR         | F cis | Homo        |           | 1,6    | brun frisé          |
| 28  | Phoebe           | OBAMI     | AFR         | F cis | Homo        |           | 1,6    | brun frisé          |
| 29  | Ines             | ALAM      | ARA         | F cis | Homo        |           | 1,6    | chatain frisé       |
| 30  | Juliette         | WILLIAMS  | UK          | F cis | Bi          |           | 1,6    | chatain             |
| 31  | Jaiden (Lola)    | MOUKASSA  | AFR         | M t   | Bi          |           | 1,6    | brun frisé          |
| 32  | Mahé             | GARCIA    | ESP         | F cis | Bi          |           | 1,6    | chatain             |
| 33  | Nathan           | LEMAIRE   | FR          | M cis | Homo        |           | 1,66   | blond clair         |
| 34  | Grâce            | MAKITA    | AFR         | F cis | Bi          |           | 1,6    | brun frisé          |
| 35  | Julien Jun-U     | MA-SEOK   | ASI         | M cis | Bi          |           | 1,66   | blond clair lisse   |
| 36  | Faustine         | FAUBERT   | FR          | M cis | Hétéro      |           | 1,66   | roux                |
| 37  | Alexandre        | LAZERAS   | FR          | M cis | Hétéro      |           | 1,66   | roux                |
| 38  | Emmanuel         | DIOP      | AFR         | F cis | Hétéro      |           | 1,6    | brun frisé          |
| 39  | Kevin            | FRANCOIS  | FR          | M cis | Ace         |           | 1,66   | teint               |
| 40  | Diego            | SANTIAGO  | ESP         | M cis | Hétéro      |           | 1,66   | blond platine       |
| 41  | Mehdi            | HASSANI   | ARA         | M cis | Hétéro      |           | 1,66   | blond platine frisé |
| 42  | Leo              | PUJOL     | ESP         | M cis | Hétéro      |           | 1,66   | blond platine       |
| 43  | Agathe           | BUSQUET   | ESP         | F cis | Hétéro      |           | 1,6    | blond platine       |
| 44  | Giulia           | VARONA    | ESP         | F cis | Bi          |           | 1,6    | blond platine       |
| 45  | Efia             | MBANI     | AFR         | F cis | Hétéro      |           | 1,6    | brun frisé          |
| 46  | Alyssia          | VALIER    | FR          | F cis | Hétéro      |           | 1,6    | chatain             |
| 47  | Livia            | PATEL     | IND         | F cis | Hétéro      |           | 1,6    | chatain             |
| 48  | Rayan            | MAHMOUDI  | ARA         | M cis | Hétéro      |           | 1,66   | teint frisé         |
| 49  | Pheobe           | BLAKE     | UK          | F cis | Hétéro      |           | 1,6    | blond platine       |
| 50  | Yelena           | KOWALSKI  | RUS         | F cis | Hétéro      |           | 1,6    | chatain             |
| 51  | Masine           | SETIAWAN  | OC          | F cis | Hétéro      |           | 1,6    | chatain             |



----


| id  | OC prénom        | OC nom    | origin name | Rôle         | Référence                       | 1er couleur |
| --- | ---------------- | --------- | ----------- | ------------ | ------------------------------- | ----------- |
| 1   | Jackson          | WALKER    | UK          | Natanael     | Poisson orange 1                | orange      |
| 2   | Kaleb            | DIALLO    | AFR         | Arthur       | Chat Aquiles                    | noir        |
| 3   | Matthieu         | DUBOIS    | FR          | Maxime       | Chat Zarpas                     | marron      |
| 4   | Jacob            | COTLER    | FR          | Joaquim      | Chat Whisky                     | gris        |
| 5   | Laila            | ORTEGA    | ESP         | Lola         | Chat Flow                       | gris        |
| 6   | Ismael           | SAIDI     | ARA         | Gwenael      | Chat Mambo                      | orange      |
| 7   | Ravi (Kirian)    | KUTRAPALI | IND         | Eliott       | Chat Limite                     | blanc       |
| 8   | Olivia (Olivier) | IBARA     | AFR         | Eliott       | Chat errant brésil              | noir        |
| 9   | Amalia (Gabin)   | RODRIGUEZ | ESP         | Edouard      | Chat Bb                         | gris        |
| 10  | Karina           | PERALTA   | ESP         | Sarah        | Chat Bambou                     | gris        |
| 11  | Sacha            | VERDIER   | FR          | Milo         | Rongeur Gerboise 1              | beige       |
| 12  | Elise            | DENEUVE   | FR          | Anna         | Rongeur Gerboise 2              | beige       |
| 13  | Victoria         | DA SILVA  | ESP         | Mia          | Rongeur Gerboise 3              | beige       |
| 14  | Yasmine          | BERRADA   | ARA         | Nina         | Rongeur Gerboise 4              | beige       |
| 15  | Hiro             | KOBAYASHI | ASI         | Gustavo      | Rongeur Gerboise 5              | beige       |
| 16  | Meryem           | TALEB     | ARA         | Lorenza      | Rongeur Gerboise 6              | beige       |
| 17  | Hamza            | BRAHIMI   | ARA         | Matthieu     | Rongeur Gerboise 7              | beige       |
| 18  | Nikodem          | HOFFMAN   | RUS         | Cedric       | Chien Cookie                    | blanc       |
| 19  | Charles          | ROUSSEAU  | FR          | Virgile      | Rongeur Lapin Blanc             | blanc       |
| 20  | David            | DOUAWI    | AFR         | Flavien      | Chien Caramel                   | marron      |
| 21  | Steve            | ANDERSON  | UK          | Kélian       | Rongeur Souris blanche          | blanc       |
| 22  | Ezio (Zoé)       | POULAIN   | FR          | Tom          | Tortue d'eau douce 1            | vert        |
| 23  | Manon            | GODEFROY  | FR          | Florian      | Rongeur Furet Pranayama         | marron      |
| 24  | Mavis            | NGOMA     | AFR         | Pénélope     | Oiseau Moineau                  | marron      |
| 25  | Tassanee         | DELANO    | ASI         | Hugo         | Chat Starbuck                   | blanc       |
| 26  | Gabriel (Chloé)  | DIAZ      | ESP         | Clément      | Chat à gustavo                  | gris        |
| 27  | Iris             | MALANDA   | AFR         | Schénaitta   | Oiseau Perroquet Ying Yang      | noir        |
| 28  | Phoebe           | OBAMI     | AFR         | Alyssia      | Oiseau Pie                      | noir        |
| 29  | Ines             | ALAM      | ARA         | Lou-Ann      | Rongeur Cochon d'inde Pranayama | marron      |
| 30  | Juliette         | WILLIAMS  | UK          | Romane       | Chat Zorro                      | marron      |
| 31  | Jaiden (Lola)    | MOUKASSA  | AFR         | Layan        | Chat Hardy                      | noir        |
| 32  | Mahé             | GARCIA    | ESP         | Léa          | Chien Java                      | marron      |
| 33  | Nathan           | LEMAIRE   | FR          | Maxime       | Chien Bambou                    | blanc       |
| 34  | Grâce            | MAKITA    | AFR         | Coralie      | Chat Aramis                     | noir        |
| 35  | Julien Jun-U     | MA-SEOK   | ASI         | Axel         | Chien Samba                     | blanc       |
| 36  | Faustine         | FAUBERT   | FR          | Rémi         | Poisson rouge                   | rouge       |
| 37  | Alexandre        | LAZERAS   | FR          | Galdrick     | Poisson orange 2                | orange      |
| 38  | Emmanuel         | DIOP      | AFR         | Méline       | Poisson noir                    | noir        |
| 39  | Kevin            | FRANCOIS  | FR          | Hugo         | Tortue d'eau douce 2            | vert        |
| 40  | Diego            | SANTIAGO  | ESP         | Marino       | Chien Huski Sake                | gris        |
| 41  | Mehdi            | HASSANI   | ARA         | Erwan        | Chien Huski Wyatt               | gris        |
| 42  | Leo              | PUJOL     | ESP         | Nolan        | Chien Huski Djargo              | gris        |
| 43  | Agathe           | BUSQUET   | ESP         | Léana        | Chien Huski Forest              | gris        |
| 44  | Giulia           | VARONA    | ESP         | Karol        | Chien Huski Hatten              | gris        |
| 45  | Efia             | MBANI     | AFR         | Mélusine     | Chat Chamalow                   | noir        |
| 46  | Alyssia          | VALIER    | FR          | Anna         | Ane Popeye                      | marron      |
| 47  | Livia            | PATEL     | IND         | Jeanne       | Chien Sioux                     | marron      |
| 48  | Rayan            | MAHMOUDI  | ARA         | Jeff         | Tortue Michelangelo             | vert        |
| 49  | Pheobe           | BLAKE     | UK          | Schanti      | Ane Esope                       | gris        |
| 50  | Yelena           | KOWALSKI  | RUS         | Héléna MATKO | Chien Berger Allemand Jaro      | marron      |
| 51  | Masine           | SETIAWAN  | OC          | Sofia        | Tortue de Terre                 | marron      |














----

| Volume | Ref      | Animal | OC  |
| ------ | -------- | ------ | --- |
| 1      | Gwen     |        |     |
| 1      | Eliott   |        |     |
| 1      | Sarah    |        |     |
| 1      | Natanael |        |     |
|        |          |        |     |
	- [ ] 
	- [ ] Erwan
	- [ ] Nolan
	- [ ] Melusine
	- [ ] Anna
	- [ ] Van
	- [ ] Jeanne
	- [ ] Jeff



J'ai terminé de lire ton dossier créatif est je l'ai trouvé génai
Ma phrase préfére : "le ton monte alors que certains en poussent d’autres." elle me fait beaucoup rire

T'es idées de voyage sont absolument magique

Mais j'adore, j'ai cette impression qu'à chaque paragraphe tu changes de personne opaoplPL

par j'ai l'idéee en

# 1 - Sommaire

# 2 - Rédaction


# 3 - Idées

Les Profils :
- garçon
- fille
- homme
- femme


- nerd
- brute

Les profils les plus intéressants :
- Marino
- Gustavo
- Cédric
- Galdrick
- Milo



Les dynamiques :



Les Sketeers

Les Queen

Les Kassos

Les BG des Iles

Le JustDance

Le Trouple

Middle

Les Noliens

Blendora

Les Mariners

SisterAct





# Les Sketeers
Arthur, Maxime
# Les Queen
Milo, Anna, Mia
# Les Kassos
- [ ] Tom, le calme
- [ ] Florian, le bg
- [ ] Diego, le pitre
- [ ] Baptiste, le saguin
# Les BG des Iles
- [ ] Cédric
- [ ] Gustavo
- [ ] Cédric
- [ ] Flavien
- [ ] Gianni
- [ ] Kélian
- [ ] Virgile

# Le JustDance
Schenaitta, Alyssia
# Le Trouple
 Pénélope
- [ ] Romane
- [ ] Layan
- [ ] Maxime
- [ ] Colette

# Middle
Galdric, Hugo, Méline, Rémi
# Les Noliens
Noah, Anaelle
# Blendora
Flavie, Erwan, Roberto
# Les Mariners
- [ ] Marino
- [ ] Erwan
- [ ] Nolan
- [ ] Léana
# SisterAct
- [ ] Melusine
- [ ] Anna
- [ ] Jeanne
- [ ] Jeff
- [ ] Jules
- [ ] Shanti




Arthur
Maxime
Milo
Anna
Mia
Matthieu
Nina
Lorenza





Personnages que j'aime bien :
- le chat Potté
- Senku
- Ben Ten
- Flash McQueen
Nerd
Geek


Short/pull


Le silence, on n'en parle pas assez
Une discussion agréable avec quelqu'un c'est un signe
Un silence agréable avec quelqu'un c'est une preuve

Ils sont venu sur terre pour me rendre agressifs
les gens qui sifflent

Les trop bavards

L'endroit le plus difficile à quitté c'est une conversation

t'as l'âge de faire des coloscopies








# Pense Bête
Projet - MOG
- objectif + date + thème
- objectif + thème
Exemple :
- event-12_2025-holidays_chereau
- event-12_2025-holidays_de_medina
- event-09_2025-trip_sa_riera_friends
- event-06_2025-trip_grece_malte_friends
- theme-face-natanael
- theme-friends-mariners
- theme-work-sushis
- theme-work-4cad


Tobby

Christobal Mason



Deux choses que je ne dirais jamais :
- c'est impossible 
- c'est trop cher

Style de danse
- shuffle
- hip-hop
- wesh

les types de tempos
Questions pertinentes :
- les cours
C'est quoi mes critères :
- reconnaissance ?
- environnement ?
- près requis ?


Tait-toi, une femme à déjà choisi
toi tu es à une phrase de la faire changer d'avis

T'es même pas bon en racisme



F G
M G
F N
M N

