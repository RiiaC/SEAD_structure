---
publish: true
permalink: /Structure of SEAD/Tables/Taxonomy Domain/tbl_taxa_common_names.md
created: 2026-07-24T09:34:41.431Z
modified: 2026-12-15T09:15:09.764Z
published: 2026-12-15T09:15:09.764Z
Entity_Name:
Type:
Public_ID:
table_name: tbl_taxa_common_names
primary_key: "[[taxon_common_name_id]]"
columns:
  - "[[common_name]]"
  - "[[date_updated]]"
foreign_keys:
  - "[[language_id]]"
  - "[[taxon_id]]"
connected_tables:
  - "[[tbl_languages]]"
  - "[[tbl_taxa_tree_master]]"
Target_Entity:
Local_Keys:
Remote_Keys:
SEAD_table:
status:
---

Stores vernacular or common names of organisms, such as 'bluebottle'.
