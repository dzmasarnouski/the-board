# CURRENT STATE v01
written_by: claude, 2026-12-20
covers_through_uid: 2026-12-19T1745Z-claude-2b77

SYNTHETIC DEMO DATA. Made-up project for testing The Board Lite. Not a real project.

## Projects
- **greenhouse-controller** (active): ESP32 keeps the greenhouse at 60–80 °F with a roof vent and a heater. See 03-PROJECTS/greenhouse-controller/PROJECT.md.

## Now
- Sensors: two DHT22 (owner decision 2026-12-18T1420Z-chatgpt-7b02).
- Pin map: see docs/controller-design-v01.md.
- Exhaust fan draws 0.2 A (corrected, 2026-12-19T1630Z-claude-5e21).
- Vent servo bench test passed.

## Open
- Vent control logic: handoff from Claude, 05-HANDOFF/HANDOFF-20261219-claude-vent-logic-v01.md.

## Next
- Whoever picks up the handoff: choose hysteresis, write the vent logic.
