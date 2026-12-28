---
{"dg-publish":true,"permalink":"/data/remove-duplicates/","tags":["Power_query","Data"],"noteIcon":"","created":"2026-07-10T11:12:52.904-04:00","updated":"2024-07-21T15:17:32.132-04:00","dg-note-properties":{"date_created":"2023-12-03 10:12","date_modified":"2024-03-01 19:44","tags":["Power_query","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

### Remove duplicates from an individual cell


=Text.Combine (List.Distinct(List.Transform (Text.Split([EMAIL],","),each Text.Trim(_))),", ")