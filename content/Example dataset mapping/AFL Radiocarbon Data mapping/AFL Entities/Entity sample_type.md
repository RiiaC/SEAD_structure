---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity sample_type.md
created: 2026-12-18T14:48:13.940Z
modified: 2026-12-18T15:17:25.837Z
published: 2026-12-18T15:17:25.837Z
Entity_Name: sample_type
Type: Fixed Values
Public_ID: sample_type_id
columns:
  - "[[description]]"
  - "[[type_name]]"
SEAD_table: "[[tbl_sample_types]]"
status:
---

> [!info] all samples in this data set are "dating samples".
> so a fixed value table is used.

# YAML as of 2026-12-18

````
name: sample_type
type: fixed
system_id: system_id
keys: []
columns:
  - type_name
  - description
public_id: sample_type_id
values:
  - - 1
    - null
    - Dating Sample
    - The portion of a physical sample analysed for radiocarbon dating (or other dating method)
```
````
