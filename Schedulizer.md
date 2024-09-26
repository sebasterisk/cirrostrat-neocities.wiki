## about
Schedulizer is a time management tool catered for school students to track their class period start and end times. Initially designed to track schedules for my particular high school, it is now modular enough to support most (if not all) conventional and more-or-less predictable school schedules. With it, one can create their own class timetables and class lists, and watch as the seconds tick down until the bell rings. Or something. 

Schedulizer has support for:
* Multiple timetable profiles
* Period selectors
* Variable class lengths
* Fixed events
* Period type dependent start times
and much more!

## timetable schema
Timetables are stored in JSON files. Below is a template/example to get you started. Further on is an explanation of each property.
```json
{
  "meta":{
    "name":"NAME",
    "uniqueperiods": 8,
    "periodsaretyped": true,
    "types":["humanities", "stem"]
  },
  
  "profiles":[
    {
      "attr": {
        "name":"default",
        "len": 50,
        "range": 6,
        "typediff": [3,4],
        "bounds": ["08:00", "15:00"],
        "sets": {
          "A": [1,2,3,4,5,6],
          "B": [7,8,1,2,3,4]
        }
      },
      
      "times":[
        "08:15",
        "09:10",
        {
          "stem": "10:05",
          "humanities": "10:40"
        },
        {
          "stem": "11:35",
          "humanities": "12:10"
        },
        "13:05",
        "14:05"
      ],

      "fixed":[
        {
          "name": "Forum",
          "time": "15:00",
          "len": 30
        }
      ]
    }
  ]
}
```
| Property         | Explanation      |
|------------------|------------------|
|`meta`|overhead data specific to this timetable |
|> `name`|the name of this timetable|
|> `uniqueperiods`|the exact amount of unique periods the timetable supports|
|> `periodsaretyped`|set to true if periods change the start time depending on its type|
|> `types`|the array of period types the timetable should expect|
|`profiles`|the array of objects containing a unique timetable profile|
|> `attr`|attributes specific to the timetable profile|
|>> `name`|the name of the profile|
|>> `len`|in minutes, how long each period should be|
|>> `range`|how many periods out of `uniqueperiods` are being used in this profile|
|>> `typediff`|an array containing a __1-based__ index of the periods that are affected by a change in start time based on type|
|>> `bounds`|an array consisting of two strings representing the start and end times of the profile, formatted in 24 hour time `00:00` to `23:59`|
|> `times`|array of each period start time, whose length should be the `range` of the profile. values can either be a time string, or if the period start time is affected by type in `typediff`, an object consisting of keys named after types, and time string values.|
|> `fixed`|an optional array of events that have a fixed time. each value should be an object with values as shown|

> [!IMPORTANT]
> Your class list JSON __must__ have the same exact amount of periods and class types as the timetable in order to avoid errors.