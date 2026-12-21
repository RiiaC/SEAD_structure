---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity abundances.md
created: 2026-07-24T09:34:07.925Z
modified: 2026-12-18T14:58:27.225Z
published: 2026-12-18T14:58:27.225Z
Entity_Name: abundances
Type: Data (Derived)
Public_ID: "[[abundance_id]]"
foreign_keys:
  - "[[rdb_system_id]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity abundance_element|Entity abundance_element]]"
Target_Entity_2: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa|Entity taxa]]"
Local_Keys_2: "[[taxon_id]]"
SEAD_table: "[[tbl_abundances]]"
status: complete
---

Starting from the assumption that there is one bone for each sample, and the information from the associated paper that all bones in this dataset are from harp seals: I add extra columns, using the internal-to-this-dataset holding value of 1 for `taxon_id` that will. in conjunction to the other entities that use `taxon_id`, add the information that all bones in this dataset are harp seals:

| New Column Name | Source Column |
| --------------- | ------------- |
| abundance       | 1             |
| taxon\_id        | 1             |

![[images/Entity abundances schema.png|1000]]

# YAML as of 2026-12-18

```
name: abundances
type: entity
system_id: system_id
keys: []
columns:
  - element
  - biological_age
  - lab_nr
public_id: abundance_id
source: datasheet
foreign_keys:
  - entity: abundance_element
    local_keys:
      - element
    remote_keys:
      - element
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
      allow_null_keys: true
  - entity: taxa
    local_keys:
      - taxon_id
    remote_keys:
      - taxon_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: analysis_entity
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
extra_columns:
  abundance: 1
  taxon_id: 1
```
