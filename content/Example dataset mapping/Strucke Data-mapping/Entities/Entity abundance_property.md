---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity abundance_property.md
created: 2026-12-03T08:37:59.457Z
modified: 2026-12-10T07:50:55.470Z
published: 2026-12-10T07:50:55.470Z
Entity_Name: abundance_property
Type:
Source_entity:
Public_ID: abundance_property_id
columns:
  - "[[abundance_id]]"
  - "[[property_type_id]]"
  - "[[property_value]]"
Target_Entity: "[[Entity abundance]]"
Local_Keys: []
Remote_Keys:
Target_Entity_2: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity property_type|Entity property_type]]"
Local_Keys_2:
Remote_Keys_2:
SEAD_table: "[[tbl_abundance_properties]]"
status: in progress
---

> [!info] Target model requirements
> Role: fact
>
> Description: Property/value observation attached to an abundance record.
>
> Target table: tbl\_abundance\_properties
>
> **Required columns**
> abundance\_id
> property\_type\_id
> property\_value
>
> **Required links**
> Target: abundance
> Target: property\_type

- [ ] add the columns
- [ ] do the joins

# YAML as of 2026-12-03

````
name: abundance_property
type: entity
system_id: system_id
keys: []
columns: []
public_id: abundance_property_id
source: datasheet
```
````
