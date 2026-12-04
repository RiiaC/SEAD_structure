---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity activity_type.md
created: 2026-12-04T07:43:10.891Z
modified: 2026-12-04T07:46:56.905Z
published: 2026-12-04T07:46:56.905Z
Entity_Name: activity_type
Type:
Source_entity:
Public_ID: "[[activity_type_id]]"
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_activity_types]]"
status:
---

- [ ] I don't think that there are any "biological activites recorded for taxa" in the Strucke data. Why is this entity in the target model?

> [!info] Target model requirements
> Role: classifier
> **Description**: Controlled vocabulary describing biological activities recorded for taxa.
>
> **Target table**: tbl\_activity\_types
>
> **Required columns**
> No required columns.
>
> **Required links**
> No required links.

# YAML as of 2026-12-04

````
.
```
````
