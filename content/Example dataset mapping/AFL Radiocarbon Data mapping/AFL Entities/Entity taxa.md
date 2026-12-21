---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity taxa.md
created: 2026-07-24T09:34:08.039Z
modified: 2026-12-18T15:17:38.373Z
published: 2026-12-18T15:17:38.373Z
Entity_Name: taxa
Type: Fixed Values
Public_ID: "[[taxon_id]]"
Target_Entity: "[[Entity taxa_tree_genus]]"
Local_Keys:
  - "[[genus_id]]"
Remote_Keys: system_id
SEAD_table: "[[tbl_taxa_tree_master]]"
status:
---

> [!info] The fixed value genus\_id is necessary because a species name has an associated genus name that precedes it (The harp seal is formally called _Pagophilus groenlandicus_)
> Therefore, this key is used to associate the species with the genus. I consulted with Victora on 2026-12-15, and we agreed that since this species isn't already in SEAD, we will go with:
>
> | [[species]]   | [[genus_name]] | [[family_name]] | [[order_name]] | [[author_name]] | link                             |
> | ------------- | -------------- | --------------- | -------------- | --------------- | -------------------------------- |
> | groenlandicus | Pagophilus     | Phocidae        | Carnivora      | Erxleben        | https://www.gbif.org/taxon/75KB3 |
>
> I double checked, and none of the above terms for genus, family, order, and author are already present in SEAD. There are, on the other hand, a handful of "groenlandicus" species already in SEAD, but they are all insects:
>
> | [[species]]   | [[taxon_id]] | [[genus_id]] | [[genus_name]] | [[family_id]] | [[family_name]]] | [[author_id]] | [[author_name]] | [[order_id]] | link                             |
> | ------------- | ------------ | ------------ | -------------- | ------------- | ---------------- | ------------- | --------------- | ------------ | -------------------------------- |
> | groenlandicus | 35786        | 14478        | Parasyrphus    | 1836          | SYRPHIDAE        | 4022          | (Nielson)       | 138          | https://www.gbif.org/taxon/6TQB4 |
> | groenlandicus | 35861        | 14489        | Platycheirus   | 1836          | SYRPHIDAE        | 4033          | Curran          | 138          | https://www.gbif.org/taxon/8DDWH |
> | groenlandicus | 36053        | 14518        | Helophilus     | 1836          | SYRPHIDAE        | 3104          | (F.)            | 138          | https://www.gbif.org/taxon/6LN9K |
> | groenlandicus | 38703        | 15259        | Pemphigus      | 1931          | APHIDOIDEA       | 4308          | (Rübs.)         | 138          | https://www.gbif.org/taxon/CSV9W |
> | groenlandicus | 45715        | 15147        | Nysius         | 1921          | LYGAEIDAE        | 4697          | (Zetterstedt)   | 138          | https://www.gbif.org/taxon/VGBQC |

> [!abstract] Target model requirements
> **Role:** classifier
> **Description:** Canonical SEAD taxonomy entity referenced by abundance and other taxon-linked observations.
> **Target table:** `tbl_taxa_tree_master`
> Required columns
>
> - `genus_id`
> - `species`
> - Required links
> - Target: taxa\_tree\_author
>   Conditional: Required only if final reconciliation selects one or more rows from `taxa` for insertion.
> - Target: taxa\_tree\_genus
> - Conditional: Required only if final reconciliation selects one or more rows from `taxa` for insertion.

![[images/Entity taxa_tree_master schema.png]]

---

# YAML

as of 2026-03-23:

```
  name: taxa_tree_master
type: fixed
public_id: taxon_id
keys: []
columns:
  - system_id
  - taxon_id
  - species
  - common_name
  - taxon_common_name_id
values:
  - - 1
    - null
    - null
    - null
    - null
```
