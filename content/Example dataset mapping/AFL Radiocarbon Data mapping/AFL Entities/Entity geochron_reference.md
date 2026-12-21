---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity geochron_reference.md
created: 2026-12-15T16:43:15.155Z
modified: 2026-12-15T16:54:02.888Z
published: 2026-12-15T16:54:02.888Z
Entity_Name: geochron_reference
Type: Data (Derived)
Source_entity:
Public_ID: "[[geochron_ref_id]]"
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_geochron_refs]]"
status:
---

> [!info]

> [!abstract]  Target model requirements
> **Role:** bridge
> **Description:** Citation associated with a geochronology record.
> **Target table:** `tbl_geochron_refs`
> Required columns
>
> - `biblio_id`
> - `geochron_id`
>
>   Required links
> - Target: citation (not in project)
>   Conditional: Required only if final reconciliation selects one or more rows from `geochron_reference` for insertion.
> - Target: geochronology
>   Conditional: Required only if final reconciliation selects one or more rows from `geochron_reference` for insertion.

# YAML as of 2026-12-15

```
.
```
