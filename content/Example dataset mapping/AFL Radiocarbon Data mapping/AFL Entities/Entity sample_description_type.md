---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity sample_description_type.md
created: 2026-07-24T09:34:08.013Z
modified: 2026-12-15T15:07:01.214Z
published: 2026-12-15T15:07:01.214Z
Entity_Name: sample_description_type
Type: Fixed Values
Public_ID: "[[sample_description_type_id]]"
SEAD_table: "[[tbl_sample_description_types]]"
status: change this?
---

Since this is fixed values, I just created these extra columns:

| New Column Name | Source Column                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------- |
| type\_name       | Biological Age                                                                                    |
| description     | The (inferred) age or development stage of the animal whose bone was dated, or otherwise analysed |

> \[!to do] decide if you want to change this to a combo of tbl\_abundance\_modifications and tbl\_modification\_types as per Tom's suggestion of 2026-02-19

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Controlled vocabulary for typed sample descriptions.
> **Target table:** `tbl_sample_description_types`
> Required columns
>
> - `type_name`
>
> Required links: No required links.

![[images/Entity sample_description_type schema.png|500]]
or this?

![[images/Entity abundance modification schema.png]]
