# Journal

A personal journal with task tracking, kept by a single owner across their devices.

## Language

**Task**:
A unit of work the owner wants to do, with a status and a priority, kept in a Project. It may be placed in time by a Partial Date, past or future.
_Avoid_: Todo, item

**Project**:
A named collection of Tasks. Every Task belongs to exactly one Project, and a Subtask always belongs to the Project of its parent.
_Avoid_: List, area

**Inbox**:
The Project that always exists and that the owner cannot rename or delete. Tasks go there unless the owner picks another Project.
_Avoid_: Default project

**Subtask**:
A Task with a parent Task. Tasks nest up to four levels deep, counting a top-level Task as level 1.
_Avoid_: Child task, subitem

**Notebook**:
A named collection of Notes.
_Avoid_: Journal, folder

**Note**:
A Markdown entry in a Notebook, placed in time by a Partial Date.
_Avoid_: Entry, post

**Partial Date**:
A local wall-clock moment known only to a given precision: year, month, day, hour, or minute. It covers the whole period of its precision, so `2025-05` is all of May 2025, and it matches a date range when its period overlaps the range.
_Avoid_: Fuzzy date, approximate date

**Notes Timeline**:
The Notes of one Notebook, ordered newest first by the start of their Partial Date.
_Avoid_: Timeline, feed, history

**Client**:
An app that uses the API on behalf of the owner, such as the Android app or the web app.
_Avoid_: Consumer, frontend

**Device**:
One login of a Client by the owner with the master password, identified by its own token. Not the physical hardware: two Clients on one phone, or a second login from the same Client, are separate Devices.
_Avoid_: Session

### Weather

**Forecast**:
The predicted weather for one hour in a city, as the latest model run states it.
_Avoid_: Prediction, estimate

**Observed Weather**:
The weather that actually happened in one hour in a city, according to consolidated past data. It replaces the Forecast of that hour once available, even when the values match.
_Avoid_: Historical estimate, actual weather, archive

**City Timeline**:
The sequence of Stays that tells in which city the owner was at each hour. Hours before the first Stay have no city.
_Avoid_: Weather Timeline, location history, Timeline

**Stay**:
A stretch of the City Timeline in one city, from a full hour until the next Stay starts. Two consecutive Stays never share a city.
_Avoid_: Segment, city change, trip

**Day**:
The hours from one local midnight to the next as the owner lived them. The local date of an hour is read in the time zone of its city; an hour without a city uses the city where the owner is now, or UTC when there is none. A Day starts at the first hour whose local date is that date or later, and ends where the next Day starts, so every hour belongs to exactly one Day. A Day of travel gains or loses the hours of the time zone difference: longer after a move west, shorter after a move east.
_Avoid_: Calendar day, UTC day

### Agenda

**Calendar**:
A named collection of **Events** available to the connected Google account. The owner can show or hide its **Events** in Google Calendar.
_Avoid_: List

**Event**:
A timed or all-day commitment in one **Calendar**. It can be a one-time commitment or a recurring series.
_Avoid_: Appointment, meeting

**Occurrence**:
One scheduled realization of an **Event**. An occurrence in a recurring series keeps its original start as its identity within the series when it moves or is cancelled.
_Avoid_: Instance

**Google Connection**:
The link between the Journal and the Google account whose **Calendars** the owner can access through the Journal.
_Avoid_: Google account, integration
