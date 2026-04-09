# Architecture (draft)

## Why Mac-first
Apple Calendar access is easiest on macOS (permissions + local data). We can iterate quickly.

## Components
- **Dashboard UI**: single-page web app (fullscreen in a browser)
- **Local service** (optional): provides calendar + status data via HTTP/WebSocket

## Data sources
- Apple Calendar: macOS Calendar access (later: CalDAV/iCloud)
- Hamburg school holidays: holiday calendar feed or static dataset (TBD)
- Weather station: local source (TBD) + Weather Underground fallback (TBD)

