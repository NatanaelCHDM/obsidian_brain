---
node_size:
---


```dataviewjs
const config = dv.page("StorytellerSuite/_Config/DataviewConfig");
const folders = config.mapsFolders;


// Récupère les pages des dossiers concernés
// et exclut les fichiers commençant par "Nexus"
const pages = dv.pages()
    .where(p =>
        !p.file.name.startsWith("_") &&
        folders.some(folder => p.file.path.startsWith(folder + "/"))
    );


// Regroupe les fichiers par nom
const grouped = new Map();

for (const p of pages) {
    const name = p.file.name;

    if (!grouped.has(name)) {
        grouped.set(name, []);
    }

    grouped.get(name).push(p);
}


// Trie alphabétiquement
const locations = [...grouped.entries()]
    .sort((a, b) => a[0].localeCompare(b[0]));


// Création du tableau
const table = document.createElement("table");

table.style.width = "100%";


// En-tête
const thead = table.createTHead();
const headerRow = thead.insertRow();

["Nom", "Lien", "Univers"].forEach(text => {
    const th = document.createElement("th");

    th.textContent = text;

    headerRow.appendChild(th);
});


// Corps du tableau
const tbody = table.createTBody();

for (const [name, pages] of locations) {

    // Maximum deux pages
    const rows = pages.slice(0, 2);

    rows.forEach((p, index) => {

        const row = tbody.insertRow();

        // Cellule NOM
        // Fusionnée si deux fichiers portent le même nom
        if (index === 0) {

            const nameCell = row.insertCell();

            nameCell.textContent = name;
            nameCell.style.verticalAlign = "middle";

            if (rows.length > 1) {
                nameCell.rowSpan = rows.length;
            }
        }


        // Cellule LIEN
        const linkCell = row.insertCell();

        const link = document.createElement("a");

        link.href = p.file.path;
        link.textContent = p.file.name;

        linkCell.appendChild(link);


        // Cellule UNIVERS
        const universCell = row.insertCell();

        const parts = p.file.path.split("/");
        const univers = parts[parts.length - 3];

        const universPath = `StorytellerSuite/Stories/${univers}`;

        const universLink = document.createElement("a");

        universLink.href = universPath;
        universLink.textContent = univers;

        universCell.appendChild(universLink);
    });
}


// Ajoute le tableau à Dataview
dv.container.appendChild(table);

```

[[Nexus Locations]]

---
# Files in Maps

- [[Acrossal]] *(13/10/2026 14:34:33)*
- [[Recif Damoa]] *(06/10/2026 16:56:44)*
- [[Norgheim]] *(06/10/2026 16:56:34)*
- [[Al-Dhikraal]] *(06/10/2026 16:56:15)*
- [[Mesumbujia]] *(06/10/2026 16:56:04)*
- [[Kappadokya]] *(06/10/2026 16:55:29)*
- [[Neokyto]] *(06/10/2026 16:55:22)*
- [[Panorama]] *(06/10/2026 16:55:14)*
- [[Observatoire de Galileo]] *(06/10/2026 16:55:08)*
- [[Golf de la Caldera]] *(06/10/2026 16:54:51)*
- [[Esmalto]] *(06/10/2026 16:54:43)*
- [[Capitol]] *(06/10/2026 16:54:36)*
- [[Galwoods]] *(06/10/2026 16:54:17)*
- [[Vishma Valley]] *(06/10/2026 16:54:10)*
- [[Vodakya]] *(06/10/2026 16:54:01)*
- [[Coeur de Dall]] *(06/10/2026 16:53:55)*
- [[Pyreneos]] *(06/10/2026 16:52:32)*

*This list contains 17 files and was last updated on 13/10/2026 14:35:48*




---


# Informations

