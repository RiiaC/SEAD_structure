---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity value_class.md
created: 2026-12-17T06:31:23.596Z
modified: 2026-12-17T11:22:14.446Z
published: 2026-12-17T11:22:14.446Z
Entity_Name:
Type:
Source_entity:
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_value_classes]]"
status:
---

> [!info] Used to clarify the type of data recorded in the [[I. R(t)]] and [[J. ±]] columns, as the base geochronology table doesn't include this sort of information

> [!abstract] Target model requirements
> Role: classifier
> Description: Analytical value class describing a data column or measurement family.
> Target table: tbl\_value\_classes
> Required columns
>
> - description
> - method\_id
> - name
> - value\_type\_id
>   Required links
> - Target: method
> - Target: value\_type

# YAML as of 2026-12-17

````
.
```
````
