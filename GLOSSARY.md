# Journal

A personal journal with task tracking, kept by a single owner across their devices.

## Language

Terms are grouped by module. Inside its own section a term can be used as written. Outside it, or when another module has a similar word, use the qualified name given here, such as Weather Day or Notes Timeline. A bare "Day" or "Timeline" is ambiguous and always wrong in specs, code, and docs.

### Shared

Terms used by more than one module.

**Client**:
An app that uses the API on behalf of the owner, such as the Android app or the web app.
_Avoid_: Consumer, frontend

**Device**:
One login of a Client by the owner with the master password, identified by its own token. Not the physical hardware: two Clients on one phone, or a second login from the same Client, are separate Devices.
_Avoid_: Session

**Partial Date**:
A local wall-clock moment known only to a given precision: year, month, day, hour, or minute. It covers the whole period of its precision, so `2025-05` is all of May 2025, and it matches a date range when its period overlaps the range. Tasks and Notes use it to be placed in time.
_Avoid_: Fuzzy date, approximate date

**Civil Date**:
A date written as `YYYY-MM-DD`, with no time of day and no time zone. It only names a day. Which hours belong to that day is up to each module: a Weather Day reads it in the time zone of each city, and an all-day Event in the Agenda keeps it as it is.
_Avoid_: Calendar day, calendar date, bare Day

### Tasks

**Task**:
A unit of work the owner wants to do, with a status and a priority, kept in a Project. It may be placed in time by a Partial Date, past or future.
_Avoid_: Todo, item

**Project**:
A named collection of Tasks. Every Task belongs to exactly one Project, and a Subtask always belongs to the Project of its parent.
_Avoid_: List, area, Notebook (Notes), Calendar (Agenda)

**Inbox**:
The Project that always exists and that the owner cannot rename or delete. Tasks go there unless the owner picks another Project.
_Avoid_: Default project

**Subtask**:
A Task with a parent Task. Tasks nest up to four levels deep, counting a top-level Task as level 1.
_Avoid_: Child task, subitem

### Notes

**Notebook**:
A named collection of Notes.
_Avoid_: Journal, folder, Project (Tasks)

**Note**:
A Markdown entry in a Notebook, placed in time by a Partial Date.
_Avoid_: Entry, post

**Notes Timeline**:
The Notes of one Notebook, ordered newest first by the start of their Partial Date. It is not the City Timeline of Weather.
_Avoid_: Timeline, feed, history, City Timeline (Weather)

### Weather

**Forecast**:
The predicted weather for one hour in a city, as the latest model run states it.
_Avoid_: Prediction, estimate

**Observed Weather**:
The weather that actually happened in one hour in a city, according to consolidated past data. It replaces the Forecast of that hour once available, even when the values match.
_Avoid_: Historical estimate, actual weather, archive

**City Timeline**:
The sequence of Stays that tells in which city the owner was at each hour. Hours before the first Stay have no city. It is not the Notes Timeline of Notes.
_Avoid_: Weather Timeline, location history, Timeline, Notes Timeline (Notes)

**Stay**:
A stretch of the City Timeline in one city, from a full hour until the next Stay starts. Two consecutive Stays never share a city.
_Avoid_: Segment, city change, trip

**Weather Day**:
The hours from one local midnight to the next as the owner lived them. The local date of an hour is read in the time zone of its city; an hour without a city uses the city where the owner is now, or UTC when there is none. A Weather Day starts at the first hour whose local date is that Civil Date or later, and ends where the next Weather Day starts, so every hour belongs to exactly one Weather Day. A Weather Day of travel gains or loses the hours of the time zone difference: longer after a move west, shorter after a move east. A Civil Date only names a Weather Day; it does not say which hours it has.
_Avoid_: Day, Calendar day, UTC day, Civil Date (Shared)

### Agenda

**Calendar**:
A named collection of **Events** available to the connected Google account. The owner can show or hide its **Events** in Google Calendar. It is not a calendar date: use Civil Date for that.
_Avoid_: List, calendar day, Project (Tasks)

**Event**:
A timed or all-day commitment in one **Calendar**. It can be a one-time commitment or a recurring series. An all-day Event is placed by Civil Dates, a timed Event by instants.
_Avoid_: Appointment, meeting

**Occurrence**:
One scheduled realization of an **Event**. An occurrence in a recurring series keeps its original start as its identity within the series when it moves or is cancelled.
_Avoid_: Instance

**Google Connection**:
The link between the Journal and the Google account whose **Calendars** the owner can access through the Journal.
_Avoid_: Google account, integration

### Rhythms

**Rhythm**:
A recurring practice that the owner tracks. Each **Rhythm** has its own ID, and multiple **Rhythms** can share a name.
_Avoid_: Habit, routine, Task (Tasks)

**Kind**:
The fixed way a **Rhythm** records practice. The four **Kinds** are **Check**, **Counter**, **Scale**, and **Tag**.
_Avoid_: Rhythm type, input type

**Check**:
A **Kind** that records whether the practice took place on a **Civil Date**.
_Avoid_: Checkbox, boolean

**Counter**:
A **Kind** that records a positive quantity in a fixed unit of measure on a **Civil Date**.
_Avoid_: Tally, numeric field

**Scale**:
A **Kind** that records one level from an ordered set on a **Civil Date**.
_Avoid_: Score, numeric rating

**Tag**:
A **Kind** that records **Marks** for one or more text or emoji values on a **Civil Date**.
_Avoid_: Category, label

**Direction**:
The rule that sets a **Target** as a minimum (`good`) or a maximum (`bad`). **Tag** always uses a minimum.
_Avoid_: Polarity, trend

**Rhythm Version**:
The configuration of a **Rhythm** that takes effect on a specific **Civil Date**.
_Avoid_: Revision, settings snapshot

**Target**:
The optional expected value for a **Rhythm** in a **Target Period**.
_Avoid_: Goal, quota

**Target Period**:
The interval for a **Target**. It can be one **Civil Date**, an ISO week, a calendar month, a calendar quarter, a calendar half-year, or a calendar year.
_Avoid_: Cadence, frequency

**Scheduled Days**:
A calendar rule that selects expected **Civil Dates** and adds a **Rhythm** to the daily list on those dates while it is active.
_Avoid_: Reminder, Target Period

**Rhythm Entry**:
The record of a **Rhythm** on a specific **Civil Date**. A **Client** can create or replace it.
_Avoid_: Entry, log, Occurrence (Agenda)

**Rhythm Note**:
A comment from the owner about a **Rhythm** on a specific **Civil Date**. It can exist independently of a **Rhythm Entry**.
_Avoid_: Note (Notes), entry comment

**Mark**:
One recorded occurrence of a **Tag** value. The same **Tag** value can have several **Marks** on one **Civil Date**.
_Avoid_: Tag value, selection

**Pause**:
An interval of **Civil Dates** during which a **Rhythm** is paused. The interval includes both its first and last **Civil Dates**.
_Avoid_: Suspension, End

**End**:
The first **Civil Date** of an interval during which a **Rhythm** is ended. Reactivation can close that interval.
_Avoid_: Deletion, Pause
