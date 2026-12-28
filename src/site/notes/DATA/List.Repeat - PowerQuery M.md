---
{"dg-publish":true,"permalink":"/data/list-repeat-power-query-m/","tags":["Data","Power_query"],"noteIcon":"","created":"2026-07-10T11:12:55.251-04:00","updated":"2024-07-21T15:17:32.128-04:00","dg-note-properties":{"tags":["Data","Power_query"],"date_created":"2024-03-14T13:47:00","date_modified":"2024-03-14 13:48"}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

# [List.Repeat - PowerQuery M](https://learn.microsoft.com/en-us/powerquery-m/list-repeat)

## List.Repeat

```
List.Repeat( { [col1] }, [col2] )
```

This produces a column with a list in each row where the elements of the list are `[col1]` listed `[col2]` number of times.


## Syntax

List.Repeat(**list** as list, **count** as number) as list

## About

Returns a list that is `count` repetitions of the original list, `list`.

## Example 1

Create a list that has {1, 2} repeated 3 times.

**Usage**

```
List.Repeat({1, 2}, 3)
```

**Output**

`{1, 2, 1, 2, 1, 2}`

---


