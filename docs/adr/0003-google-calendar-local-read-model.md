# Read Google Calendar events from a local copy

The Journal keeps calendars and events from the connected Google account in Postgres so Clients can query past and future date ranges and future features can relate events to Tasks and Notes. Google Calendar confirms writes, and the API synchronizes its local copy and expands recurring series on reads. This adds synchronization and recurrence handling but keeps reads independent of Google API availability.
