---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity method_group.md
created: 2026-12-22T14:19:10.741Z
modified: 2026-12-22T14:23:55.310Z
published: 2026-12-22T14:23:55.310Z
Entity_Name: method_group
Type: Fixed Values
Public_ID: "[[method_group_id]]"
columns:
  - "[[description]]"
  - "[[group_name]]"
  - "[[method_group_id]]"
SEAD_table: "[[tbl_method_groups]]"
status: complete
---

> [!info] this dataset falls into the method group  3: Dating by radiometric methods

> [!abstract] Target model requirements
> Role: classifier
> Description: Controlled grouping for analytical and collection methods.
> Target table: tbl\_method\_groups
> Required columns
>
> - description
> - group\_name
>   Required links: No required links.

# YAML as of 2026-12-22

````
name: method_group
type: sql
system_id: system_id
keys: []
columns:
  - method_group_id
  - group_name
  - description
public_id: method_group_id
data_source: SEAD
query: SELECT "method_group_id", "group_name", "description" FROM public.tbl_method_groups WHERE "method_group_id" = 3
```
````
