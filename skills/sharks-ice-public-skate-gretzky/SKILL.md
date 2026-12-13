---
name: sharks-ice-public-skate-gretzky
description: Find public skate and Gretzky Hour sessions by date.
version: 0.2.0
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [ice skating, public skate, Gretzky Hour, schedules]
    related_skills: [sharks-ice-locker-room]
---

# Public Skate and Gretzky Hour Schedule Lookup

Find publicly listed public-skate and Gretzky Hour sessions at Sharks Ice San Jose for a requested date or date range. This skill reads public listings only; it does not register participants or interact with accounts.

## When to Use

- Someone asks for public-skate and/or Gretzky Hour session times at Sharks Ice San Jose.
- Accept natural-language dates and interpret them in the user's local timezone. For a request like “this week,” use the Sunday–Saturday week containing the relevant date and check each date individually.

## Procedure

1. Build the DaySmart event-registration URL for the date and activity:
   - Public skate: `https://apps.daysmartrecreation.com/dash/x/sharks/event-registration?date=YYYY-MM-DD&facility_ids=1&sport_ids=31`
   - Gretzky Hour: `https://apps.daysmartrecreation.com/dash/x/sharks/event-registration?date=YYYY-MM-DD&facility_ids=1&sport_ids=32`
2. Open each requested URL in a browser. This is a JavaScript application; wait for the page to render before reading it. For a date range, check the exact URL for each date and requested activity.
3. Confirm the selected date and activity filter. Read the rendered listings and report the displayed session name, local time, price, availability/capacity, and facility when shown.
4. If the requested date's sessions are not visible, select that date in the page or reopen the exact date URL and inspect again. Do not use nearby-date listings or calendar counts as evidence for the selected date.
5. If nothing is listed, say so. If the page is unavailable, blocked, or fails to render, report that rather than inferring a schedule.

## Output

Group results under **Public skate** and **Gretzky Hour** when both were requested. Include the checked date in each heading. For date ranges, explicitly state dates with no matching listing. Note when price, availability, or another requested detail is not displayed.

## Pitfalls

- Activity filters are distinct: `sport_ids=31` is public skate; `sport_ids=32` is Gretzky Hour. `facility_ids=1` selects Sharks Ice San Jose.
- The initial page may be blank while the app loads; wait before concluding that no sessions are listed.
- A calendar may show surrounding dates. Verify every reported session belongs to the selected date.
- Do not infer registration availability unless the listing explicitly shows it.

## Verification

Before reporting, confirm that the browser is on the requested ISO date with the correct activity filter, and that each reported detail came from the rendered listing for that date.
