---
publish: true
permalink: /Structure of SEAD/Tables/Core Domain/also in Provenance/tbl_data_providers.md
created: 2026-10-27T14:00:49.180Z
modified: 2026-12-11T09:59:18.701Z
published: 2026-12-11T09:59:18.701Z
table_name: tbl_data_providers
primary_key: "[[data_provider_id]]"
columns:
  - "[[data_provider_code]]"
  - "[[data_provider_name]]"
  - "[[data_provider_uuid]]"
  - "[[notes]]"
  - "[[url]]"
foreign_keys:
  - "[[contact_id]]"
  - "[[dataset_id]]"
  - "[[submission_type_id]]"
connected_tables:
  - "[[tbl_biblio]]"
  - "[[tbl_contacts]]"
  - "[[tbl_submissions]]"
required: Yes
role: lookup
domain:
  - core
  - provenance
---

> [!abstract] Organization or individual that provides submitted data.
> A new table as of 2026, as we now require information on the individual or group providing the data
