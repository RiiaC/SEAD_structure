---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity project.md
created: 2026-12-17T12:28:43.901Z
modified: 2026-12-17T12:32:53.899Z
published: 2026-12-17T12:32:53.899Z
Entity_Name: project
Type: Fixed Values
Source_entity:
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_projects]]"
status:
---

> [!info] somehow, this is required over and above submission and dataset, even thought it may be a one-to-one relationship between any two of these

> [!abstract]  Target model requirements
> **Role:** lookup
> **Description:** Project-level metadata referenced by datasets and site collections.
> **Target table:** `tbl_projects`
> Required columns
>
> - `project_name`
>
> Required links: No required links.

# YAML as of 2026-12-17

````
.
```
````
