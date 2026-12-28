---
{"dg-publish":true,"permalink":"/data/uppercase-and-underscore-column-names/","tags":["Power_query","Data"],"noteIcon":"","created":"2026-07-10T11:13:01.228-04:00","updated":"2024-07-21T15:17:32.132-04:00","dg-note-properties":{"date_created":"2023-12-03 10:12","date_modified":"2024-03-01 19:43","tags":["Power_query","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

Table.TransformColumnNames( Source, each Text.Upper( _ ) )
// CAPITALIZES All Column Names

Table.TransformColumnNames(UppercasedText, each Text.Replace( _, " ", "_" ) )
// Replaces all full stops with a space

EXAMPLE IN EDITOR
UppercasedText = Table.TransformColumnNames(#"Renamed Columns4", each Text.Upper( _ ) ),
    AddUnderScore = Table.TransformColumnNames(UppercasedText, each Text.Replace( _, ".", " " ))