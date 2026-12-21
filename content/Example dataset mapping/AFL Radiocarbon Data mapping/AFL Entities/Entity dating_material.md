---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity dating_material.md
created: 2026-10-02T08:45:47.814Z
modified: 2026-12-18T15:29:21.592Z
published: 2026-12-18T15:29:21.592Z
Entity_Name: dating_material
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity datasheet|Entity datasheet]]"
Public_ID: "[[dating_material_id]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity geochronology|Entity geochronology]]"
Local_Keys:
  - lab_nr
Remote_Keys: lab_nr
Target_Entity_2: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa|Entity taxa]]"
Local_Keys_2: "[[taxon_id]]"
Remote_Keys_2: system_id
SEAD_table: "[[tbl_dating_material]]"
status:
Target_Entity_3: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity abundance_element|Entity abundance_element]]"
Local_Keys_3: element
Remote_Keys_3: "[[element_name]]"
---

> [!info] the "material" column of the Strucke data contains information about the material dated, such as "trakol", or "ben".
> Sometimes there is additional information in the cell which would fall under [[tbl_abundance_modifications]], such as "branda", or "Förkolnat", this information was extracted in the[[Entity superabundance]]

# YAML as of 2026-12-18

````
name: dating_material
type: entity
system_id: system_id
keys: []
columns:
  - element
  - lab_nr
public_id: dating_material_id
source: datasheet
foreign_keys:
  - entity: geochronology
    local_keys:
      - lab_nr
    remote_keys:
      - lab_nr
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: taxa
    local_keys:
      - taxon_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: abundance_element
    local_keys:
      - element
    remote_keys:
      - element_name
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
extra_columns:
  material_dated: bone
  taxon_id: 1
```
````
