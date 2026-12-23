---
charactersFolders:
  - datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/ALMANACH/atelier ALMANACH
---



# Sommaire


```dataviewjs
const config = dv.page("datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/ALMANACH/walker chronicles - almanach");
const folders = config.charactersFolders;


const characters = dv.pages()
    .where(p =>
        !p.file.name.startsWith("_") &&
        folders.some(folder => p.file.path.startsWith(folder + "/"))
    )
    .sort(p => p.file.name, "asc");

dv.table(
    ["Lien", "Statut", "Chronique", "Atlas"],
    characters.map(p => {
        const parts = p.file.path.split("/");
        const univers = parts[parts.length - 3];

        return [
            p.file.link,
            p.statut,
            p.chronicle,
            p.atlas,
        ];
    })
);


```





# Files in atelier ALMANACH

- [[Narkiss]] *(23/12/2026 15:33:30)*
- [[Mosaic]] *(23/12/2026 15:32:26)*
- [[Klave]] *(23/12/2026 15:31:34)*
- [[Brumeris]] *(23/12/2026 15:31:05)*
- [[Driego]] *(23/12/2026 15:29:31)*
- [[Effrea Hellsing]] *(23/12/2026 15:29:26)*
- [[Estefano]] *(23/12/2026 15:29:16)*
- [[Don Valmarone]] *(23/12/2026 15:22:07)*
- [[Sweet Wallace]] *(23/12/2026 15:19:50)*
- [[Wolfgang]] *(23/12/2026 15:10:14)*
- [[Firewatch]] *(23/12/2026 15:06:51)*
- [[Raijin-man]] *(23/12/2026 15:06:14)*
- [[Overdrive]] *(23/12/2026 15:04:56)*
- [[Apollinaire]] *(23/12/2026 15:04:05)*
- [[Adonis]] *(23/12/2026 15:03:45)*
- [[Le Mans]] *(23/12/2026 14:49:01)*
- [[Loutres Lunaires]] *(23/12/2026 14:48:47)*
- [[Yellowstone]] *(23/12/2026 14:48:34)*
- [[Matthieu]] *(23/12/2026 14:44:17)*
- [[Laila]] *(23/12/2026 14:44:04)*
- [[Kaleb]] *(23/12/2026 14:43:59)*
- [[Geff]] *(23/12/2026 14:43:54)*
- [[Jackson]] *(23/12/2026 14:43:45)*
- [[Yggdragore]] *(23/12/2026 14:43:21)*
- [[Valinia]] *(23/12/2026 14:43:14)*
- [[Simut]] *(23/12/2026 14:43:09)*
- [[Reif Eisenblum]] *(23/12/2026 14:43:06)*
- [[Lithia]] *(23/12/2026 14:42:54)*
- [[Ferroa]] *(23/12/2026 14:42:36)*
- [[Dragovert]] *(23/12/2026 14:42:33)*
- [[Crocmeucieu]] *(23/12/2026 14:42:27)*
- [[Belairo]] *(23/12/2026 14:42:24)*
- [[Arlo Kyna]] *(23/12/2026 14:42:21)*

*This list contains 33 files and was last updated on 23/12/2026 15:35:08*



## Autres ressources 

- [[sommaires ALMANACH]]
- [[construction ALMANACH]]

---
---
---

Idées :



Mahito
Esprit maudit de classe S né de la haine et de la peur les plus profondes de l'humanité, Mahito perçoit la vie comme une simple argile malléable. Il touche une âme et la remodèle à sa guise : les corps se tordent, les esprits se déforment, les identités s'effacent. Ses yeux brûlent de l'arrogance de celui qui se croit l'avenir inéluctable. Là où d'autres se battent pour protéger la vie, lui lutte pour la détruire. Il ne cherche pas l'équilibre, mais l'anéantissement.

Steven Universe
Il a grandi en pensant que la gentillesse était son seul pouvoir. Il s'est avéré que c'était l'arme la plus puissante de l'univers.
Son bouclier est l'espoir. Sa voix est la miséricorde. Sa force est le courage de pardonner l'impardonnable.

