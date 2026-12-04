---
title: Inputs and outputs
nav_order: 11
---

# Inputs and outputs

{: .todo }
This page is still being written.

## Analog inputs (1–4)

0–5 V inputs. Each shows its live voltage, and has:

- **Filter**: Off, Light or Heavy smoothing.
- **Fault Low / Fault High**: a reading outside these limits marks the input as faulted (shown as FAULT) and the parameters using it go to `--`.
- **Used by**: the parameters reading this input.

## Digital inputs (1–4)

Each shows live state and frequency, and has a pull-up setting. Inputs 1 and 2 have a switchable pull-up; on 3 and 4 it's always on. A digital input can drive a status flag, a frequency parameter or the lap timer.

## Digital outputs (1–4)

| Type | Meaning |
|---|---|
| **Off** | Not used |
| **Flag Status** | On while a status flag is on |
| **Condition** | On/off from a parameter, with separate on and off levels |
| **PWM** | Duty cycle follows a parameter between a 0 % and a 100 % point |

Each output also has On Duty, Flash and Invert.

## CAN output

The dash can transmit its own inputs on the CAN bus at 20 Hz, so an ECU with user-defined CAN receive (such as a Link G4X) can use them as its own. *Inputs/Outputs → CAN → CAN Output*: Transmit on/off, Protocol, Base ID (default 1280 / 0x500).

## IMU

The built-in accelerometer provides Lateral G and Long G. Calibrate it once the dash is mounted. Set **Angle** to how far the dash is turned sideways (+ faces right), then, with the car parked on level ground, select **Calibrate**. The page shows the measured dash tilt and live G readings.
