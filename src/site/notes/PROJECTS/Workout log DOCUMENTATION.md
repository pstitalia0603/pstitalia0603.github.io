---
{"dg-publish":true,"permalink":"/projects/workout-log-documentation/","tags":["portfolio","code","Projects","Obsidian"],"noteIcon":"","created":"2026-07-10T11:15:29.002-04:00","updated":"2024-07-21T17:41:00.787-04:00","dg-note-properties":{"date_created":"2024-02-03T15:54:00","date_modified":"2024-03-23 10:14","tags":["portfolio","code","Projects","Obsidian"],"date_completed":"2024-02-14T10:20:00"}}
---

# WORKOUT LOG DOCUMENTATION IN OBSIDIAN
#### Uses the following plugins:
BUTTONS
DATAVIEW
QUICKADD
HEATMAP


## PLAN
- Cut 250 calories a day for 1/2 lb a week
- Cut 500 calories a day  total for 1 lb a week

3500 calories / 7 days a week = 500 calories a day reduction

| Weight (lbs) | Weight (kg) | Height (in) | Height (m) | MPH | MPS  |
| ------------ | ----------- | ----------- | ---------- | --- | ---- |
| 120          | 63.49       | 62          | 1.57       | 3   | 1.34 |

---
## Pages / Structure
### [[TEMPLATES/Workout Template\|Workout Template]] (TEMPLATES/Workout Template)

![[Workout_Template.txt]]

---------------
### [[TRACK/Daily Workout Log\|DAILY WORKOUT LOG]] (TRACK/Daily Workout Log)


![[Daily Workout Log--TEXT.txt]]


--------------
#### Other notes added to: 
##### Daily notes
[[TEMPLATES/Daily\|Daily]]
##### Weekly notes
[[TEMPLATES/Weekly\|Weekly]]
##### FITNESS folder (FITNESS/LOGS/</Workout Template goes here/>)

## Necessary tools:
### 1) Button plugin setup 
```text
```button
name Add Exercise
type command
action QuickAdd: Add Exercise
color blue
```{ #button-8s0k}


### 2) dataviewjs
#### Workout Details for Week
```text
# Workout Details for the Week of `=dateformat((date(sow) - dur(1 d)), "yyyy-MM-dd")`
//display only the workouts where `date_created` falls within the Sunday to Saturday range of the week of `date_of_workout`
//`$=dv.current ().date_created` pulls frontmatter from page
function getStartOfWeek(date) {
    const dayOfWeek = date.getDay();
    const startOfWeek = new Date(date);
    startOfWeek.setDate(date.getDate() - dayOfWeek);
    return startOfWeek;
}

let startOfWeekDateCreated = new Date(dv.current().date_created); // Convert date_created to a Date object
startOfWeekDateCreated = getStartOfWeek(startOfWeekDateCreated); // Get the start of the week for date_created

let pages = dv.pages("#workouts")
              .where(b => {
                const startOfWeekDateWorkout = getStartOfWeek(new Date(b.date_of_workout));
                const sundayDateWorkout = new Date(startOfWeekDateWorkout);
                sundayDateWorkout.setDate(startOfWeekDateWorkout.getDate() + 6);

                return startOfWeekDateCreated >= startOfWeekDateWorkout && startOfWeekDateCreated <= sundayDateWorkout;
              }) // Filter workouts based on the week range
              .groupBy(b => b.date_of_workout); // Group by date_of_workout

for (let group of pages.sort(d => d.key, 'desc')) { 
    dv.header(6, group.key);
    dv.table(["File", "Exercise", "Weight_lbs", "Height_in", "MPH", "Duration_min", "Distance_mi"], 
        group.rows
            .sort(k => k.exercise, 'asc')
            .map(k => [k.file.link, k["exercise"], k["Weight_lbs"], k["Height_in"], k["MPH"], k["Duration_min"],k["Distance_mi"]]))
}
````

#### Workout Details for Week -- old
```text

# Workout Details for the Week of `=dateformat((date(sow) - dur(1 d)), "yyyy-MM-dd")`
```dataviewjs
let pages = dv.pages("#workouts").where(b => b.date_of_workout >= DateTime.now().minus({weeks:1})).groupBy(b => b.date_of_workout)

