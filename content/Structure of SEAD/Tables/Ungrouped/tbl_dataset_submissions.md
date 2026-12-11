---
publish: true
permalink: /Structure of SEAD/Tables/Ungrouped/tbl_dataset_submissions.md
created: 2026-12-11T05:42:21.598Z
modified: 2026-12-11T05:51:34.322Z
published: 2026-12-11T05:51:34.322Z
table_name: tbl_dataset_submissions
primary_key: "[[dataset_submission_id]]"
columns:
  - "[[abbreviation]]"
  - "[[date_submitted]]"
  - "[[date_updated]]"
  - "[[notes]]"
foreign_keys:
  - "[[contact_id]]"
  - "[[dataset_id]]"
  - "[[submission_type_id]]"
connected_tables:
  - "[[tbl_contacts]]"
  - "[[tbl_dataset_submission_types]]"
  - "[[tbl_datasets]]"
required:
role:
domain:
---

> [!abstract] Deprecated by [[tbl_submissions]] and [[tbl_submission_tasks]].
> Retained temporarily for audit and compatibility. Contains records of various submission events related to a dataset, such as initial recording, database entries, and integrations with SEAD.
