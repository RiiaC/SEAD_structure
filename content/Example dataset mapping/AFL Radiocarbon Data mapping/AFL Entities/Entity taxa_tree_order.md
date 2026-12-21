---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa_tree_order.md
created: 2026-12-15T11:06:56.495Z
modified: 2026-12-15T11:09:14.889Z
published: 2026-12-15T11:09:14.889Z
Entity_Name: taxa_tree_order
Type: Fixed Values
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_taxa_tree_orders]]"
status:
---

> [!info]

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Order-level taxonomy node above family in the SEAD taxonomy hierarchy.
> **Target table:** `tbl_taxa_tree_orders`
> Required columns: No required columns.
> Required links
>
> - Target: record\_type (not in project)
>   Conditional: Required only if final reconciliation selects one or more rows from `taxa_tree_order` for insertion.

# YAML as of 2026-12-15

````
.
```
````
