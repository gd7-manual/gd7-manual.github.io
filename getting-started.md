---
title: Getting started
nav_order: 2
---

# Getting started
{: .no_toc }

1. TOC
{:toc}

---

## Wiring

{: .todo }
Connector pinout, power and ground, CAN wiring and termination, and what to connect to the analog and digital inputs.

## Controls

Everything is driven by one rotary encoder with a push button.

| Action | On the dash | In the menu |
|---|---|---|
| **Turn** | Changes to the next or previous page | Moves between rows, or changes a value while you're editing it |
| **Short press** | Lap timer start/lap (if set to Encoder), or dismisses a warning | Selects a row, starts editing a value, confirms an edit |
| **Long press** (hold about half a second) | Opens the menu | Goes back a level; cancels an edit without saving |
| **Double press** | Lap timer stop/reset (if set to Encoder) | — |

{: .tip }
If turning the knob moves the wrong way, flip **System → Encoder Direction Swap**.

## First power-up

All gauges show `--` until data arrives. That's normal, and it's how the dash tells you a value isn't being received.

To get live data on screen:

1. **Set the CAN bit rate.** *Inputs/Outputs → CAN → Bit Rate*. It must match your ECU (default 1 Mbit/s).
2. **Choose your ECU.** *Inputs/Outputs → CAN → ECU CAN → Protocol*. This sets every built-in parameter your ECU sends to read from it. See [Parameters](parameters.html#ecu-can) for details.
3. **Set your units.** *Data → Global Units* sets speed, temperature, pressure, AFR, volume and fuel level units in one go.
4. **Lay out your pages.** *Manage Pages* from the top of the menu. See [Pages and widgets](pages.html).
5. **Set your alert levels.** For each parameter you care about, set caution and warning levels under *Data → Parameters*. See [Parameters](parameters.html#alerts).

Once that works, back up your settings. See [Wi-Fi Connect](wifi-connect.html#backing-up-your-settings).

## Checking the dash is healthy

*System → Status* shows one line for each part of the dash: analog inputs, IMU, CAN controller, settings storage and so on. Each line reads **OK**, **Starting**, **Not fitted** or names the fault. If the *Dash Fault* status flag comes on, look here first.
