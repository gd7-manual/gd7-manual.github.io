---
title: Quick Start
nav_order: 2
---

# Quick Start
{: .no_toc }

1. TOC
{:toc}

---
## Mounting
Mount the unit to a sturdy bracket with 4x M4 screws. Screws must go a minimum of 9mm into the housing to a MAX of 15mm into the housing. **Going longer can damage your device!**

Mount the rotary knob with 4x M4 screws - into housing 5mm max.

Download and print the dimensions to scale for a mounting template.

[Mounting drawing (PDF)](/assets/pdf/mounting.pdf){:target="_blank"}

## Wiring
Pinouts and wiring information found in [Connections](connections.html).

**Minimum connections required to operate the unit:**
1. 12v Power and Ground
2. CANH and CANL
3. 4 Encoder connections 

## Controls

Driven by one rotary encoder with a push button.

| Action | On a page | In the menu |
|---|---|---|
| **Turn** | Changes to the next or previous page | Navigate menu, change value |
| **Short press** | Lap timer start/lap (if enabled), dismiss warning | Select, confirm |
| **Long press** | Opens the menu | Go back, cancels edit without saving |
| **Double press** | Lap timer stop/reset (if set to Encoder) | — |

{: .tip }
If turning the knob moves the wrong way, flip **System → Encoder Direction Swap**.

## First power-up

All gauges will show `--` if no data is received.

To get live data on screen:
1. **Hold down the encoder button to open the menu**
2. **Navigate by turning and pushing the button**
3. **Set the CAN bit rate** - *Inputs/Outputs → CAN → Bit Rate*. (default 1 Mbit/s)
4. **Select ECU Protocol** - *Inputs/Outputs → CAN → ECU CAN → Protocol*. Reads all built in parameters that are present in the chosen CAN stream. See [Parameters](parameters.html#ecu-can) for details
5. **Set units** - *Data → Global Units* set all units for temperature, pressure etc in one go
6. **Edit pages & layouts** - *Manage Pages* from the top of the menu. See [Pages and widgets](pages.html)
7. **Set alert levels** - For each parameter you care about, set caution and warning levels under *Data → Parameters*. See [Parameters](parameters.html#alerts)

Once that works, you can back up your settings over Wi-fi. See [Wi-Fi Connect](wifi-connect.html#backing-up-your-settings).

