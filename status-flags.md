---
title: Status flags
nav_order: 4.1
---

# Status flags
{: .no_toc }

A **status flag** is an on/off indicator, such as Fan, Launch, Low Fuel or Turn L. Flags show in the status bar and on status tiles, and can drive warnings, digital outputs and screen dimming.

1. TOC
{:toc}

---

## Built-in and custom flags

The dash has **24 built-in flags** and **4 custom slots**. All of them are under *Data → Status Flags*.

Built-in flags:

| Aircon   | Fan       | Launch   | PDM     |
| Anti-Lag | Fuel Pump | Lights   | Starter |
| CAN      | Hi Boost  | Logging  | Stop Sw |
| Dash     | IC Spray  | Low Fuel | Turn L  |
| ECU      | Ign Sw    | Neutral  | Turn R  |
| E-Stop   | Knock     | Oil Lvl  | VVL     |

Custom slots are named Custom 1 to 4 until set up. Each flag's page has:

| Setting | Meaning |
|---|---|
| **Name** | Up to 9 characters |
| **Display Type** | How the flag looks when on (see below) |
| **Source** | Where the on/off state comes from |

## Display type
Indicates the severity of the item.

| Display Type | When off | When on |
|---|---|---|
| **Advisory** | Dim | Green |
| **Warning** | Neutral | Red |
| **Background** | Hidden or very dim | Subtle highlight |

## Source

| Source | Used for | Settings |
|---|---|---|
| **Off** | Not used, the flag stays off. | |
| **Internal** | Internal checks of CAN, PDM and Dash status. | |
| **ECU CAN** | A status bit from the ECU, using the selected protocol | |
| **Custom CAN** | Any single bit in a CAN message | CAN ID, Start Bit |
| **PDM** | The state of a PDM channel | Device, Channel |
| **Condition** | A parameter compared with a level, such as Oil Temp > 120 | Parameter, Compare, Threshold |
| **Digital In** | A switch on one of the dash's digital inputs | Channel (1–4), Active (High or Low) |

The flags each ECU sends are listed on its page under [ECU Protocols](/protocols/ecu-protocols.html). Selecting a protocol sets those flags to **ECU CAN**.

### Custom CAN

**Start Bit** uses DBC numbering: byte × 8 + bit within the byte. The flag is on while that bit is 1.

### Condition

The flag is on while the comparison is true. Compare can be `<`, `<=`, `=`, `>=` or `>`. The threshold is in the parameter's current unit.

{: .note }
Threshold is not rescaled when the parameter's unit changes. I.e a threshold set as 212 °F will be 212 °C when the unit changes. This is for status flags only, and is planned to be fixed in future.

### Digital In

**Active High** turns the flag on when the input is high. Use **Active Low** for a switch to ground. See [Digital Inputs](/connections.html#digital-inputs) for wiring.

## Internal flags

| Flag | On when |
|---|---|
| **CAN** | CAN data is being received |
| **PDM** | A PDM reports a fault on any channel |
| **Dash** | Something inside the dash isn't working, such as the analog input chip, IMU or CAN controller, or the dash restarted after a crash. *System → Status* lists each item. |

## Where flags are used

- **Status bar**: up to 9 slots, set under *Display → Status Bar*. The default slots are ECU, CAN, Fan, Knock, Low Fuel and Dash. **Turn Signals** adds arrows at each end, driven by Turn L and Turn R.
- **Warnings**: a warning slot can use a flag as its source. See [Warnings](/warnings.html).
- **Digital outputs**: an output can follow a flag. See [Inputs and outputs](/inputs-outputs.html).
- **Dimming**: the screen and LEDs dim while a chosen flag is on, by default Lights.


