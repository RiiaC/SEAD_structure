---
publish: true
permalink: /Example dataset mapping/AFL Radiocarbon Data mapping/AFL Entities/Entity geochronology.md
created: 2026-07-24T09:34:07.966Z
modified: 2026-12-15T16:55:16.004Z
published: 2026-12-15T16:55:16.004Z
Entity_Name: geochronology
Type: Data (Derived)
Public_ID: "[[geochron_id]]"
SEAD_table: "[[tbl_geochronology]]"
status: needs creating
---

> [!info] the table in which the various results are collected
> For the Radiocarbon sheet these are:
>
> - [[F. BP]] this corresponds to [[age]]
> - [[G. ±]]  this corresponds to both [[error_older]] and [[error_younger]]
> - [[H. δ13C]]  this corresponds to [[delta_13c]]
>
>   # The rest of these probably go in another table
> - [[I. R(t)]] **I am not certain if this already has a SEAD equivalent**
> - [[J. ±]]  This is also a description of error, but this time of the R(t) value
> - [[K. from 1σ]]
> - [[L. to 1σ]]
> - [[M.from 2σ]]
> - [[N.to 2σ]]

> [!abstract] Target model requirements
> **Role:** fact
> **Description:** Absolute or chronology dating observation linked to an analysis entity and optionally to a dating laboratory; Arbodat chronology/lab dating facts map here even when the project-local entity is named `dating`.
> **Target table:** `tbl_geochronology`
> Required columns
>
> - `analysis_entity_id`
> - `lab_number`
>
> Required links
>
> - Target: analysis\_entity

![[images/Entity Geochronology schema.png]]
