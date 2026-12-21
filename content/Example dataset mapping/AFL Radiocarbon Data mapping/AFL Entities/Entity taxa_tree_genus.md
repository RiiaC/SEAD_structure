---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa_tree_genus.md
created: 2026-07-24T09:34:08.039Z
modified: 2026-12-18T15:17:46.465Z
published: 2026-12-18T15:17:46.465Z
Entity_Name: taxa_tree_genus
Type: Fixed Values
Public_ID: "[[genus_id]]"
columns:
  - "[[genus_name]]"
status:
---

Since this is fixed values, I just created this column:

| New Column Name | Source Column |
| --------------- | ------------- |
| genus\_name      | Pagophilus    |

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Genus-level taxonomy node referenced by taxa and taxon synonyms.
> **Target table:** `tbl_taxa_tree_genera`
> Required columns: No required columns.
> Required links
>
> - Target: taxa\_tree\_family
>   Conditional: Required only if final reconciliation selects one or more rows from `taxa_tree_genus` for insertion.

![[images/Entity taxa_tree_master schema.png]]
