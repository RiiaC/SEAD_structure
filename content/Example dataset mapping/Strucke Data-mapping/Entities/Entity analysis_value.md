---
publish: true
permalink: /Example dataset mapping/Strucke Data-mapping/Entities/Entity analysis_value.md
created: 2026-09-15T10:31:11.671Z
modified: 2026-12-22T14:49:04.395Z
published: 2026-12-22T14:49:04.395Z
Entity_Name: analysis_value
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity datasheet|Entity datasheet]]"
Public_ID: "[[analysis_value_id]]"
columns:
  - "[[pMC_error]]"
  - "[[pMC_value]]"
  - "[[unique_row_identifer]]"
Target_Entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity analysis_entity]]"
Local_Keys:
  - "[[unique_row_identifer]]"
Remote_Keys:
  - "[[unique_row_identifer]]"
Target_Entity_2: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity value_class]]"
Local_Keys_2: "[[value_type_name]]"
Remote_Keys_2: "[[name]]"
SEAD_table: "[[tbl_analysis_values]]"
status: complete
---

> [!info] this table uses both an unest and joins
> to connect the analysis values reported for percent modern carbon (pMC) and its error to the labels showing which values are the pMC, and which the error

# unnest

The Unnest takes the two columns, [[pMC_value]] and [[pMC_error]] and "unpivots" them to attach the approprite column name to each of the values in these columns, by putting all of the data from both columns into a single [[analysis_value]] column, and attaching to each the appropriate [[value_type_name]] based on its starting column (taking the data in the heading row of each starting column as the name to be assigned to the [[value_type_name]]). The rules to accomplish this are set up thusly:

| ID Variables             | _(columns to keep as is)_<br>Value Variables | _(columns to unpivot)_<br>Variable Name Column | _(name for the new column containing variable names)_<br>Value Name Column |
| ------------------------ | -------------------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------------- |
| [[unique_row_identifer]] | [[pMC_value]], [[pMC_error]]                 | [[value_type_name]]                            | [[analysis_value]]                                                         |
|                          |                                              |                                                |                                                                            |

# YAML as of 2026-12-22

```
name: analysis_value
type: entity
system_id: system_id
keys: []
columns:
  - unique_row_identifier
  - pmc_value
  - pmc_error
public_id: analysis_value_id
source: datasheet
foreign_keys:
  - entity: value_class
    local_keys:
      - value_class_code
    remote_keys:
      - value_class_code
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: analysis_entity
    local_keys:
      - unique_row_identifier
    remote_keys:
      - unique_row_identifier
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
drop_empty_rows:
  - analysis_value
unnest:
  id_vars:
    - unique_row_identifier
  value_vars:
    - pmc_error
    - pmc_value
  var_name: value_class_code
  value_name: analysis_value
```
