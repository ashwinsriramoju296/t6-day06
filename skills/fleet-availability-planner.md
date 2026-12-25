# Skill: Fleet Availability Planner

## Purpose

Help a charter or business jet operator keep every aircraft ready to fly.
The skill turns fleet data into a daily availability plan.

## Inputs

- Aircraft tail numbers and status.
- Maintenance logs and open faults.
- Crew schedules and duty limits.
- Booking requests for the next 72 hours.
- Weather and route data.

## Steps

1. Read open faults and rank by impact on availability.
2. Match each booking to an aircraft with a clean status.
3. Flag any aircraft that cannot fly in the next 24 hours.
4. Build a backup plan for every flight.
5. List crew gaps and propose swaps within duty limits.
6. Output a one page plan with risks and actions.

## Output

A short plan: ready aircraft, at risk aircraft, backup assignments, crew gaps, and actions.
No jargon. Short sentences.

## Notes

- Never invent a number. Use real fleet data.
- Never clone a voice. Text and light only.
- Buyer value first in any caption.