---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity submission_state.md
created: 2026-12-22T14:31:28.494Z
modified: 2026-12-22T14:38:29.167Z
published: 2026-12-22T14:38:29.167Z
Entity_Name: submission_state
Type: Fixed Values
Public_ID: "[[submission_state_id]]"
columns:
  - "[[Structure of SEAD/Columns/submission_state|submission_state]]"
SEAD_table: "[[tbl_submission_states]]"
status: complete
---

> [!info] to keep track of our progress with the submission

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Lifecycle state assigned to a submission.
> **Target table:** `tbl_submission_states`
> Required columns
>
> - `submission_state`
>   Required links: No required links.

# YAML as of 2026-12-22

````
name: submission_state
type: fixed
system_id: system_id
keys: []
columns:
  - submission_state
public_id: submission_state_id
values:
  - - 1
    - null
    - pending
```
````
