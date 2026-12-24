# HANDOFF — vent control logic

from: claude
date: 2026-12-19 17:45 UTC
handoff_event_uid: 2026-12-19T1745Z-claude-2b77
project: greenhouse-controller

SYNTHETIC DEMO DATA. Made-up project for testing The Board Lite. Not a real project.

## Goal
The owner wants the vent to open smoothly when it gets warm and not flap open and shut every minute.

## Done
- Servo wired on GPIO 18 and bench-tested (2026-12-19T1700Z-claude-9f30).
- Fan current checked: 0.2 A (2026-12-19T1630Z-claude-5e21).

## Not done / next step
1. Choose the hysteresis (my suggestion: open fully at 80 °F, close below 77 °F, 3 °F band) and confirm it with the owner.
2. Write the vent logic as pseudocode in docs/vent-logic-v01.md.

## Watch out
- The heater and the vent must never both be on; add an interlock.

## Sources
- docs/controller-design-v01.md, events above.
