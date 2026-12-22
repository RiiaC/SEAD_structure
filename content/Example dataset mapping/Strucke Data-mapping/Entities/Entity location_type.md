---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity location_type.md
created: 2026-12-22T14:10:25.230Z
modified: 2026-12-22T14:17:37.456Z
published: 2026-12-22T14:17:37.456Z
Entity_Name: location_type
Type: Fixed Values
Public_ID: "[[location_type_id]]"
columns:
  - "[[location_type]]"
SEAD_table: "[[tbl_location_types]]"
status: complete
---

> [!info] This dataset has landskap, socken, and country informaiton

> [!abstract] Target model requirements
> Role: classifier
> Description: Controlled vocabulary for location classification.
> Target table: tbl\_location\_types
> Required columns
>
> - location\_type
>   Required links: No required links.

# YAML as of 2026-12-22

````
name: location_type
type: fixed
system_id: system_id
keys:
  - location_type
columns:
  - location_type
public_id: location_type_id
values:
  - - 1
    - null
    - landskap
  - - 2
    - null
    - socken
```
````
