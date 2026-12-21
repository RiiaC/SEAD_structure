---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity sample_group.md
created: 2026-07-24T09:34:08.013Z
modified: 2026-12-18T15:17:24.719Z
published: 2026-12-18T15:17:24.719Z
Entity_Name: sample_group
Type: Data (Derived)
Public_ID: "[[sample_group_id]]"
Target_Entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity site|Entity site]]"
Local_Keys:
  - site
Remote_Keys:
  - system_id
SEAD_table: "[[tbl_sample_groups]]"
status:
---

> [!info] SEAD requires all physical samples to be part of a sample group, even if there is only one sample in the group, as it is the sample group that has the connection to a site.
> Therefore this layer is added, as an intermediary layer between the [[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity sample]] and [[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity site]]

![[images/Entity sample_groups schema.png|500]]
