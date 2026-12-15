---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/Entity dataset.md
created: 2026-10-02T08:56:05.361Z
modified: 2026-12-15T13:53:44.972Z
published: 2026-12-15T13:53:44.972Z
Entity_Name: dataset
Public_ID: "[[dataset_id]]"
SEAD_table: "[[tbl_datasets]]"
status:
---

> [!info]

> [!abstract] Target model requirements
> **Role:** lookup
> **Description:** Dataset context for imported analytical observations.
> **Target table:** `tbl_datasets`
> Required columns
>
> - `data_type_id`
> - `dataset_name`
> - `master_set_id`
> - `method_id`
> - `project_id`
> - `submission_id`
>
> Required links
>
> - Target: data\_type (not in project)
> - Target: master\_dataset (not in project)
> - Target: method
> - Target: project (not in project)
> - Target: submission (not in project)

# YAML as of 2026-10-02

````
.
```
````
