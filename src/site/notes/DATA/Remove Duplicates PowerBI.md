---
{"dg-publish":true,"permalink":"/data/remove-duplicates-power-bi/","tags":["dax","Power_bi","Data"],"noteIcon":"","created":"2026-07-10T11:12:49.764-04:00","updated":"2024-07-21T15:17:32.132-04:00","dg-note-properties":{"date_created":"2023-12-03 10:12","date_modified":"2024-03-01 19:44","tags":["dax","Power_bi","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

remove duplicates from an individual cell PowerBi


=Text.Combine (List.Distinct(List.Transform (Text.Split([EMAIL],","),each Text.Trim(_))),", ")