Sonic The Blue Blur
Autrefois simple coureur de rue à la vitesse inouïe, Sonic est devenu une force dépassant tout ce que le monde pouvait réguler. Son corps s'est adapté grâce à une amélioration cinétique expérimentale, transformant son élan en puissance pure. Chaque pas le charge en énergie ; chaque mouvement courbe l'air et le temps juste assez pour le rendre insaisissable.
Arrogant, téméraire et d'une loyauté farouche, Sonic vit pour le mouvement. Rester immobile lui donne une sensation d'étouffement. Il protège les autres par instinct, sans jamais hésiter ni regarder en arrière une fois qu'il s'est élancé.

Kai
Impulsif, loyal, inarrêtable. Il n'obéit pas aux ordres ; il suit son instinct. Chaque flamme qu'il manie brûle pour sa famille, pour son héritage, pour ce qui mérite d'être protégé.
Il n'est pas le feu, il est la raison pour laquelle il se propage.

Kevin Levin
Il peut se transformer en n'importe quoi, sauf en celui qu'il était autrefois. Acier, pierre, plasma, douleur : il a tout incarné. Chaque combat le rend un peu moins humain, mais plus inarrêtable encore.
Il est l'arme qui a survécu à ses propres éclats.



**Pr Maro**  
Son corps est né d'une fracture entre les mondes, mais son esprit s'efface un peu plus chaque jour. Imprévisible, éloquente et insaisissable, elle enseigne les mots comme d'autres enseignent les armes.

Elle n'est pas le monstre que l'on doit condamner, elle est le professeur que personne n'oubliera.





















- [x] Sweet Wallace - Sieg (Attaque des Titans)
- [x] Pr Maro - Koro Sensei (Assassination Classroom)
- [x] Adonis - Dr Smith (Lost in Space)
- [x] Apollinaire - Winston (Overwatch)
- [ ] Don Valmarone - Davy Johnes (Pirates des Caraïbes)
Capitaine Haddock
- [x] Wolfgang - King Kong (King Kong)
- [ ] Mosaic - Muzan (Demon Slayer)
- [x] Overdrive - Iron Man (MCU)
- [x] Firewatch - Captaine América (MCU)
- [x] Raijin-man - Thor (MCU)
- [ ] Aruna 14
- [ ] Reif Eisenblum
- [ ] Quote - Gojo


- [ ] Senora Amazonia - mr fantastique (4 Fantastiques)
- [ ] Miss Quimera - the thing (4 Fantastiques)
- [ ] BridgeTowers - la torche humaine (4 Fantastiques)
- [ ] Allscorch - miss invisible (4 Fantastiques)
- [ ] Pacifica - Mauga (Overwatch)









Don Valmarone
Trahi, vengeur, éternel. Il a enfermé son cœur pour survivre à la douleur, mais chaque vengeance l'enfonce davantage dans la malédiction qu'il voulait fuir. Il ne cherche pas la destruction, seulement le silence après des siècles de souffrance.

Il n'est pas le capitaine qui règne sur les morts, il est celui qui a condamné son âme pour trouver la paix.


Senora Amazonia
Son esprit ne construit pas seulement des théories, il donne naissance à la matière. Sa peau devient une toile infinie où chaque idée peut prendre forme : une arme, un outil, une invention capable de résoudre l'impossible. Là où les autres voient des limites, elle voit des matériaux encore inconnus.

Elle ne crée pas pour prouver qu'elle est la plus intelligente, elle crée parce qu'elle refuse d'accepter qu'une solution n'existe pas.

Miss Quimera
La colère, la peur, la tristesse : chez elle, aucune émotion ne disparaît vraiment. Elles réveillent des créatures anciennes, des monstres de légendes qui incarnent tout ce qu'elle tente de retenir. Chaque transformation lui donne une puissance mythique, mais l'éloigne un peu plus de la femme qu'elle était.

Elle n'est pas la bête qui sommeille en elle, elle est la femme qui doit chaque jour convaincre ses monstres de dormir.

