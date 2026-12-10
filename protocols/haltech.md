---
title: Haltech
parent: ECU Protocols
nav_order: 1
---

# Haltech
{: .no_toc }

**Base ID** default: 0x360 (864)

**ID Range** default: 0x360 - 0x477 (864–1143)

**Not all ECU's will send all of the data below.** If it is not recieved, check the ECU manual to verify output. Any parameter can be mapped to a custom CAN frame if the output is wrong.

---

## Parameters

| Parameter | Received | CAN ID | Notes |
|---|:---:|---|---|
| Ambient Temp | ✓ | 0x376 | |
| Baro Press | ✓ | 0x372 | |
| Battery | ✓ | 0x372 | |
| Boost | — | | Default Math (MAP − Baro Press) |
| Brake Press | ✓ | 0x36B | Gauge pressure |
| Coolant Press | ✓ | 0x360 | Gauge pressure |
| Cut | ✓ | 0x477 | |
| Diff Oil Temp | ✓ | 0x3E1 | |
| EMAP | ✓ | 0x471 | |
| Fuel Flow | ✓ | 0x371 | |
| Fuel Level | ✓ | 0x3E2 | |
| Fuel Press | ✓ | 0x361 | Gauge pressure |
| Fuel Temp | ✓ | 0x3E0 | |
| Gear | ✓ | 0x470 | |
| Gear Oil Temp | ✓ | 0x3E1 | |
| IAT | ✓ | 0x3E0 | |
| Ign Angle | ✓ | 0x362 | |
| Inj Duty | ✓ | 0x362 | Stage 1 |
| Knock | ✓ | 0x36A | Knock level 1 |
| Lambda | ✓ | 0x368 | Lambda 1 |
| Lateral G | ✓ | 0x36B | Default: internal IMU |
| Long G | ✓ | 0x36E | Default: internal IMU |
| MAP | ✓ | 0x360 | |
| Oil Press | ✓ | 0x361 | Gauge pressure |
| Oil Temp | ✓ | 0x3E0 | |
| RPM | ✓ | 0x360 | |
| Speed | ✓ | 0x370 | |
| Steering Angle | ✓ | 0x3E5 | |
| Target Boost | ✓ | 0x372 | |
| Target Lambda | ✓ | 0x3E9 | |
| TPS | ✓ | 0x360 | |
| Turbo Speed | ✓ | 0x36B | |
| Water Temp | ✓ | 0x3E0 | |

## Status flags

| Flag | Received | CAN ID | Notes |
|---|:---:|---|---|
| Aircon | ✓ | 0x3E4 | Aircon request |
| Anti-Lag | — | | |
| ECU | ✓ | 0x3E4 | Check engine light |
| E-Stop | — | | |
| Fan | ✓ | 0x3E4 | Thermofan 1 |
| Fuel Pump | — | | |
| Hi Boost | — | | |
| IC Spray | — | | |
| Ign Sw | ✓ | 0x3E5 | Ignition switch |
| Knock | — | | |
| Launch | ✓ | 0x3E4 | Launch control active |
| Lights | — | | |
| Logging | — | | |
| Low Fuel | — | | Set from the Fuel Level parameter |
| Neutral | ✓ | 0x3E4 | Neutral switch |
| Oil Lvl | — | | |
| Starter | — | | |
| Stop Sw | — | | |
| Turn L | — | | |
| Turn R | — | | |
| VVL | — | | |
