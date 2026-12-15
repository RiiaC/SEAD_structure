---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity analysis_entities.md
created: 2026-07-24T09:34:07.945Z
modified: 2026-12-15T13:11:53.295Z
published: 2026-12-15T13:11:53.295Z
Entity_Name: analysis_entities
Type: Data (Derived)
Public_ID: "[[analysis_entity_id]]"
SEAD_table: "[[tbl_analysis_entities]]"
status: needs creating
---

> [!info] This table may not be needed, as it might all fit under the geochronology table?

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
