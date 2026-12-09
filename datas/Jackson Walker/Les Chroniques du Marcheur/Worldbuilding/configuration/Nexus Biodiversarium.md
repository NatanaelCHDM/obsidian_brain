---
node_size:
---

```dataviewjs
const config = dv.page("StorytellerSuite/_Config/DataviewConfig");
const folders = config.charactersFolders;


const characters = dv.pages()
    .where(p =>
        !p.file.name.startsWith("_") &&
        folders.some(folder => p.file.path.startsWith(folder + "/"))
    )
    .sort(p => p.file.name, "asc");

dv.table(
    ["Lien", "Nom", "Univers"],
    characters.map(p => {
        const parts = p.file.path.split("/");
        const univers = parts[parts.length - 3];

        return [
            p.name,
            p.file.link,
            dv.fileLink(`StorytellerSuite/Stories/${univers}`)
        ];
    })
);

```


---




| Embranchement |          | Description     |
| ------------- | -------- | --------------- |
| animalia      | Scarosse | voiture vivante |
|               |          | dragon          |
|               |          | thunderbird     |
|               |          |                 |
