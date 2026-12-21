---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity abundance_elements_group.md
created: 2026-12-21T08:15:16.642Z
modified: 2026-12-21T08:44:23.558Z
published: 2026-12-21T08:44:23.558Z
Entity_Name: " abundance_elements_group"
Type: Fixed Values
Public_ID: "[[abundance_element_group_id]]"
columns:
  - "[[abundance_element_group_name]]"
SEAD_table: "[[tbl_abundance_elements_group]]"
status: complete
---

> [!info]  This table will assign body parts to each bone in the list of [[Example dataset mapping/Strucke Data-mapping/Entities/Entity abundance_element|Entity abundance_element]].
> This is needed so that future users will be better able to filter by body parts.
> The list as applied to this dataset is:
>
> | [[abundance_element_group_name]] |
> | -------------------------------- |
> | Cranial                          |
> | Forelimb                         |
> | Hindlimb                         |
> | Limbs                            |
> | Uncertain                        |
> | Vertebral column                 |

> [!abstract] Target model requirements
> Role: classifier
> Description: Common project-side grouping vocabulary for abundance elements used during SEAD abundance preparation.
> Required columns
>
> - abundance\_element\_group\_name
>   Required links: No required links.

# YAML as of 2026-12-21

````
.
```
````
