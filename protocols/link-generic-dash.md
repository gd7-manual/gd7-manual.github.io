---
title: Link Generic Dash
parent: ECU Protocols
nav_order: 3
---

# Link Generic Dash
{: .no_toc }

**Base ID** default: 0x3E8 (1000)

**ID Range** default: 0x3E8 (1000) only. Link sends frames 0–13 on one ID, numbered by byte 0.

In PCLink, set a CAN channel to **Transmit Generic Dash** on the ID above.

---

## Parameters

| Parameter | Received | Frame | Notes |
|---|:---:|---|---|
| Ambient Temp | — | | |
| Baro Press | ✓ | 1 | |
| Battery | ✓ | 3 | |
| Boost | ✓ | 0 | MGP from the ECU |
| Brake Press | — | | |
| Coolant Press | — | | |
| Cut | — | | |
| Diff Oil Temp | — | | |
| EMAP | — | | |
| Fuel Flow | — | | |
| Fuel Level | — | | |
| Fuel Press | ✓ | 7 | |
| Fuel Temp | — | | |
| Gear | ✓ | 4 | |
| Gear Oil Temp | — | | |
| IAT | ✓ | 3 | |
| Ign Angle | ✓ | 4 | |
| Inj Duty | ✓ | 1 | |
| Knock | ✓ | 10 | Knock level 1, in Link's units, not dB |
| Lambda | ✓ | 6 | Lambda 1 |
| Lateral G | — | | Default: internal IMU |
| Long G | — | | Default: internal IMU |
| MAP | ✓ | 0 | |
| Oil Press | ✓ | 8 | |
| Oil Temp | ✓ | 8 | |
| RPM | ✓ | 0 | |
| Speed | ✓ | 8 | Left front wheel speed |
| Steering Angle | — | | |
| Target Boost | — | | |
| Target Lambda | — | | |
| TPS | ✓ | 1 | |
| Turbo Speed | — | | |
| Water Temp | ✓ | 2 | |

## Status flags

| Flag | Received | Frame | Notes |
|---|:---:|---|---|
| Aircon | — | | |
| Anti-Lag | ✓ | 12 | Anti-lag ignition cut |
| ECU | — | | |
| E-Stop | — | | |
| Fan | — | | |
| Fuel Pump | — | | |
| Hi Boost | — | | |
| IC Spray | — | | |
| Ign Sw | — | | |
| Knock | — | | |
| Launch | ✓ | 13 | Launch control active |
| Lights | — | | |
| Logging | — | | |
| Low Fuel | — | | Set from the Fuel Level parameter |
| Neutral | — | | |
| Oil Lvl | — | | |
| Starter | — | | |
| Stop Sw | — | | |
| Turn L | — | | |
| Turn R | — | | |
| VVL | — | | |
