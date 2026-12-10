---
title: Megasquirt MS3 / MS3X
parent: ECU Protocols
nav_order: 4
---

# Megasquirt MS3 / MS3X
{: .no_toc }

**Base ID** default: 0x5F0 (1520)

**ID Range** default: 0x5F0 - 0x625 (1520–1573). Each group is sent on base ID + group number.

In TunerStudio, under **CAN-bus/Testmodes → CAN Realtime Data Broadcasting**, turn broadcasting on, set the base ID and enable the groups in the tables below. You only need the groups for the parameters you use.

{: .note }
The MS3 default bit rate is 500k; the dash defaults to 1M. Set both the same.

---

## Parameters

| Parameter | Received | CAN ID | Group | Notes |
|---|:---:|---|---|---|
| Ambient Temp | — | | | |
| Baro Press | ✓ | 0x5F2 | 2 | |
| Battery | ✓ | 0x5F3 | 3 | |
| Boost | — | | | Default Math (MAP − Baro Press) |
| Brake Press | — | | | |
| Coolant Press | — | | | |
| Cut | — | | | |
| Diff Oil Temp | — | | | |
| EMAP | — | | | |
| Fuel Flow | ✓ | 0x624 | 52 | |
| Fuel Level | — | | | |
| Fuel Press | ✓ | 0x625 | 53 | Fuel pressure 1 |
| Fuel Temp | ✓ | 0x625 | 53 | Fuel temp 1 |
| Gear | ✓ | 0x611 | 33 | |
| Gear Oil Temp | — | | | |
| IAT | ✓ | 0x5F2 | 2 | |
| Ign Angle | ✓ | 0x5F1 | 1 | |
| Inj Duty | — | | | |
| Knock | — | | | |
| Lambda | ✓ | 0x60F | 31 | AFR 1 |
| Lateral G | — | | | Default: internal IMU |
| Long G | — | | | Default: internal IMU |
| MAP | ✓ | 0x5F2 | 2 | |
| Oil Press | — | | | See [Generic sensors](#generic-sensors) |
| Oil Temp | — | | | See [Generic sensors](#generic-sensors) |
| RPM | ✓ | 0x5F0 | 0 | |
| Speed | ✓ | 0x61A | 42 | VSS 1 |
| Steering Angle | — | | | |
| Target Boost | ✓ | 0x601 | 17 | Boost target 1 |
| Target Lambda | ✓ | 0x5F1 | 1 | AFR target 1 |
| TPS | ✓ | 0x5F3 | 3 | |
| Turbo Speed | — | | | |
| Water Temp | ✓ | 0x5F2 | 2 | |

## Status flags

MS3 sends no status flags the dash uses. Flags can still come from a digital input, a parameter or a Custom CAN bit: see [Status flags](/status-flags.html).

## Generic sensors

MS3 sends sensors wired to its generic inputs (oil pressure, oil temp …) as **sensors 1–16**. Which sensor is in which slot depends on your setup, so read them with a [Custom CAN](/parameters.html#custom-can) source.

Enable the group that holds the sensor:

| Sensors | Group | CAN ID |
|---|---|---|
| 1–4 | 13 | 0x5FD (1533) |
| 5–8 | 14 | 0x5FE (1534) |
| 9–12 | 15 | 0x5FF (1535) |
| 13–16 | 16 | 0x600 (1536) |

In the message, each sensor is 16-bit, **Big Endian** on, **Signed** on, multiplier 1, divider 100, in the order 1, 2, 3, 4 from byte 0: **Start Bit** 7, 23, 39 or 55, **Bit Length** 16.
