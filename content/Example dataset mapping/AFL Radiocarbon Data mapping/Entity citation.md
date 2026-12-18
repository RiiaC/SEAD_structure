---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity citation.md
created: 2026-07-24T09:34:07.957Z
modified: 2026-12-18T10:08:30.109Z
published: 2026-12-18T10:08:30.109Z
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

![[images/Entity biblio schema.png]]
