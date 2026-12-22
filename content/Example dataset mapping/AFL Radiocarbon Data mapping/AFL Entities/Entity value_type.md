---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity value_type.md
created: 2026-12-17T11:22:14.387Z
modified: 2026-12-21T13:56:47.923Z
published: 2026-12-21T13:56:47.923Z
Entity_Name: value_type
Type: Fixed Values
Public_ID: value_type_id
columns:
  - "[[base_type]]"
  - "[[description]]"
  - "[[name]]"
SEAD_table: "[[tbl_value_types]]"
status: complete
---

> [!info] Used to clarify the type of data recorded in the [[I. R(t)]] and [[J. ±]] columns
> These are new types.
>
> | [[name]]   | [[description]]                                                                                                                                                    | [[base_type]] |
> | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- |
> | R(t)       | Marine reservoir age. Difference between the apparent radiocarbon age of marine material and contemporaneous terrestrial material, expressed in radiocarbon years. | interger  |
> | R(t) error | Reported uncertainty associated with the marine reservoir age, expressed in radiocarbon years.                                                                     | interger  |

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

# YAML as of 2026-12-21

````
name: value_type
type: fixed
system_id: system_id
keys: []
columns:
  - base_type
  - description
  - name
public_id: value_type_id
values:
  - - 1
    - null
    - integer
    - Marine reservoir age. Difference between the apparent radiocarbon age of marine material and contemporaneous terrestrial material, expressed in radiocarbon years.
    - R(t)
  - - 2
    - null
    - interger
    - Reported uncertainty associated with the marine reservoir age, expressed in radiocarbon years.
    - R(t) error

```
````
