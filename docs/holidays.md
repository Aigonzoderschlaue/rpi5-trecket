# Hamburg school holidays (ICS)

We will hide the **Stundenplan** tile when today is a holiday / non-school day.

## Plan
- Use a configurable **ICS URL** for Hamburg school holidays.
- Cache + parse events (all-day events) and derive a `isSchoolDay(date)` function.

## Config needed
- `HOLIDAYS_ICS_URL` (Hamburg)
- `STUNDENPLAN_CALENDAR_NAME` (exact Apple Calendar name)

## Note
We need a reliable ICS source. Luca can provide a link (preferred) or we choose one and pin it.
