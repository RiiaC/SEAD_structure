---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity contact.md
created: 2026-12-17T13:37:50.190Z
modified: 2026-12-18T15:07:02.542Z
published: 2026-12-18T15:07:02.542Z
Entity_Name: contact
Type: Fixed Values
Public_ID: contact_id
columns:
  - "[[address_1]]"
  - "[[address_2]]"
  - "[[email]]"
  - "[[first_name]]"
  - "[[last_name]]"
  - "[[location_id]]"
  - "[[phone_number]]"
  - "[[url]]"
SEAD_table: "[[tbl_contacts]]"
status: complete
---

> [!info] The contact details for the people who provided the dataset

> [!abstract] Target model requirements
> **Role:** lookup
> **Description:** Person or organization contact metadata used by datasets, projects, and dating laboratories.
> **Target table:** `tbl_contacts`
> Required columns: No required columns.
> Required links: No required links.

# YAML as of 2026-12-18

````
name: contact
type: fixed
system_id: system_id
keys: []
columns:
  - email
  - first_name
  - last_name
  - url
public_id: contact_id
values:
  - - 1
    - null
    - aikaterini.glykou@arklab.su.se
    - Aikaterini
    - Glykou
    - https://www.su.se/english/profiles/a/aglyk
```
````