| _id | ATLAS                   | CONTINENT         | GEOGRAPHIE            |                                                 Couleurs                                                 | Thème         | Inspi      | Géographie        | Valeur          |
| --- | ----------------------- | ----------------- | --------------------- | :------------------------------------------------------------------------------------------------------: | ------------- | ---------- | ----------------- | --------------- |
| 1   | ACROSSAL                | Amérique du Sud   | Fosse des Mariannes   |                               <span style="color:khaki;">**COLOR**</span>                                | Robotique     | Ironclads  | Abysse Challenger | Domination      |
| 2   | AL-DHIKRAAL             | Afrique           | Libie / Egypte        |       <span style="color:gold;">**COLOR**</span> - <span style="color:cadetblue;">**COLOR**</span>       | Egypte        | Pharus     | Maroc/Egypte      | Héritage        |
| 3   | CAPITOLE                | Amérique du Nord  | Etats-Unis d'Amérique |          <span style="color:red;">**COLOR**</span> - <span style="color:gray;">**COLOR**</span>          | Romains       | Emperiums  | USA               | Mérite          |
| 4   | COEUR de DALL           | Asie              | Souterrains Mogols    |                               <span style="color:orange;">**COLOR**</span>                               | Mongolie      | Hans       | Souterrains       | Discorde        |
| 5   | ESMALTO                 | Amérique du Sud   | Brésil                |      <span style="color:darkcyan;">**COLOR**</span> - <span style="color:sienna;">**COLOR**</span>       | Amazones      | Amazones   | Brésil            | Maîtrise        |
| 6   | GALWOODS                | Europe            | Forêts Britanniques   |        <span style="color:green;">**COLOR**</span> - <span style="color:sienna;">**COLOR**</span>        | Aborigènes    | Katumbas   | Foret UK          | Imprévisibilité |
| 7   | GOLF de la CALDERA      | Amérique Centrale | Golf du Mexique       |        <span style="color:green;">**COLOR**</span> - <span style="color:orange;">**COLOR**</span>        | Aztèque       | Moctexos   | Golf du Mexique   | Liberté         |
| 8   | KAPPADOKYA              | Océanie           | Australie             |       <span style="color:sienna;">**COLOR**</span> - <span style="color:maroon;">**COLOR**</span>        | Préhistoire   | Brakthos   | Autralie          | Transgression   |
| 9   | MESUMBUJIA              | Afrique           | Congo                 |         <span style="color:red;">**COLOR**</span> - <span style="color:yellow;">**COLOR**</span>         | Chine         | Sanguos    | Congo             | Equilibre       |
| 10  | NEOKYTO                 | Asie              | Japon                 |                             <span style="color:steelblue;">**COLOR**</span>                              | Japonais      | Yamanos    | Futur Japon       | Optimisation    |
| 11  | NORGHEIM                | Amérique du Nord  | Canada / Groenland    |      <span style="color:dodgerblue;">**COLOR**</span> - <span style="color:azure;">**COLOR**</span>      | Vikings       | Ragnarrs   | Cercle Polaire    | Némésis         |
| 12  | OBSERVATOIRE de GALILEO | Asie              | Lune / Himalaya       |        <span style="color:azure;">**COLOR**</span> - <span style="color:maroon;">**COLOR**</span>        | Arabe         | Arabis     | Lune/Himalaya     | Origine         |
| 13  | PANORAMA                |                   | Atmosphère            |                             <span style="color:orangered;">**COLOR**</span>                              | Russie        | Alexxars   | Atmosphère        | Immuabilité     |
| 14  | PYRENEOS                | Europe            | Espagne / France      | <span style="color:mediumvioletred;">**COLOR**</span> - <span style="color:sandybrown;">**COLOR**</span> | Mousquetaire  | Frelias    | Pyrénées          | Survie          |
| 15  | RECIF DAMOA             | Océanie           | Indonésie             |                             <span style="color:blueviolet;">**COLOR**</span>                             | Morts vivants | Bazaels    | Polynésie         | Obsession       |
| 16  | VISHMA VALLEY           | Asie              | Inde                  |      <span style="color:royalblue;">**COLOR**</span> - <span style="color:orange;">**COLOR**</span>      | Indien        | Chakrats   | Inde              | Progrès         |
| 17  | VODAKYA                 | Asie              | Russie                |     <span style="color:white;">**COLOR**</span> - <span style="color:saddlebrown;">**COLOR**</span>      | Paladins      | Arthurions | Russie            | Honneur         |

---

# Analogie
