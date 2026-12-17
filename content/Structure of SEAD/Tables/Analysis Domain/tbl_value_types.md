---
publish: true
permalink: /Structure of SEAD/Tables/Analysis Domain/tbl_value_types.md
created: 2026-07-24T09:34:40.915Z
modified: 2026-12-17T11:28:28.416Z
published: 2026-12-17T11:28:28.416Z
table_name: tbl_value_types
primary_key: "[[value_type_id]]"
columns:
  - "[[base_type]]"
  - "[[description]]"
  - "[[name]]"
  - "[[precision]]"
  - "[[value_type_uuid]]"
foreign_keys:
  - "[[data_type_id]]"
  - "[[unit_id]]"
connected_tables:
  - "[[tbl_data_types]]"
  - "[[tbl_units]]"
required: No
role: classifier
domain:
  - analysis
---

> [!abstract] Value-type definition describing the base storage shape and optional unit for analytical values.
> Specifies actual type of values belonging to a value class

| [[value_type_id]] | [[unit_id]] | [[data_type_id]] | [[name]]            | [[base_type]] | [[description]]                              |
| ----------------- | ----------- | ---------------- | ------------------- | ------------- | -------------------------------------------- |
| 0                 | NULL        | NULL             | Not used            | text          | Not used                                     |
| 1                 | NULL        | 5                | Count               | integer       | An (positive) integer result of an analysis  |
| 2                 | NULL        | 5                | BigCount            | integer       | An (positive) integer result of an analysis  |
| 3                 | NULL        | NULL             | Boolean             | boolean       | A boolean (true/false/yes,no) value          |
| 4                 | NULL        | 20               | Percentage          | decimal       | Percentage of something                      |
| 5                 | NULL        | NULL             | Age in years        | integer       | Age of something in years                    |
| 6                 | 8           | NULL             | Year                | integer       | A calendar year                              |
| 7                 | NULL        | NULL             | Note                | text          | A note of something                          |
| 8                 | NULL        | NULL             | Label               | text          | A designation of something                   |
| 9                 | NULL        | NULL             | Identifier          | text          | An identification of something               |
| 10                | 8           | NULL             | Year range          | int4range     | A range of years                             |
| 11                | NULL        | 8                | Measurement         | decimal       | A decimal measurement result of an analysis. |
| 12                | NULL        | 19               | Early/Latewood      | category      | Dendro: Early/Latewood                       |
| 13                | NULL        | 19               | Waney edge (W)      | category      | Dendro: Waney edge (W)                       |
| 17                | NULL        | 19               | Molecular sex       | category      | Molecular sex                                |
| 16                | NULL        | 19               | Damage treatment    | category      | Type of damage treatment                     |
| 15                | NULL        | 19               | SNP capture         | category      | Type of SNP capture.                         |
| 14                | NULL        | 19               | Library preparation | category      | Type of sequence library preparation         |

a
