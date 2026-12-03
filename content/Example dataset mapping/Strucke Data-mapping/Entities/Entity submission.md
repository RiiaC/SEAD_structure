---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity submission.md
created: 2026-12-03T08:21:41.090Z
modified: 2026-12-03T08:37:24.664Z
published: 2026-12-03T08:37:24.664Z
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

- [ ] What does "Target: submission\_state (not in project)" mean in terms of what we set up?
- [ ] Note that  doesn't appear in https://humlab-sead.github.io/sead-schema/tables/tbl\_submissions.html as of 2026-12-03, but required by the SEAD target model for [[tbl_submissions]]
- [ ] When I created this one, I had thought to make it derived from [[Example dataset mapping/Strucke Data-mapping/Entities/Entity dataset|Entity dataset]], but seem to have accidentally selected [[tbl_dataset_submisssions]] instead. What should it be derived from?

# YAML as of 2026-12-03

````
name: submission
type: entity
system_id: system_id
keys: []
columns: []
public_id: submission_id
source: dataset_submissions
```

````
