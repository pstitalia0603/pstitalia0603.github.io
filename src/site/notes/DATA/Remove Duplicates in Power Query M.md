---
{"dg-publish":true,"permalink":"/data/remove-duplicates-in-power-query-m/","tags":["Power_query","Data"],"noteIcon":"","created":"2026-07-10T11:12:52.003-04:00","updated":"2024-07-21T15:17:32.132-04:00","dg-note-properties":{"date_created":"2023-12-04 16:08","date_modified":"2024-03-01 19:43","tags":["Power_query","Data"]}}
---


[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

# [How to Remove Duplicates in Power Query M (Complete Guide)](https://gorilla.bi/power-query/removing-duplicates/)

## Basics for Removing Duplicates

So, how can you remove duplicates using the Power Query Editor? Under the hood, the operation uses the [Table.Distinct](https://powerquery.how/table-distinct/) function to remove duplicates. The syntax for the function is as follows:

```
= Table.Distinct(
    table as table, 
    optional equationCriteria as any
   )
```