BridgeTowers
Il n'a jamais voulu être simplement un héros. Il voulait être celui dont on se souvient. Accompagné de deux symbiotes capables de devenir n'importe quelle forme, il transforme chaque combat en spectacle et chaque victoire en déclaration.

Sa plus grande force n'est pas de pouvoir tout devenir, c'est de croire qu'il doit toujours être quelqu'un d'exceptionnel.

Il n'est pas la flamme qui brûle le plus fort, il est celle que personne ne peut ignorer.

Allscorch


Saisie de temps : pointer ça sur other activities
Projet interne
Saisi de temps : "projet LM : #numéro du ticket"












| _id | _ca | Nom                   | Chronique | Atlas          | Codex  | Link                                            |
| --- | --- | --------------------- | --------- | -------------- | ------ | ----------------------------------------------- |
| 1   | 1   | 4 Rue du Meet         |           | _- Walkerra -_ |        |                                                 |
| 2   | 1   | Addibal               |           | AL DIKHRAAL    | Homeen |                                                 |
| 3   | 1   | Adonis                |           | AL DIKHRAAL    | Homeen | [link](Adonis.md)                 |
| 4   | 1   | Aisha                 |           | GALWOODS       | Homeen |                                                 |
| 5   | 1   | Alvaro                |           | VISHMA VALLEY  | Homeen |                                                 |
| 6   | 1   | Apollinaire           |           | DJAORI         |        | [link](Apollinaire.md)            |
| 7   | 1   | Archibald             |           | VODAKYA        |        |                                                 |
| 8   | 1   | Arlo Kyna             |           | ACROSSAL       |        | [link](Arlo%20Kyna.md)              |
| 9   | 1   | Aruna 14              |           | KAPPADOKIA     | Homeen |                                                 |
| 10  | 2   | Barkshot              | V.017     | _- Walkerra -_ |        |                                                 |
| 11  | 1   | Beloriane             |           | GALILEO        |        |                                                 |
| 12  | 1   | Bergamote             |           | PANORAMA       |        |                                                 |
| 13  | 1   | Blitzfueur            |           | NORGHEIM       | Homeen |                                                 |
| 14  | 2   | Bounty Spyke          | V.017     | VODAKYA        |        |                                                 |
| 15  | 2   | Brigada               | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 16  | 1   | Brooklyn              |           | VISHMA VALLEY  | Homeen |                                                 |
| 17  | 1   | Brumeris              |           | _- Walkerra -_ |        |                                                 |
| 18  | 2   | Bullhysteria          | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 19  | 1   | Calliopée             |           | AL DIKHRAAL    | Homeen |                                                 |
| 20  | 1   | Carone 14             |           | KAPPADOKIA     | Homeen |                                                 |
| 21  | 2   | Cassowary             | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 22  | 2   | Comandora Thornfield  |           | _- Walkerra -_ | Homeen |                                                 |
| 23  | 2   | Contortio             | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 24  | 1   | Crocmeucieu           |           | AL DIKHRAAL    |        |                                                 |
| 25  | 2   | Cuty Sweetheart       | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 26  | 1   | Danvers               |           | DJAORI         | Homeen |                                                 |
| 27  | 1   | Darwisha              |           | GALWOODS       | Homeen |                                                 |
| 28  | 1   | Dévot                 |           | VISHMA VALLEY  |        |                                                 |
| 29  | 1   | Don Valmarone         |           | CALDERA        |        |                                                 |
| 29  | 1   | Driego                |           | RECIF DAMOA    | Homeen |                                                 |
| 30  | 1   | Dunk'han et luhmos    |           | _- Walkerra -_ |        |                                                 |
| 31  | 1   | Effrea Hellsing       |           | VODAKYA        | Homeen |                                                 |
| 32  | 1   | Ekkinox               |           | NEOKYTO        | Homeen |                                                 |
| 33  | 2   | El Cargol             | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 34  | 1   | Eraflis               |           | COEUR DE DALL  |        |                                                 |
| 35  | 1   | Eta Eridani           |           | GALILEO        |        |                                                 |
| 36  | 2   | Finnigan              | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 37  | 1   | Firewatch             | V.017     | VODAKYA        | Homeen |                                                 |
| 38  | 2   | Fury Feline           | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 39  | 2   | Gibraltar             | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 40  | 2   | Godsname              | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 41  | 2   | Gravedigger           | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 42  | 1   | Jackson               | V.000     | PYRENEOS       | Homeen | [link](Jackson.md)                |
| 43  | 1   | Klave                 |           | RECIF DAMOA    | Homeen |                                                 |
| 44  | 1   | Kredo                 |           | ACROSSAL       |        |                                                 |
| 45  | 1   | Loliluciole           |           | VISHMA VALLEY  | Homeen |                                                 |
| 46  | 1   | Luther                |           | CALDERA        | Homeen |                                                 |
| 47  | 1   | Minoru                |           | _- Walkerra -_ |        |                                                 |
| 48  | 1   | Mosaïc                |           | _- Walkerra -_ |        |                                                 |
| 49  | 1   | Mr Market             |           | ESMALTO        | Homeen |                                                 |
| 50  | 1   | Nar Kiss              |           | _- Walkerra -_ | Homeen |                                                 |
| 51  | 1   | Obol One              |           | _- Walkerra -_ |        |                                                 |
| 52  | 1   | Odreus                |           | ACROSSAL       |        |                                                 |
| 53  | 1   | Oedipson              |           | VISHMA VALLEY  | Homeen |                                                 |
| 54  | 2   | One Armory            | V.017     | _- Walkerra -_ |        |                                                 |
| 55  | 1   | Overdrive             | V.017     | VODAKYA        | Homeen |                                                 |
| 56  | 1   | Photon Etherson       |           | NEOKYTO        | Homeen |                                                 |
| 57  | 1   | Pietro                |           | AL DIKHRAAL    | Homeen |                                                 |
| 58  | 1   | Pr Mora               |           | ACROSSAL       |        |                                                 |
| 59  | 2   | Prymero               | V.017     | _- Walkerra -_ |        |                                                 |
| 60  | 1   | Quote                 |           | ACROSSAL       | Homeen |                                                 |
| 61  | 1   | Raijin-Man            | V.017     | VODAKYA        | Homeen |                                                 |
| 62  | 1   | Reif Eisenblum        |           | VODAKYA        | Homeen | [link](Reif%20Eisenblum.md)         |
| 63  | 1   | Rinaldi               |           | _- Walkerra -_ | Homeen |                                                 |
| 64  | 1   | Rosewell              |           | CALDERA        | Homeen |                                                 |
| 65  | 1   | Sirius C              |           | GALILEO        |        |                                                 |
| 66  | 2   | Skybreaker            | V.017     | _- Walkerra -_ | Homeen |                                                 |
| 67  | 1   | Sweet Wallace         |           | VODAKYA        | Homeen |                                                 |
| 68  | 1   | Talon                 |           | VISHMA VALLEY  | Homeen |                                                 |
| 69  | 1   | Tassanee              |           | CAPITOL        | Homeen |                                                 |
| 70  | 1   | Unagi                 |           | DJAORI         | Homeen |                                                 |
| 71  | 1   | Verdier               |           | _- Walkerra -_ | Homeen |                                                 |
| 72  | 1   | Ward                  |           | CAPITOL        | Homeen |                                                 |
| 73  | 1   | Willow                |           | GALWOODS       |        |                                                 |
| 74  | 1   | Yellowstone           |           | ESMALTO        | Homeen |                                                 |
| 75  | 1   | Zyme                  |           | _- Walkerra -_ |        |                                                 |
| 76  | 1   | Ace, Scotty, Marshall |           | GALILEO        |        | [link](Loutres%20Lunaires.md) |
| 77  | 2   | Sr Belairo            |           | ESMALTO        | Homeen | [link](Belairo.md)             |
| 78  | 2   | Frett Paxton          |           | CAPITOL        | Homeen |                                                 |
| 79  | 2   | Adaylan Kutrapali     |           | VISHMA VALLEY  | Homeen |                                                 |






