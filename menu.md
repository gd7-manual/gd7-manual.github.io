---
title: Menu reference
nav_order: 4
---

# Menu reference
{: .no_toc }

Long press on the dash to open the menu. Long press again to go back a level, or choose **Close**.

1. TOC
{:toc}

---

## Menu map

```
Manage Pages
Data
├── Parameters
├── Status Flags
├── Global Units
└── PDM Devices
Inputs/Outputs
├── Analog Inputs      (Analog In 1–4)
├── Digital Inputs     (Digital In 1–4)
├── Digital Outputs    (Digital Out 1–4)
├── CAN
│   ├── Bit Rate
│   ├── ID Format
│   ├── ECU CAN
│   └── CAN Output
└── IMU
Alerts
├── LEDs
└── Warnings
Timing
Display
├── Status Bar
└── Brightness
Reset All Peaks
System
├── Status
├── Presets
├── Reset to Defaults
├── Encoder Direction Swap
├── Performance Monitor
├── Wifi Connect
└── Test Mode
Close
```

## Editing values

- **Number boxes.** Press to start editing; the row turns light blue. Turn to change the value, then press to keep it, or long press to cancel and restore the old value.
- **Drop-down lists.** Press to open, turn to choose, then press to keep or long press to cancel.
- **Switches.** Press to toggle.
- **Text** (parameter names). Press to open the on-screen keyboard.

Settings save automatically.

## Manage Pages

Closes the menu and opens the page manager, where you add, delete or change the layout of dash pages, and edit the tiles on each page. See [Pages and widgets](pages.html).

## Data

| Item | What it's for |
|---|---|
| **Parameters** | Every value the dash can show: where it comes from, its units, alert levels and gauge range. See [Parameters](parameters.html). |
| **Status Flags** | On/off indicators such as turn signals, lights and check engine. See [Status flags](status-flags.html). |
| **Global Units** | Sets the units for every parameter of a type at once: Speed, Temperature, Pressure, AFR, Volume, Fuel Level. |
| **PDM Devices** | Sets up power distribution modules. See [PDM](pdm.html). |

## Inputs/Outputs

| Item | What it's for |
|---|---|
| **Analog Inputs** | Live voltage per input, filtering (Off / Light / Heavy), fault limits, and which parameters use the input. |
| **Digital Inputs** | Live state and frequency per input, pull-up, and what uses the input. |
| **Digital Outputs** | Drive an output from a status flag, a parameter condition or as PWM. |
| **CAN → Bit Rate** | 125k / 250k / 500k / 1M. Default 1M. Takes effect immediately. |
| **CAN → ID Format** | Shows CAN IDs as decimal or hex. Display only; doesn't change what's stored. |
| **CAN → ECU CAN** | ECU protocol, base ID and no-data timeout. See [Parameters → ECU CAN](parameters.html#ecu-can). |
| **CAN → CAN Output** | Lets the dash transmit its own data on the bus. |
| **IMU** | Calibrates the built-in accelerometer for how the dash is mounted. |

See [Inputs and outputs](inputs-outputs.html) for details.

## Alerts

| Item | What it's for |
|---|---|
| **LEDs** | The 9-LED bar: which parameter drives it, brightness, and whether warnings light it. See [LEDs](leds.html). |
| **Warnings** | Four priority warning slots that pop up over the dash. See [Warnings](warnings.html). |

## Timing

The lap timer (chrono). Choose what starts and laps it and what stops and resets it: the encoder, a digital input or a CAN signal. You also set a minimum lap time, so a double trigger doesn't record a short lap.

{: .todo }
Full timing page.

## Display

| Item | What it's for |
|---|---|
| **Status Bar** | Which status flags appear in the status bar, and whether turn signals sit at the ends. |
| **Brightness** | Normal and dimmed brightness (5–100 %), and which flag switches to dimmed. Default: dims when *Lights* is on. |

## Reset All Peaks

Clears the recorded peak of every parameter. Peaks also clear at every power-up.

## System

| Item | What it's for |
|---|---|
| **Status** | Health of each part of the dash. See [Getting started](getting-started.html#checking-the-dash-is-healthy). |
| **Presets** | Save your whole setup to a preset slot, or load one. See [Presets and backups](presets.html). |
| **Reset to Defaults** | Returns every setting to factory defaults. Back up first. |
| **Encoder Direction Swap** | Reverses the knob direction. |
| **Performance Monitor** | On-screen performance readout, for diagnostics. |
| **Wifi Connect** | Firmware updates and settings backup and restore from your phone. See [Wi-Fi Connect](wifi-connect.html). |
| **Test Mode** | Bench readouts and output controls for testing wiring. |
