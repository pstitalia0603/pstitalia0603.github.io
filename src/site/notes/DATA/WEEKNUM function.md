---
{"dg-publish":true,"permalink":"/data/weeknum-function/","tags":["Excel","Data"],"noteIcon":"","created":"2026-07-10T11:13:01.235-04:00","updated":"2024-07-21T15:17:32.132-04:00","dg-note-properties":{"date_created":"2023-12-03T10:12:00","date_modified":"2023-12-03T19:44:00","tags":["Excel","Data"]}}
---

[[DATA/BI and PQ DATA TIPS AND TRICKS\|BI and PQ DATA TIPS AND TRICKS]]

# [Excel WEEKNUM function – convert week number to date and vice versa](https://www.ablebits.com/office-addins-blog/excel-weeknum-function-convert-week-number-date/)

## Excel WEEKNUM formulas to convert date to week number (from 1 to 54)

The following screenshot demonstrates how you can get week numbers from dates with the simplest `=WEEKNUM(A2)` formula:  
![A WEEKNUM formula to convert date to week number](https://cdn.ablebits.com/_img-blog/weeknum/excel-weeknum-function.png "A WEEKNUM formula to convert date to week number")

## How to convert week number to date in Excel

=DATE(A2, 1, -2) - WEEKDAY(DATE(A2, 1, 3)) + B2 * 7

Where A2 is the year and B2 is the week number.

Please note that the formula returns the date as a serial number, and to have it displayed as a date, you need to format the cell accordingly. You can find the detailed instructions in [Changing date format in Excel](https://www.ablebits.com/office-addins-blog/change-date-format-excel/#change-date-format). And here is the result returned by the formula:  
![Excel formula to convert a week number to a date](https://cdn.ablebits.com/_img-blog/weeknum/excel-week-to-date-formula.png "Excel formula to convert a week number to a date")

