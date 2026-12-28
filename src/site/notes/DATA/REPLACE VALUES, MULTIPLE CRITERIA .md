---
{"dg-publish":true,"permalink":"/data/replace-values-multiple-criteria/","tags":["Power_query","Data"],"noteIcon":"","created":"2026-07-10T11:12:49.770-04:00","updated":"2024-07-21T15:17:32.132-04:00","dg-note-properties":{"date_created":"2023-12-04 16:08","date_modified":"2024-03-01 19:43","tags":["Power_query","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

https://gorilla.bi/power-query/replace-values/ 

= Table.ReplaceValue(#"Added Custom",
each [Amount],
//each if [ConditionTrue] = "YES" then 0 else [Amount],
each if [id] = 1 and [First Name] = "joe" then 0 else [Amount],
Replacer.ReplaceValue,{"Amount"})