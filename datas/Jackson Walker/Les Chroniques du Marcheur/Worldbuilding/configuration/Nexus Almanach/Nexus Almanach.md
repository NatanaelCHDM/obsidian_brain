---
node_size:
---



```dataviewjs
```



```dataviewjs

const characters = dv.pages('"StorytellerSuite/Stories/Les Chroniques du Marcheur/Characters"')
    .where(p => !p.file.name.startsWith("_Characters"))
    .sort(p => p.file.name, "asc");

dv.table(
    ["ID", "Personnage", "Affiliation", "Statut", "Lien"],
    characters.map((p, index) => [
        index + 1,
        p.name,
        p.affiliation ?? "//",
        p.status ?? "//",
        p.file.link
    ])
);

```



---

[[Nexus Almanach Etudiant]]

[[Nexus Almanach Animalia]]

C:\Users\nchereaudemedina\OneDrive - 4CAD SOLUTIONS OUEST\Bureau\freemaker\test_2\StorytellerSuite\Stories\Les Chroniques du Marcheur\Characters



---


# Files in Characters

- [[Overdrive]] *(13/10/2026 09:42:47)*
- [[Korianne Exupery]] *(09/10/2026 13:27:42)*
- [[Ferros]] *(08/10/2026 16:43:10)*
- [[Simut]] *(08/10/2026 16:42:53)*
- [[Valinia]] *(08/10/2026 16:42:07)*
- [[Crocmeucieu]] *(08/10/2026 11:08:46)*
- [[Le Mans]] *(08/10/2026 11:08:25)*
- [[Yggdragore]] *(08/10/2026 10:37:49)*
- [[Don Valmarone]] *(08/10/2026 10:37:34)*
- [[Loutres Lunaires]] *(08/10/2026 10:36:48)*
- [[Sr Belairo]] *(08/10/2026 10:26:50)*
- [[Arlo Kyna]] *(08/10/2026 10:24:35)*
- [[datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/Adonis]] *(08/10/2026 10:17:49)*
- [[Dagobert]] *(07/10/2026 14:24:00)*
- [[Reif Eisenblum]] *(07/10/2026 14:20:49)*
- [[Kaleb]] *(07/10/2026 12:15:38)*
- [[Matthieu]] *(07/10/2026 12:13:04)*
- [[Laila]] *(07/10/2026 12:12:47)*
- [[Jacob]] *(07/10/2026 12:12:13)*
- [[datas/Jackson Walker/Les Chroniques du Marcheur/Worldbuilding/Jackson]] *(07/10/2026 12:12:04)*
- [[Apollinaire]] *(07/10/2026 12:10:10)*

*This list contains 21 files and was last updated on 13/10/2026 14:03:31*