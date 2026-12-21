---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa_tree_family.md
created: 2026-12-15T11:11:11.167Z
modified: 2026-12-15T11:13:45.251Z
published: 2026-12-15T11:13:45.251Z
Entity_Name: taxa_tree_family
Type:
Source_entity:
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_taxa_tree_families]]"
status:
---

> [!info]

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Family-level taxonomy node referenced by genera and taxon synonyms.
> **Target table:** `tbl_taxa_tree_families`
> Required columns
>
> - `order_id`
>   Required links
> - Target: taxa\_tree\_order
>   Conditional: Required only if final reconciliation selects one or more rows from `taxa_tree_family` for insertion.

# YAML as of 2026-12-15

````
.
```
````
