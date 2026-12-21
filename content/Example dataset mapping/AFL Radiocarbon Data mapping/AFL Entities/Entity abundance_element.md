---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity abundance_element.md
created: 2026-07-24T09:34:07.925Z
modified: 2026-12-18T14:55:23.945Z
published: 2026-12-18T14:55:23.945Z
Entity_Name: abundance_element
Type: Data (Derived)
Public_ID: "[[abundance_element_id]]"
SEAD_table: "[[tbl_abundance_elements]]"
status: complete
---

> [!info] specifies the sort of bone analysed

This entity corresponds to the [[B. Element]] column in the Radiocarbon data source data file, which lists which sort of bone underwent Radiocarbon dating, and to the `K. Bone` column of the Carbon data spreadsheet

There are 12 types of bones in the radiocarbon data set. Use the _Drop Duplicates,_ and _Drop Empty Rows_ options to create this list:

| [[element_name]] | [[element_description]]                                                   |
| ---------------- | ------------------------------------------------------------------------- |
| Phalanx          | Bone of a finger or toe (digit).                                          |
| Femur            | Thigh bone; upper bone of the hind limb.                                  |
| Temporal         | Bone forming part of the side and base of the skull.                      |
| Mandibula        | Lower jawbone.                                                            |
| nd               | Not determined; skeletal element not identified.                          |
| Humerus          | Upper bone of the forelimb, between shoulder and elbow.                   |
| Scapula          | Shoulder blade; flat bone connecting the forelimb to the shoulder region. |
| Fibula           | Slender bone of the lower hind limb, alongside the tibia.                 |
| Vertebra         | Bone forming part of the vertebral column (backbone).                     |
| Occipitale       | Bone forming the back and base of the skull.                              |
| Cranium          | Skull, or the portion of the skull enclosing the brain.                   |
| Radius           | Bone of the forearm, alongside the ulna.                                  |

# YAML as of 2026-12-18

```
name: abundance_element
type: fixed
system_id: system_id
keys: []
columns:
  - element_name
  - element_description
public_id: abundance_element_id
values:
  - - 1
    - null
    - 'Phalanx '
    - Bone of a finger or toe (digit).
  - - 2
    - null
    - 'Femur '
    - Thigh bone; upper bone of the hind limb.
  - - 3
    - null
    - 'Temporal '
    - Bone forming part of the side and base of the skull.
  - - 4
    - null
    - 'Mandibula '
    - Lower jawbone.
  - - 5
    - null
    - 'nd '
    - Not determined; skeletal element not identified.
  - - 6
    - null
    - 'Humerus '
    - Upper bone of the forelimb, between shoulder and elbow.
  - - 7
    - null
    - 'Scapula '
    - Shoulder blade; flat bone connecting the forelimb to the shoulder region.
  - - 8
    - null
    - 'Fibula '
    - Slender bone of the lower hind limb, alongside the tibia.
  - - 9
    - null
    - 'Vertebra '
    - Bone forming part of the vertebral column (backbone).
  - - 10
    - null
    - 'Occipitale '
    - Bone forming the back and base of the skull.
  - - 11
    - null
    - 'Cranium '
    - Skull, or the portion of the skull enclosing the brain.
  - - 12
    - null
    - 'Radius '
    - Bone of the forearm, alongside the ulna.
drop_duplicates:
  - element
check_functional_dependency: false
drop_empty_rows:
  - element
rows:
  - element
```

![[images/Entity abundance_element schema.png|800]]
