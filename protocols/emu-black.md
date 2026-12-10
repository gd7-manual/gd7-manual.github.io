---
title: ECUMaster EMU Black
parent: ECU Protocols
nav_order: 6
---

# ECUMaster EMU Black
{: .no_toc }

**Base ID** default: 0x600 (1536)

**ID Range** default: 0x600 - 0x607 (1536–1543)

In the EMU Black client, turn on the **EMU CAN stream** in the CAN bus settings.

---

## Parameters

| Parameter | Received | CAN ID | Notes |
|---|:---:|---|---|
| Ambient Temp | — | | |
| Baro Press | ✓ | 0x602 | |
| Battery | ✓ | 0x604 | |
| Boost | — | | Default Math (MAP − Baro Press) |
| Brake Press | — | | |
| Coolant Press | — | | |
| Cut | — | | |
| Diff Oil Temp | — | | |
| EMAP | — | | |
| Fuel Flow | — | | |
| Fuel Level | — | | |
| Fuel Press | ✓ | 0x602 | |
| Fuel Temp | — | | |
| Gear | ✓ | 0x604 | |
| Gear Oil Temp | — | | |
| IAT | ✓ | 0x600 | |
| Ign Angle | ✓ | 0x603 | |
| Inj Duty | — | | |
| Knock | — | | |
| Lambda | ✓ | 0x603 | |
| Lateral G | — | | Default: internal IMU |
| Long G | — | | Default: internal IMU |
| MAP | ✓ | 0x600 | |
| Oil Press | ✓ | 0x602 | |
| Oil Temp | ✓ | 0x602 | |
| RPM | ✓ | 0x600 | |
| Speed | ✓ | 0x602 | |
| Steering Angle | — | | |
| Target Boost | ✓ | 0x607 | |
| Target Lambda | ✓ | 0x607 | |
| TPS | ✓ | 0x600 | |
| Turbo Speed | — | | |
| Water Temp | ✓ | 0x602 | |

## Status flags

| Flag | Received | CAN ID | Notes |
|---|:---:|---|---|
| Aircon | ✓ | 0x606 | AC clutch |
| Anti-Lag | ✓ | 0x604 | ALS active |
| ECU | ✓ | 0x604 | Error alarm |
| E-Stop | — | | |
| Fan | ✓ | 0x606 | Cooling fan |
| Fuel Pump | ✓ | 0x606 | Fuel pump |
| Hi Boost | — | | |
| IC Spray | — | | |
| Ign Sw | — | | |
| Knock | ✓ | 0x604 | Knocking |
| Launch | ✓ | 0x604 | Launch control active |
| Lights | — | | |
| Logging | — | | |
| Low Fuel | — | | Set from the Fuel Level parameter |
| Neutral | — | | |
| Oil Lvl | — | | |
| Starter | ✓ | 0x606 | Starter request |
| Stop Sw | — | | |
| Turn L | — | | |
| Turn R | — | | |
| VVL | — | | |
