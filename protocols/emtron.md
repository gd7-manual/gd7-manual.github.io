---
title: Emtron
parent: ECU Protocols
nav_order: 5
---

# Emtron
{: .no_toc }

**Base ID** default: 0x4E2 (1250)

**ID Range** default: 0x4E2 - 0x4EB (1250–1259)

In EMTune, set a transmit channel on the bus the dash is wired to to **Pre-defined Transmit Set 1**, at address 1250.

---

## Parameters

| Parameter | Received | CAN ID | Notes |
|---|:---:|---|---|
| Ambient Temp | — | | |
| Baro Press | ✓ | 0x4E8 | |
| Battery | ✓ | 0x4E3 | |
| Boost | — | | Default Math (MAP − Baro Press) |
| Brake Press | — | | |
| Coolant Press | ✓ | 0x4E5 | |
| Cut | ✓ | 0x4E9 | Ignition cut level |
| Diff Oil Temp | — | | |
| EMAP | ✓ | 0x4E5 | Exhaust pressure |
| Fuel Flow | — | | |
| Fuel Level | — | | |
| Fuel Press | ✓ | 0x4E4 | |
| Fuel Temp | ✓ | 0x4E4 | |
| Gear | ✓ | 0x4E3 | |
| Gear Oil Temp | — | | |
| IAT | ✓ | 0x4E2 | |
| Ign Angle | ✓ | 0x4E8 | |
| Inj Duty | ✓ | 0x4E8 | |
| Knock | — | | |
| Lambda | ✓ | 0x4E6 | Lambda 1 |
| Lateral G | ✓ | 0x4EA | Default: internal IMU |
| Long G | ✓ | 0x4EA | Default: internal IMU |
| MAP | ✓ | 0x4E2 | |
| Oil Press | ✓ | 0x4E4 | |
| Oil Temp | ✓ | 0x4E4 | |
| RPM | ✓ | 0x4E2 | |
| Speed | ✓ | 0x4E6 | Drive speed |
| Steering Angle | — | | |
| Target Boost | — | | |
| Target Lambda | ✓ | 0x4E6 | |
| TPS | ✓ | 0x4E3 | |
| Turbo Speed | — | | |
| Water Temp | ✓ | 0x4E2 | |

## Status flags

Transmit Set 1 has no status bits, so no flags are received. Flags can still come from a digital input, a parameter or a Custom CAN bit: see [Status flags](/status-flags.html).
