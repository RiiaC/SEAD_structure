---
publish: true
permalink: /Structure of SEAD/Tables/Abundance Domain/also in Taxonomy/tbl_abundances.md
created: 2026-07-24T09:34:41.397Z
modified: 2026-11-30T13:06:01.990Z
published: 2026-11-30T13:06:01.990Z
table_name: tbl_abundances
primary_key: "[[abundance_id]]"
columns:
  - "[[abundance]]"
  - "[[date_updated]]"
foreign_keys:
  - "[[abundance_element_id]]"
  - "[[analysis_entity_id]]"
  - "[[taxon_id]]"
connected_tables:
  - "[[tbl_abundance_elements]]"
  - "[[tbl_analysis_entities]]"
  - "[[tbl_taxa_tree_master]]"
required: No
role: fact
domain:
  - abundance
  - taxonomy
---

> [!info] Biological abundance observation linked to an analysis entity and typically to a taxon.
> Records data related to biological proxies, such as individual counts, presence indicators, or scaled values, linking each entry to a specific taxon through an analysis entity. It serves as a species list detailing abundance information for a single physical sample. The intermediate analysis entity allows for the association of multiple proxies per sample. Entries typically reflect count values (abundance), but can also denote presence (1) or use categorical or relative scales, as specified by the dataset's data type.

# my notes 2026-03-27

There are three parent tables to this table:
[[tbl_taxa_tree_master]] This table is obligatory, as the foreign key pointing to it from this table may not be null
[[tbl_analysis_entities]] This table is obligatory, as the foreign key pointing to it from this table may not be null
[[tbl_abundance_elements]] This table is optional, as the foreign key pointing to it from this table may be null (this makes sense, as one can count a whole plant or animal, in which case you don't need to specify the element, just the species.)