for (let group of pages.sort(d => d.key, 'desc')) { 
	dv.header(6, group.key);
	dv.table(["File", "Exercise", "Weight_lbs", "Height_in", "MPH", "Duration_min", "Distance_mi"], 
		group.rows
			.sort(k => k.exercise, 'asc')
			.map(k => [k.file.link, k["exercise"], k["Weight_lbs"], k["Height_in"], k["MPH"], k["Duration_min"],k["Distance_mi"]]))
}
```

### 3) dataview
#### Workout Totals for Week
```text
# Workout Totals for Week of `=dateformat((date(sow) - dur(1 d)), "yyyy-MM-dd")`
```dataview
TABLE
	date_of_workout as "Date", 
	Distance_mi as "Miles", 
	Duration_min as "Minutes", 
	Weight_lbs AS "lbs", 
	round((Weight_lbs / 2.205),2) as "kgs", 
	MPH, 
	round((MPH / 2.237),2) as "mps", 
	round((0.035*(Weight_lbs / 2.205))+(((MPH / 2.237)*(MPH / 2.237))/(Height_in / 39.37))*(0.029)*((Weight_lbs / 2.205)),2) as "Rate", 
	round((Duration_min)*((0.035*(Weight_lbs / 2.205))+(((MPH / 2.237)*(MPH / 2.237))/(Height_in / 39.37))*(0.029)*((Weight_lbs / 2.205))),2) as "Cal_Burned"
FROM "FITNESS/LOGS"
WHERE Weight_lbs != null and date_of_workout != null and date_of_workout >= date(sow)
```

#### Total Calories Burned for Week
```text
# Total Calories Burned for Week of `=dateformat((date(sow) - dur(1 d)), "yyyy-MM-dd")`
```dataview
Table without ID
sum(map(rows, (r) => default((round((r.Duration_min)*((0.035*(r.Weight_lbs / 2.205))+(((r.MPH / 2.237)*(r.MPH / 2.237))/(r.Height_in / 39.37))*(0.029)*((r.Weight_lbs / 2.205))),2)), 0))) as "Total Weekly Calories Burned",
3500-(sum(map(rows, (r) => default((round((r.Duration_min)*((0.035*(r.Weight_lbs / 2.205))+(((r.MPH / 2.237)*(r.MPH / 2.237))/(r.Height_in / 39.37))*(0.029)*((r.Weight_lbs / 2.205))),2)), 0))) )  as "Left for 1 Pound",
100-(((3500-(sum(map(rows, (r) => default((round((r.Duration_min)*((0.035*(r.Weight_lbs / 2.205))+(((r.MPH / 2.237)*(r.MPH / 2.237))/(r.Height_in / 39.37))*(0.029)*((r.Weight_lbs / 2.205))),2)), 0)))))/3500) *100) as "% Burned"
FROM "FITNESS/LOGS"
WHERE Weight_lbs != null and date_of_workout != null and date_of_workout >= date(sow)
GROUP BY true
```

#### Workout Totals for Year
```text 
# Workout Totals for 2024

```dataview
TABLE
	date_of_workout as "Date", 
	Distance_mi as "Miles", 
	Duration_min as "Minutes", 
	Weight_lbs AS "lbs", 
	round((Weight_lbs / 2.205),2) as "kgs", 
	MPH, 
	round((MPH / 2.237),2) as "mps", 
	round((0.035*(Weight_lbs / 2.205))+(((MPH / 2.237)*(MPH / 2.237))/(Height_in / 39.37))*(0.029)*((Weight_lbs / 2.205)),2) as "Rate", 
	round((Duration_min)*((0.035*(Weight_lbs / 2.205))+(((MPH / 2.237)*(MPH / 2.237))/(Height_in / 39.37))*(0.029)*((Weight_lbs / 2.205))),2) as "Calories Burned"
FROM "FITNESS/LOGS"
WHERE Weight_lbs != null and date_of_workout != null and date_of_workout.year = 2024
```

#### Workout Stats for Year
```text
# Workout Stats for 2024 (Weight)
```dataview
TABLE WITHOUT ID 
Workouts, TotalW, AvgW, MinW, MaxW 
FROM "FITNESS/LOGS" 
WHERE Weight_lbs != null and date_of_workout.year = 2024
GROUP BY "" 
FLATTEN length(rows.Weight_lbs) as Workouts 
FLATTEN round(sum(rows.Weight_lbs),2) as TotalW 
FLATTEN round((TotalW / Workouts),2) as AvgW 
FLATTEN min(rows.Weight_lbs) as MinW 
FLATTEN max(rows.Weight_lbs) as MaxW
```


### 4) **Quick add Plugin 
#### Setup -- FILE NAME: change to FITNESS/LOGS/{{DATE}} {{VALUE}}**

![Pasted image 20240214094250.png\|500](/img/user/vault/attachments/Pasted%20image%2020240214094250.png)

### 5) Heatmap Calendar
```text
```dataviewjs

dv.span("**🏋️ Workouts 🏋️**")

const hue1 = 13 //red
const hue2 = 132 //green

const calendarData = {
    year: 2024,
    intensityScaleStart: 1,
    intensityScaleEnd: 120,
    colors: {   // optional, defaults to green
        red2greenX21: [
            `hsl(${hue1}, 100%, 37%)`,     // 1 - darkest red (worst)
            `hsl(${hue1}, 100%, 50%)`,     // 2 - 
            `hsl(${hue1}, 100%, 60%)`,     // 3 - 
            `hsl(${hue1}, 100%, 77%)`,     // 4 - lightest red
            `hsl(0, 0%, 80%)`,             // 5 - gray (neutral)
            `hsl(${hue2*0.7}, 70%, 72%)`,  // 6 - lightest green
            `hsl(${hue2*0.85}, 43%, 56%)`, // 7 - 
            `hsl(${hue2}, 49%, 36%)`,      // 8 - 
            `hsl(${hue2}, 59%, 24%)`,      // 9 - darkest green (best)
        ],
    },
    entries: []
}

for(let page of dv.pages('"FITNESS/LOGS"').where(p=>p.Duration_min)){
const extractedDateFromFile = page.file.name.split(" ")[0]
    calendarData.entries.push({
        //date: page.file.frontmatter.date_of_workout,
        date: extractedDateFromFile,
        intensity: page.Duration_min,
        //content: await dv.span(`[](${page.file.name})`),
        content: dv.span(`[[${page.file.name}|]]`),
    })
       
}

renderHeatmapCalendar(this.container, calendarData)
```
```
```

