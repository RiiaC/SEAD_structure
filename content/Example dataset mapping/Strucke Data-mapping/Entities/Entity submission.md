---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity submission.md
created: 2026-12-03T08:21:41.090Z
modified: 2026-12-22T14:45:40.722Z
published: 2026-12-22T14:45:40.722Z
Entity_Name: submission
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity datasheet|Entity datasheet]]"
Public_ID: "[[submission_id]]"
columns:
  - "[[data_provider_id]]"
  - "[[submission_name]]"
  - "[[submission_state_id]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity submission_state]]"
Local_Keys:
  - "[[submission_state_id]]"
Remote_Keys:
  - system_id
Target_Entity_2: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity data_provider|Entity data_provider]]"
Local_Keys_2: "[[data_provider_id]]"
Remote_Keys_2: system_id
SEAD_table: "[[tbl_submissions]]"
status: complete
Target_Entity_3: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity citation|Entity citation]]"
Local_Keys_3: "[[biblio_id]]"
Remote_Keys_3: system_id
Target_Entity _4: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity contact|Entity contact]]"
Local_Keys_4: "[[contact_id]]"
Remote_Keys_4: system_id
---

> [!info] where we track notes on each submission

> [!abstract] Target model requirements
> **Role:** fact
>
> **Description:** Metadata that groups datasets delivered by one data provider.
>
> **Target table:** `tbl_submissions`
>
> Required columns
>
> - `data_provider_id`
> - `submission_name`
> - `submission_state_id`
>
> Required links
>
> - Target: data\_provider
> - Target: submission\_state

![[images/tbl_submissions schema.png|500]]

# YAML as of 2026-12-11

````
name: submission
type: fixed
system_id: system_id
keys: []
columns:
  - submission_state_id
  - biblio_id
  - upload_date
  - submission_date
  - submission_identifier
  - issue_identifier
  - author
  - notes
  - data_provider_id
  - contact_id
public_id: submission_id
values:
  - - 1
    - null
    - 1
    - 1
    - null
    - '2026-08-12'
    - null
    - https://github.com/humlab-sead/sead_change_control/issues/409
    - Ulf Strucke
    - The final submitted version of the Strucke dataset, StruckeC14_Sweden_v3, was sent to us on 2026-10-28, in conjunction publication to Zenodo.
    - 1
    - 1
foreign_keys:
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
  - entity: data_provider
    local_keys:
      - data_provider_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: citation
    local_keys:
      - biblio_id
    remote_keys:
      - system_id
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: contact
    local_keys:
      - contact_id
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
