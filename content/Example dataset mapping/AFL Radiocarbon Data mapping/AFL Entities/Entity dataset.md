---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity dataset.md
created: 2026-10-02T08:56:05.361Z
modified: 2026-12-18T15:22:39.474Z
published: 2026-12-18T15:22:39.474Z
Entity_Name: dataset
Public_ID: "[[dataset_id]]"
columns:
  - "[[biblio_id]]"
  - "[[data_type_id]]"
  - "[[dataset_name]]"
  - "[[master_set_id]]"
  - "[[method_id]]"
  - "[[project_id]]"
  - "[[submission_id]]"
  - "[[submission_state_id]]"
SEAD_table: "[[tbl_datasets]]"
status: complete
---

> [!info]

> [!abstract] Target model requirements
> **Role:** lookup
> **Description:** Dataset context for imported analytical observations.
> **Target table:** `tbl_datasets`
> Required columns
>
> - `data_type_id`
> - `dataset_name`
> - `master_set_id`
> - `method_id`
> - `project_id`
> - `submission_id`
>
> Required links
>
> - Target: data\_type (not in project)
> - Target: master\_dataset (not in project)
> - Target: method
> - Target: project (not in project)
> - Target: submission (not in project)

# YAML as of 2026-12-18

````
name: dataset
type: fixed
system_id: system_id
keys: []
columns:
  - master_set_id
  - data_type_id
  - method_id
  - biblio_id
  - project_id
  - submission_state_id
  - sumbission_id
  - dataset_name
public_id: dataset_id
values:
  - - 1
    - 1
    - 1
    - 1
    - 1
    - 1
    - 1
    - 1
    - 1
    - Glykou_et_al_2021
foreign_keys:
  - entity: method
    local_keys:
      - method_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: master_dataset
    local_keys:
      - master_set_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: project
    local_keys:
      - project_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: submission_state
    local_keys:
      - submission_state_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: submission
    local_keys:
      - sumbission_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: data_type
    local_keys:
      - data_type_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
```
````
