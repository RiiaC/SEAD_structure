---
publish: true
permalink: /Structure of SEAD/Tables/Core Domain/also in Provenance/tbl_submissions.md
created: 2026-11-13T16:47:54.146Z
modified: 2026-12-17T12:45:23.871Z
published: 2026-12-17T12:45:23.871Z
table_name: tbl_submissions
primary_key: "[[submission_id]]"
columns:
  - "[[issue_identifier]]"
  - "[[notes]]"
  - "[[Structure of SEAD/Columns/author|author]]"
  - "[[submission_date]]"
  - "[[submission_identifier]]"
  - "[[upload_date]]"
foreign_keys:
  - "[[biblio_id]]"
  - "[[submission_state_id]]"
connected_tables:
  - "[[tbl_biblio]]"
  - "[[tbl_datasets]]"
  - "[[Entity submission_states]]"
  - "[[tbl_submission_tasks]]"
required: No
role: fact
domain:
  - core
  - provenance
---

> [!abstract] Metadata that groups datasets delivered by one data provider.
> Stores submission metadata and links each submission to its data provider.