#### heatmap calendar fix-- the code needed to make hover work
```text
const extractedDateFromFile = page.file.name.split(" ")[0] // code needed to extract date from title
```

---
## TODO

- [x] workout totals by week, add up total calories burned (-3500 to equal 1 lb) 🛫 2024-01-17 ✅ 2024-02-03
- [x] Fix Heatmaps? Need more data? Date issue -->  ~~page.file.frontmatter.date_of_workout~~ ✅ 2024-01-21 
	- [x] https://blacksmithgu.github.io/obsidian-dataview/annotation/metadata-page ✅ 2024-02-03
	- [x] https://github.com/Richardsl/heatmap-calendar-obsidian/issues/38s/ ✅ 2024-02-03 - this is the fix!
- [x] research [[FITNESS/FITNESS_NOTES/BMR Calculator\|BMR Calculator]] ✅ 2024-02-06
- [x] https://forum.obsidian.md/t/dataview-multiply-two-fields-within-a-file-then-get-the-sum-for-all-files/49354 ✅ 2024-02-03
- [x] https://forum.obsidian.md/t/sum-the-integer-in-yaml-tag-within-two-files-into-dataview-table/61128 ✅ 2024-02-03
- [x] https://forum.obsidian.md/t/dataview-start-of-week/38746 date(sow) date(eow) ✅ 2024-02-03
- [x] https://forum.obsidian.md/t/summarizing-calculated-values/61675/2 sum(map, (r)) ✅ 2024-02-03

## NOTES
- [x] Error in how Week Numbers are processed - Start of week defaults to Monday, not Sunday https://github.com/liamcain/obsidian-periodic-notes/issues/95 ; https://github.com/liamcain/obsidian-calendar-plugin/issues/222 ; https://github.com/liamcain/obsidian-calendar-ui/blob/master/src/utils.ts#L42 ✅ 2024-02-05
- [x] Change to ISO WW https://github.com/liamcain/obsidian-periodic-notes/issues/55 ; https://github.com/liamcain/obsidian-periodic-notes/issues/17 ✅ 2024-02-09
- [x] fix daily workout log to show all workouts within that week (week number?) 🛫 2024-02-06 ✅ 2024-02-09
	- [x] added property weekNum --> 06 ✅ 2024-02-09
	- [x] ``=dateformat(this.date_of_workout,"W")` ✅ 2024-02-09
	- [x] WHERE dateformat(date_of_workout,"W") = weekNum ✅ 2024-02-09
	- [x] https://forum.obsidian.md/t/dataview-periodic-notes-render-different-week-numbers/49452 ✅ 2024-02-09
- [x] add different types of workouts? v2.0, if other types of workout that are measurable ✅ 2024-02-09
- [x] hhttps://forum.obsidian.md/t/show-all-notes-for-a-given-week/39052ttps://forum.obsidian.md/t/show-all-notes-for-a-given-week/39052 ✅ 2024-02-09
- [x] >date(file.name).year = 2024 AND date(file.name).weekyear = 30-1 ✅ 2024-02-09

---
## References & Inspiration
1) https://www.youtube.com/watch?v=KXtrzfJ-_IM; https://github.com/BugBoysWorld/obsidian-workout-log
2) [Calories burned per minute = (0.035 X body weight in kg) + ((Velocity in m/s ^ 2) / Height in m)) X (0.029) X (body weight in kg)](https://www.womanandhome.com/health-wellbeing/fitness/calories-burned-walking/)
3) THE MATH:
   
>[!tip] Convert Calories burned per minute
> [Calories burned per minute = (0.035 X body weight in kg) + ((Velocity in m/s ^ 2) / Height in m)) X (0.029) X (body weight in kg)](https://www.womanandhome.com/health-wellbeing/fitness/calories-burned-walking/)
>```mathpad
>(0.035*63.49)+((1.34^2)/(1.57))*(0.029)*(63.49)


>[!tip] Convert PACE (as minutes and seconds per minute) to mph
>Pace (mph) = 60 / (minutes + (seconds​ / 60))
>EXAMPLE: 20' 10" => 60 / 20.166 ==> 2.975 mph
>```mathpad​
>60 / (20 + (10/60))


