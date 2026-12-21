---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa_tree_author.md
created: 2026-12-15T09:04:17.446Z
modified: 2026-12-15T11:01:47.352Z
published: 2026-12-15T11:01:47.352Z
Entity_Name: taxa_tree_author
Type: Fixed Values
Source_entity:
Public_ID: "[[author_id]]"
columns:
  - "[[author_id]]"
  - "[[author_name]]"
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table:
status:
---

> [!info] this one exists only because it is obligatory to record the name of the author that described a taxa
> I consulted with Victoria on 2026-12-15, and we are going to go with the author Erxleben.

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Author or authority credited for a taxon name.
> **Target table:** `tbl_taxa_tree_authors`
> Required columns: No required columns.
> Required links: No required links.

![[images/taxa tree author schema.png|500]]

# YAML as of 2026-12-15

```
.
```

.

```
```
