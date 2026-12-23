---
node_size:
---



```dataviewjs
const config = dv.page("datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/ALMANACH/walker chronicles - almanach");
const folders = config.charactersFolders;


const characters = dv.pages()
    .where(p =>
        !p.file.name.startsWith("_") &&
        p.codex === "animalia" &&
        folders.some(folder => p.file.path.startsWith(folder + "/"))
    )
    .sort(p => p.file.name, "asc");

dv.table(
    ["Lien", "Biodiversarium", "Chronique", "Atlas"],
    characters.map(p => {
        const parts = p.file.path.split("/");
        const univers = parts[parts.length - 3];

        return [
            p.file.link,
            p.biodiversarium,
            p.chronicle,
            p.atlas,
        ];
    })
);


```





