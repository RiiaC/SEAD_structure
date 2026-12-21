---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity analysis_entity.md
created: 2026-07-24T09:34:07.945Z
modified: 2026-12-18T15:02:14.924Z
published: 2026-12-18T15:02:14.924Z
Entity_Name: analysis_entity
Type: Data (Derived)
Public_ID: "[[analysis_entity_id]]"
SEAD_table: "[[tbl_analysis_entities]]"
status: complete
---

> [!info] This entity has a one-to-one correspondence with [[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity dating_material|Entity dating_material]]

> [!abstract] Target model requirements
> **Role:** fact
> **Description:** Analytical observation context connecting sample and dataset.
> **Target table:** `tbl_analysis_entities`
> Required columns
>
> - `dataset_id`
> - `physical_sample_id`
>   Required links
> - Target: dataset (not in project)
> - Target: sample

![[images/Entity analysis_entities schema.png]]

# YAML as of 2026-12-18

```
name: analysis_entity
type: entity
system_id: system_id
keys: []
columns:
  - physical_sample_id
  - lab_nr
public_id: analysis_entity_id
source: datasheet
foreign_keys:
  - entity: sample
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
  - entity: dataset
    local_keys:
      - dataset_id
    remote_keys:
      - dataset_id
    how: inner
    constraints:
      cardinality: one_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
extra_columns:
  dataset_id: 1
```
