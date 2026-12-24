# Controller design v01
written_by: chatgpt, 2026-12-18

SYNTHETIC DEMO DATA. Made-up project for testing The Board Lite. Not a real project.

## Parts
- ESP32 DevKit
- 2 × DHT22 temperature/humidity sensor
- MG996R servo for the roof vent
- 1-channel 5 V relay module for a 1500 W heater (via its own thermostat cut-off)
- 12 V exhaust fan, switched by a logic-level MOSFET (IRLZ44N)

## Pin map
| Function | GPIO |
|---|---|
| DHT22 bench | 4 |
| DHT22 roof | 5 |
| Vent servo | 18 |
| Exhaust fan MOSFET | 25 |
| Heater relay | 26 |

## Control (first idea)
- Below 60 °F: heater on. Above 80 °F: vent open, fan on.
