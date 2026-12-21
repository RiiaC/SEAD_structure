---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity value_type.md
created: 2026-12-17T11:22:14.387Z
modified: 2026-12-17T11:27:08.296Z
published: 2026-12-17T11:27:08.296Z
Entity_Name:
Type:
Source_entity:
Public_ID:
columns:
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_value_types]]"
status:
---

> [!info] Used to clarify the type of data recorded in the [[I. R(t)]] and [[J. ±]] columns, as the base geochronology table doesn't include this sort of information. These columns are in years, as intergers, so they are [[value_type_id]] = 5.

> [!abstract] Target model requirements
> Role: classifier
> Description: Value-type definition describing the base storage shape and optional unit for analytical values.
> Target table: tbl\_value\_types
> Required columns
>
> - base\_type
> - description
> - name
>
> Required links: No required links

# YAML as of 2026-12-17

````
.
```
````
