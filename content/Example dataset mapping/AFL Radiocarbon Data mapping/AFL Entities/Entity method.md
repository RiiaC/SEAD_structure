---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity method.md
created: 2026-07-24T09:34:07.983Z
modified: 2026-12-18T14:46:02.859Z
published: 2026-12-18T14:46:02.859Z
Entity_Name: method
Type: Fixed Values
Public_ID: "[[method_id]]"
Target_Entity: "[[Entity method_groups]]"
Local_Keys:
  - "[[method_group_id]]"
Remote_Keys: "[[method_group_id]]"
SEAD_table: "[[tbl_methods]]"
status:
---

> [!info] there are several types of radiocarbon methods already in SEAD:|
>
> - **method\_id:** method\_name
> - **156:** Calibrated radiocarbon date (method unspecified)
> - **157:** Calibrated AMS radiocarbon date
> - **149:** Radiometric date by unknown method
>
> **The first draft of data mapping will use 157**, until and unless I receive information suggesting I choose another

| New Column Name | Source Column |
| --------------- | ------------- |
| method\_id       | 157           |

![[images/Entity method_groups schema.png|500]]

# YAML as of 2026-10-02

```
.
```
