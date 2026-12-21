---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity data_provider.md
created: 2026-12-17T12:49:48.074Z
modified: 2026-12-18T15:08:55.342Z
published: 2026-12-18T15:08:55.342Z
Entity_Name: data_providers
Type: Fixed Values
Public_ID: data_provider_id
columns:
  - "[[contact_id]]"
  - "[[data_provider_code]]"
  - "[[data_provider_name]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity citation|Entity citation]]"
Local_Keys:
  - biblio_id
Remote_Keys: system_id
SEAD_table: "[[tbl_data_providers]]"
status: complete
---

> [!info] This is one of the metadata tables needed for this project

> [!abstract] Target model requirements
> **Role:** lookup
> **Description:** Organization or individual that provides submitted data.
> **Target table:** `tbl_data_providers`
> Required columns
>
> - `contact_id`
> - `data_provider_code`
> - `data_provider_name`
>
> Required links: No required links.

# YAML as of 2026-12-18

```
name: data_provider
type: fixed
system_id: system_id
keys:
  - data_provider_code
columns:
  - contact_id
  - data_provider_code
  - data_provider_name
  - biblio_id
public_id: data_provider_id
values:
  - - 1
    - 11
    - 1
    - afl_sth
    - Arkeologiska forskningslaboratoriet
    - 1
foreign_keys:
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
```
