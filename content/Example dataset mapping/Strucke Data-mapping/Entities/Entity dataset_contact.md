---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity dataset_contact.md
created: 2026-12-22T11:29:55.330Z
modified: 2026-12-22T14:48:29.865Z
published: 2026-12-22T14:48:29.865Z
Entity_Name: dataset_contact
Type: Fixed Values
Public_ID: "[[dataset_contact_id]]"
columns:
  - "[[contact_id]]"
  - "[[contact_type_id]]"
  - "[[dataset_id]]"
Target_Entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity contact|Entity contact]]"
Local_Keys:
  - "[[contact_id]]"
Remote_Keys:
  - system_id
Target_Entity_2: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity dataset|Entity dataset]]"
Local_Keys_2: "[[dataset_id]]"
Remote_Keys_2: system_id
SEAD_table: "[[tbl_dataset_contacts]]"
status: complete
Target_Entity_3: "[[Entity contact_type]]"
Local_Keys_3: "[[contact_type_id]]"
Remote_Keys_3: system_id
---

> [!info] used to specify which of the people in the [[Example dataset mapping/Strucke Data-mapping/Entities/Entity contact|Entity contact]] count as the dataset contact person

> [!abstract] Target model requirements
> Role: bridge
> Description: Many-to-many bridge connecting datasets, contacts, and contact roles.
> Target table: tbl\_dataset\_contacts
> Required columns
>
> - contact\_id
> - contact\_type\_id
> - dataset\_id
> - event\_date
>   Required links
> - Target: contact
> - Target: contact\_type (not in project)
> - Target: dataset

# YAML as of 2026-12-22

````
name: dataset_contact

type: fixed

system_id: system_id

keys: []

columns:

  - contact_id

  - contact_type_id

  - dataset_id

public_id: dataset_contact_id

values:

  - - 1

    - null

    - 1

    - 1

    - 1

foreign_keys:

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

  - entity: dataset

    local_keys:

      - dataset_id

    remote_keys:

      - system_id

    how: inner

    constraints:

      cardinality: many_to_one

      allow_unmatched_right: true

      require_unique_left: false

      require_unique_right: false

      allow_row_decrease: true

  - entity: contact_type

    local_keys:

      - contact_type_id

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
