---
name: daily-hockey-check
description: Find hockey events and rink assignments from user profiles.
version: 0.2.0
author: Bill Napier, Hermes Agent
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [hockey, calendar, rink, locker room, reminders]
    related_skills: [sharks-ice-locker-room]
---

# Daily Hockey Check

Find hockey activities on the current user's configured calendars, classify and deduplicate matching events, and look up rink/locker-room assignments when applicable. Personal teams, calendars, scan schedule, reminder timing, and delivery destinations must come from a local user profile or explicit configuration—not from this generic skill.

## When to Use

- A user asks for their daily hockey calendar check or wants upcoming hockey events summarized.
- A scheduled hockey-check job runs for a user with a configured personal hockey profile.

## Prerequisites

- Load the user's own profile skill before filtering events or scheduling personal reminders. Profile details should remain local and must not be published with this generic skill. Skill references do not auto-load skills: explicitly load the profile using `skill_view` or `/profile-name`, or chain `/daily-hockey-check /profile-name` in chat. For a scheduled run, ensure its prompt explicitly loads the profile and includes it in the job's loaded skills. If no profile is available, ask the user for teams, calendars, timezone, schedule, and reminder preferences; never reuse another user's profile.
- Use the calendar provider/account identified in that profile. If it specifies Composio, discover tools and invoke them through the documented Composio search + multi-execute flow; do not substitute an unrelated connector after a connection error.
- Use the profile's actual calendar IDs and timezone. Query the user's local-day window with correct RFC3339 offsets. Do not include unconfigured calendars.
- For scheduled runs, use the profile's scan time, reminder offset, and delivery destination. Do not assume these from this generic skill.

## Procedure

1. Load and follow the user's profile. Extract their hockey teams/activities, event search phrases, calendars, timezone, scan schedule, reminder offset, delivery destination, and relevant live schedule references.
2. Query each configured calendar for the requested local date or date range. Verify the calendar IDs and local-time bounds; normalize event timestamps to the profile timezone.
3. Search profile-specific terms plus general hockey terms. Filter events against the profile's teams and activities. Do not classify a generic event as a user's event without matching details.
4. Deduplicate mirrored event copies using stable event identity (such as game ID or iCalUID), matchup, date, and local start time.
5. Confirm game vs practice vs other activity using event details and a current authoritative schedule when available. Do not infer event type from a generic title alone.
6. For activities at Sharks Ice San Jose, load the `sharks-ice-locker-room` skill and match the live row by date, local time, and team/matchup. Report only the requested team's room. Do not invent a rink or locker-room assignment when there is no match.
7. For a recurring run, report genuine matching activities with local start times. If the user's profile requests a reminder before each applicable event, list existing reminders first, avoid duplicates, create one-shot reminders at the configured offset, and verify the names and due times by listing jobs again. If an offset is already past, perform the lookup immediately rather than scheduling in the past.
8. Treat an empty result as valid only after successful queries against every configured calendar with the correct local date window. Follow the user's profile for whether to report “no events” or remain silent.

## Output

For each matching activity, report event name, local date/time and timezone, event type, venue/rink, and locker-room assignment when verified. Distinguish unavailable or unlisted details from confirmed values. Mention checked empty dates for date-range requests when useful.

## Pitfalls

- Do not embed any user's teams, family names, account IDs, calendar IDs, delivery channel, or routine preferences in this public generic skill.
- Never fall back to a different user's profile or assume values when the profile is missing.
- Do not treat connection errors as empty calendar results, or empty results from the wrong calendars as proof there are no events.
- Confirm event type, timezone, matchup, and correct home/away locker room before reporting.
- The referenced locker-room skill is not automatically loaded by `related_skills`; explicitly load it when needed.

## Verification

- Confirm the user's profile was loaded and all configured calendars were queried successfully for the correct local date window.
- Verify every reported activity against live calendar output and the profile's teams/activities.
- Fetch the live rink/locker-room source before reporting an assignment.
- If reminders were created, list them and verify the intended event names and due times.
