---
publish: true
permalink: /Structure of SEAD/Columns/season_type.md
created: 2026-07-24T09:34:40.487Z
modified: 2026-12-15T08:36:11.607Z
published: 2026-12-15T08:36:11.607Z
connected_tables:
  - "[[tbl_season_types]]"
  - "[[tbl_seasons]]"
column_name: season_type
data_type: character varying
---

The name or identifier of the season type.

| [[season_type_id]] | [[description]]                                                                                                                | [[season_type]] |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| 8                  | A month. One twelth of a year.                                                                                                 | Month           |
| 9                  | A division of the year,  marked by changes in weather.                                                                         | Season          |
| 10                 | A division of the year,  marked by changes in weather. This can include multiple seasons (e.g. winter-spring,  summer-winter). | Multiple years  |
