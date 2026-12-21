---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity citation.md
created: 2026-07-24T09:34:07.957Z
modified: 2026-12-18T15:16:13.659Z
published: 2026-12-18T15:16:13.659Z
Entity_Name: citation
Type: Excel File(OpenPyXL)
Public_ID: "[[biblio_id]]"
SEAD_table: "[[tbl_biblio]]"
status: complete
---

Since I had already compiled the bibliographic information into the biblio sheet of the radiocarbon\_Glykou\_etal\_2021\_input.xlsx this entity simply accesses that sheet and imports the columns.

> [!abstract] Target model requirements
> **Role:** lookup
> **Description:** Bibliographic reference reused by datasets, methods, and other SEAD entities.
> **Target table:** `tbl_biblio`
> Required columns
>
> - `authors`
> - `title`
> - `year`
>   Required links: No required links.

![[images/Entity biblio schema.png|500]]

# YAML as of 2026-12-18

````
name: citation
type: openpyxl
system_id: system_id
keys: []
columns:
  - original_id
  - authors
  - year
  - title
  - full_reference
  - doi
  - isbn
  - notes
  - url
  - ref_id
  - original_id_authors_year_title
  - in_sead
public_id: biblio_id
options:
  filename: radiocarbon_Glykou_etal_2021_input_edited-10.xlsx
  location: global
  sheet_name: biblio
```
````
