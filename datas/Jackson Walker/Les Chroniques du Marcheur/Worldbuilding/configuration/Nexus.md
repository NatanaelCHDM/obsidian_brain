


[[Nexus Atlas]]
[[Nexus Almanach]]
[[Nexus Biodiversarium]]
[[Nexus Chronicles]]
[[Nexus Codex]]
[[Nexus Continuum]]


---

```dataviewjs
const folders = [
    "StorytellerSuite/Stories/000 - Walkerra/Locations",
    "StorytellerSuite/Stories/001 - Undergrounds/Locations"
];


// Récupère les pages des dossiers concernés
// et exclut les fichiers commençant par "Nexus"
const pages = dv.pages()
.where(p =>
!p.file.name.startsWith("Nexus") &&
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
table.style.borderCollapse = "collapse";
table.style.border = "1px solid green";

// En-tête
const thead = table.createTHead();
const headerRow = thead.insertRow();

["Nom", "Lien", "Univers"].forEach(text => {
const th = document.createElement("th");

th.textContent = text;
th.style.border = "1px solid green";
th.style.padding = "6px";
th.style.textAlign = "left";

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
        nameCell.style.border = "1px solid green";
        nameCell.style.padding = "6px";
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

    linkCell.style.border = "1px solid green";
    linkCell.style.padding = "6px";

    // Cellule UNIVERS
    const universCell = row.insertCell();

    const parts = p.file.path.split("/");
    const univers = parts[parts.length - 3];

    const universPath = `StorytellerSuite/Stories/${univers}`;

    const universLink = document.createElement("a");

    universLink.href = universPath;
    universLink.textContent = univers;

    universCell.appendChild(universLink);

    universCell.style.border = "1px solid green";
    universCell.style.padding = "6px";
});

}

// Ajoute le tableau à Dataview
dv.container.appendChild(table);
```