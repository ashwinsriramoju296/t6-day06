# Skill: Crew Route Optimizer

## Purpose

Help a superyacht operator plan routes and crew so the vessel stays on schedule.
The skill balances fuel, weather, and crew rest.

## Inputs

- Vessel position and planned route.
- Weather and sea state forecasts.
- Crew roster and rest rules.
- Port bookings and berth slots.
- Fuel and supply levels.

## Steps

1. Read the planned route and split it into legs.
2. Check each leg against weather and sea state.
3. Adjust speed and timing to save fuel where safe.
4. Match crew to legs within rest rules.
5. Flag ports with berth or supply risk.
6. Output a route plan with crew assignments and risks.

## Output

A short plan: legs, timings, crew, fuel notes, and risks. Plain English.

## Notes

- Never invent a number. Use real route and weather data.
- Never clone a voice. Text and light only.
- Buyer value first in any caption.