---
title: MaxxECU
parent: ECU Protocols
nav_order: 2
---

# MaxxECU
{: .no_toc }

**Base ID** default: 0x520 (1312)

**ID Range** default: 0x520 - 0x540 (1312–1344)

In MaxxTuner, turn on the **default CAN protocol** output on the bus the dash is wired to.

---

## Parameters

| Parameter | Received | CAN ID | Notes |
|---|:---:|---|---|
| Ambient Temp | — | | |
| Baro Press | ✓ | 0x530 | |
| Battery | ✓ | 0x530 | |
| Boost | — | | Default Math (MAP − Baro Press) |
| Brake Press | — | | |
| Coolant Press | ✓ | 0x537 | |
| Cut | ✓ | 0x521 | Ignition cut |
| Diff Oil Temp | ✓ | 0x540 | |
| EMAP | — | | |
| Fuel Flow | — | | |
| Fuel Level | ✓ | 0x540 | Virtual fuel tank |
| Fuel Press | ✓ | 0x537 | Fuel pressure 1 |
| Fuel Temp | — | | |
| Gear | ✓ | 0x536 | |
| Gear Oil Temp | ✓ | 0x540 | Transmission temp |
| IAT | ✓ | 0x530 | |
| Ign Angle | ✓ | 0x521 | |
| Inj Duty | ✓ | 0x522 | |
| Knock | ✓ | 0x528 | Knock level, all cylinders peak |
| Lambda | ✓ | 0x520 | Lambda average |
| Lateral G | ✓ | 0x527 | Default: internal IMU |
| Long G | ✓ | 0x527 | Default: internal IMU |
| MAP | ✓ | 0x520 | |
| Oil Press | ✓ | 0x536 | |
| Oil Temp | ✓ | 0x536 | |
| RPM | ✓ | 0x520 | |
| Speed | ✓ | 0x522 | |
| Steering Angle | — | | |
| Target Boost | ✓ | 0x537 | |
| Target Lambda | ✓ | 0x527 | |
| TPS | ✓ | 0x520 | |
| Turbo Speed | — | | |
| Water Temp | ✓ | 0x530 | |

## Status flags

| Flag | Received | CAN ID | Notes |
|---|:---:|---|---|
| Aircon | ✓ | 0x526 | AC idle-up active |
| Anti-Lag | ✓ | 0x526 | Anti-lag active |
| ECU | — | | |
| E-Stop | — | | |
| Fan | — | | |
| Fuel Pump | — | | |
| Hi Boost | — | | |
| IC Spray | — | | |
| Ign Sw | — | | |
| Knock | ✓ | 0x526 | Knock detected |
| Launch | ✓ | 0x526 | Launch control active |
| Lights | — | | |
| Logging | ✓ | 0x526 | ECU is logging |
| Low Fuel | — | | Set from the Fuel Level parameter |
| Neutral | — | | |
| Oil Lvl | — | | |
| Starter | — | | |
| Stop Sw | ✓ | 0x526 | User cut active |
| Turn L | — | | |
| Turn R | — | | |
| VVL | — | | |
