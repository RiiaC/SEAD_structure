---
publish: true
permalink: /Structure of SEAD/Tables/Contacts Domain/also in Provenance/tbl_dataset_contacts.md
created: 2026-07-24T09:34:40.946Z
modified: 2026-11-30T13:34:42.316Z
published: 2026-11-30T13:34:42.316Z
table_name: tbl_dataset_contacts
primary_key: "[[dataset_contact_id]]"
columns:
  - "[[date_updated]]"
foreign_keys:
  - "[[contact_id]]"
  - "[[contact_type_id]]"
  - "[[dataset_id]]"
connected_tables:
  - "[[tbl_contact_types]]"
  - "[[tbl_contacts]]"
  - "[[tbl_datasets]]"
required: No
role: bridge
domain:
  - contacts
  - provenance
---

> [!abstract] Many-to-many bridge connecting datasets, contacts, and contact roles.
