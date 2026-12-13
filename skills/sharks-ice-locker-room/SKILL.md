---
name: sharks-ice-locker-room
description: Find rink and locker-room assignments for hockey events.
version: 0.2.0
author: Bill Napier, Hermes Agent
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [hockey, rink, locker room, assignments]
    related_skills: []
---

# Hockey Rink and Locker-Room Lookup

Find the rink and locker-room assignment for a hockey game or practice listed on the Sharks Ice San Jose assignment page. The procedure is specific to that venue's public schedule; it does not require personal account access.

## When to Use

- Someone needs the rink and/or locker-room assignment for a Sharks Ice San Jose hockey event.
- The event date, approximate local start time, and at least one team name are known.

## Procedure

1. Open the public assignment page: `https://stats.sharksice.timetoscore.com/display-lr-assignments.php`.
2. Find a row matching the event's date, local time, and team name. For a game, check both teams and the matchup; use the league/category to distinguish a game from a practice when needed.
3. Read the rink and locker-room columns. The page lists separate locker-room values for the home and away teams; report the value corresponding to the requested team. Do not assume the first room value belongs to both teams.
4. Return the matching rink and room assignment. If multiple rows could match, ask for more identifying details. If no matching row is found, say so rather than guessing.

## Rink Names

The assignment page may list these Sharks Ice San Jose surfaces:

- San Jose Sharks
- San Jose Tech CU
- San Jose Black (E)
- San Jose Grey
- San Jose Orange (N)
- San Jose White (C)

## Output

State the event date/time, matched team or matchup, rink name, and that team's locker-room assignment. Clearly distinguish a game from a practice if the schedule does.

## Pitfalls

- Match date, local time, team, and matchup; team names alone may match multiple rows.
- Home and away teams can have different locker rooms.
- This is a live schedule. If the page is unavailable or the assignment is absent, report the limitation instead of inferring an assignment.

## Verification

Verify the selected row matches the event details and report the correct team's room, not merely the row's first room value.
