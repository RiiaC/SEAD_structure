---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity submission.md
created: 2026-12-17T12:54:46.362Z
modified: 2026-12-17T12:56:33.124Z
published: 2026-12-17T12:56:33.124Z
Entity_Name: submission
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity datasheet|Entity datasheet]]"
Public_ID: submission_id
columns:
  - "[[data_provider_id]]"
  - "[[submission_name]]"
  - "[[submission_state_id]]"
Target_Entity:
Local_Keys: []
Remote_Keys:
SEAD_table: "[[tbl_submissions]]"
status: outstanding_question
---

.

> [!info] Target model requirements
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
> - Target: submission\_state (not in project)

> [!abstract] Target model requirements
> **Role:** fact
> **Description:** Metadata that groups datasets delivered by one data provider.
> **Target table:** `tbl_submissions`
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
public_id: submission_id
values:
  - - 1
    - null
    - null
    - null
    - null
    - '2026-08-12'
    - null
    - https://github.com/humlab-sead/sead_change_control/issues/409
    - null
    - null
    - null
```

````
