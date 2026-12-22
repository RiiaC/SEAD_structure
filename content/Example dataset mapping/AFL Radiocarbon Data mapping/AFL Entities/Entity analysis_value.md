---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity analysis_value.md
created: 2026-12-17T12:04:52.515Z
modified: 2026-12-22T11:06:10.697Z
published: 2026-12-22T11:06:10.697Z
Entity_Name: analysis_value
Type: Data (Derived)
Source_entity: "[[Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity datasheet|Entity datasheet]]"
Public_ID: "[[analysis_value_id]]"
columns:
  - "[[analysis_entity_id]]"
  - "[[analysis_value]]"
  - "[[value_class_id]]"
Target_Entity: "[[Example dataset mapping/Strucke Data-mapping/Entities/Entity analysis_entity|Entity analysis_entity]]"
Local_Keys:
  - lab_nr
Remote_Keys: lab_nr
SEAD_table: "[[tbl_analysis_values]]"
status: complete
---

> [!info] This is where both colum [[I. R(t)]] and [[J. ±]] belong
> To accomplish this, I used an "unnest operation".
>
> The Unnest takes the two columns[[I. R(t)|R(t)]] and [[J. ±|R(t) error]]   and "unpivots" them to attach the appropriate column name to each of the values in these columns, by putting all of the data from both columns into a single [[analysis_value]] column, and attaching to each the appropriate [[value_type_name]] based on its starting column (taking the data in the heading row of each starting column as the name to be assigned to the [[value_type_name]]). The rules to accomplish this are set up thusly:
>
> | ID Variables          | _(columns to keep as is)_<br>Value Variables | _(columns to unpivot)_<br>Variable Name Column | _(name for the new column containing variable names)_<br>Value Name Column |
> | --------------------- | -------------------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------------- |
> | [[E. Lab nr|lab_nr]] | [[I. R(t)|R(t)]], [[J. ±|R(t) error]]       | [[value_type_name]]                            | [[analysis_value]]                                                         |

> [!abstract] Target model requirements
> **Role:** fact
> **Description:** Core analysis value record attached to an analysis entity.
> **Target table:** `tbl_analysis_values`
> Required columns
>
> - `analysis_entity_id`
> - `analysis_value`
> - `value_class_id`
>
>   Required links
> - Target: analysis\_entity
> - Target: value\_class

# YAML as of 2026-12-22

````
name: analysis_value
type: entity
system_id: system_id
keys: []
columns:
  - lab_nr
  - r_t
  - plus_minus_1
public_id: analysis_value_id
source: datasheet
foreign_keys:
  - entity: analysis_entity
    local_keys:
      - lab_nr
    remote_keys:
      - lab_nr
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
  - entity: value_class
    local_keys:
      - value_type_name
    remote_keys:
      - name
    how: inner
    constraints:
      cardinality: many_to_one
      allow_unmatched_right: true
      require_unique_left: false
      require_unique_right: false
      allow_row_decrease: true
unnest:
  id_vars:
    - lab_nr
  value_vars:
    - R(t)
    - R(t) error
  var_name: value_type_name
  value_name: analysis_value
extra_columns:
  R(t): '{r_t}'
  R(t) error: '{plus_minus_1}'
```
````
