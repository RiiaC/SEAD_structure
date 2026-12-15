---
publish: true
permalink: /Example dataset mapping/Untitled.md
created: 2026-12-15T08:58:23.794Z
modified: 2026-12-15T09:04:17.484Z
published: 2026-12-15T09:04:17.484Z
Entity_Name:
Type:
Source_entity:
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table:
status:
---

> [!info]

> [!abstract] Target model requirements
> **Role**: bridge
> **Description**: Seasonal activity for a taxon at a location.
> **Target table**: tbl\_taxa\_seasonality
> **Required columns**
>
> - activity\_type\_id
> - location\_id
> - taxon\_id
>   **Required links**
> - Target: activity\_type
>   Conditional Required only if final reconciliation selects one or more rows from taxa\_seasonality for insertion.
> - Target: location
>   Conditional Required only if final reconciliation selects one or more rows from taxa\_seasonality for insertion.
> - Target: taxa (not in project)
>   Conditional Required only if final reconciliation selects one or more rows from taxa\_seasonality for insertion.

# YAML as of 2026-12-15

````
.
```
````
