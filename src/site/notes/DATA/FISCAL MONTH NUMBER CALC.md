---
{"dg-publish":true,"permalink":"/data/fiscal-month-number-calc/","tags":["Power_bi","Data"],"noteIcon":"","created":"2026-07-10T11:13:00.638-04:00","updated":"2024-07-21T15:17:32.128-04:00","dg-note-properties":{"date_created":"2023-12-03 10:12","date_modified":"2024-03-01 19:43","tags":["Power_bi","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

POWER PIVOT DAX

FISCAL_MONTH_NUMBER
=if('Calendar'[Month Number]<7,'Calendar'[Month Number]+6,MOD('Calendar'[Month Number],7)+1)