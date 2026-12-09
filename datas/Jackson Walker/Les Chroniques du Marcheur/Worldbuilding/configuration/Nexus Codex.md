---
node_size:
---

```dataviewjs
const config = dv.page("StorytellerSuite/_Config/DataviewConfig");
const folders = config.culturesFolders;
const characters = dv.pages()
    .where(p =>
        !p.file.name.startsWith("_") &&
        folders.some(folder => p.file.path.startsWith(folder + "/"))
    )
    .sort(p => p.file.name, "asc");

dv.table(
    ["Lien", "Nom", "Embranchement", "Univers"],
    characters.map(p => {
        const parts = p.file.path.split("/");
        const univers = parts[parts.length - 3];

        return [
            p.file.link,
            p.file.name,
            p.embranchement ?? "—",
            dv.fileLink(`StorytellerSuite/Stories/${univers}`)
        ];
    })
);
```


---

# Files in Cultures

- [[Lopingian]] *(08/10/2026 17:00:03)*
- [[Guadalupian]] *(08/10/2026 16:58:08)*
- [[Homeen quaternaire]] *(08/10/2026 16:57:48)*
- [[Cisuralien]] *(08/10/2026 16:57:23)*
- [[Baleogène]] *(08/10/2026 16:56:56)*
- [[Precombrion]] *(08/10/2026 16:53:33)*
- [[Burdigalien]] *(08/10/2026 16:53:14)*
- [[Homeen diolithique]] *(08/10/2026 16:52:44)*
- [[Pleistossene]] *(08/10/2026 16:33:58)*
- [[Gazelian]] *(08/10/2026 16:32:25)*
- [[Rupelien]] *(07/10/2026 14:23:02)*
- [[Ordovicien]] *(07/10/2026 14:18:30)*

*This list contains 12 files and was last updated on 13/10/2026 10:39:24*







---


| Codex                 | Base                      | Alias                |
| --------------------- | ------------------------- | -------------------- |
| Cisuralien            | Etre Mammiliforme         | Sirène               |
| Homéen Quaternaire    | Etre Mammiliforme         | Humain               |
| Guadalupian           | Etre Mammiliforme         | Goule                |
| Ordovicien            | Etre Mammiliforme         | Ogre                 |
| Gazelian              | Etre Mammiliforme         | Gobelin              |
| Rupelien              | Etre Sauromorphe          | Reptilien            |
| Pleistossene          | Etre Geolithique          | Troll                |
| Homéen Diolithique    | Etre Geolithique          | Dieux                |
| Baleogène             | Etre Geolithique          | Couleurs             |
| Burdigalien           | Etre Artycloide           | Insectes             |
| Precombrien           | Etre Artycloide           | Envahisseurs         |
| Lopingian             | Etre Chlorien Terreauzoid | Leprechaun           |
| Berriasian            | Etre Chlorien Terreauzoid | Le Peuple de l'arbre |
| Scyllurien            | Etre Méllozoide           | Poulpes              |
| Lévonien              | Etre Méllozoide           | Lego                 |
| Archéen d’Astrainower | Etre Radiamorphe          | Etoile               |
| Frasnien              | Etre Radiamorphe          | Farfadets            |
| Otrion                | Etre Miocène              | Super-vilains        |
