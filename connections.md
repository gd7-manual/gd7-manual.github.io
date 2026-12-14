---
title: Connections
nav_order: 3
---

1. TOC
{:toc}

# Connections
## Main connector
**Viewed from wire side - double check with pin numbers on plug housing**

![Pinout](/assets/images/superseal26_wire_side_nokey.svg)

| Pins | Connection |
|---|---|
| <span class="dot pwr"></span> **Power** | 12v fused supply. Max draw approx 0.3A |
| <span class="dot gnd"></span> **Ground** | Connect to clean chassis ground |
| <span class="dot can"></span> **CANH/CANL** | CAN IO. 120 ohm terminating resistor is fitted by default |
| <span class="dot enc"></span> **Encoder** | Connect to matching wires on rotary knob/encoder |
| <span class="dot v5"></span> **5v Sensor Supply** | 5v for sensors only. Max total current 300ma |
| <span class="dot sgnd"></span> **Sensor Ground** | Ground reference for sensors - connect directly to sensors only |
| <span class="dot dout"></span> **Digital Outputs** | Low-side switched outputs. See [Digital Outputs](#digital-outputs) |
| <span class="dot gnd"></span> **Power Ground** | Grounding for low-side switched outputs. If these outputs are used both pins **MUST** be connected to a clean chassis grounding point |
| <span class="dot dout"></span> **Digital Inputs** | Various types of inputs possible. See [Digital Inputs](#digital-inputs) |
| <span class="dot ain"></span> **Analog Inputs** | 0-5v Analog inputs. See [Analog Inputs](#analog-inputs) |

## Rotary knob/encoder

**Connect the 4 encoder wires to the respective pin on the main connector**

![Encoder wiring](/assets/images/encoder_wiring.svg)

# Input/Output Wiring

## CAN Bus
Connects to the ECU, PDM and other CAN devices. Run CANH and CANL as a twisted pair and keep stubs off the main bus short.

- 120 Ω terminating resistor is **not** fitted. Fit an external resistor if required.
- Set the bit rate to match the bus under *Inputs/Outputs → CAN → Bit Rate* (default 1M).

See [ECU Protocols](/protocols/ecu-protocols.html) for ECU setup.

## Digital Outputs

{: .caution }
If you are using the Digital Outputs, the two **Power Ground** wires **must** be connected to a ground point on the chassis. 

Low-side digital outputs to switch a low-current device to ground. Feed the device from a fused 12v supply and wire its other side to the output pin:

**+12v (fused)** → **device** → **Digital Output pin**

They are intended for relay coils, indicator lamps and LEDs. To run anything bigger (fans, pumps, lights), switch it through a relay.

Max load **1A per circuit.**

- Connect **both Power Ground pins** to a clean chassis ground whenever any output is used.
- Flyback diodes are fitted, so relay coils need no extra suppression.
- Feed every output load from the **same switched 12v as the dash**. A load on a supply that stays live (e.g. battery) will back-power the dash through the diodes when it's switched off.
- Outputs can switch fully on/off or run at 200 Hz PWM (On Duty, Proportional). Use on/off for relays.

Configure via the [digital output](/menu.html#inputsoutputs--digital-outputs--output-x) menu.

## Digital Inputs

Used for on/off switches and frequency signals (such as wheel speed)

| Signal type | Input 1 / 2 | Input 3 / 4 |
|---|:---:|:---:|
| Switch to ground | ✓ pull-up **on** | ✓ |
| Switch to 12v | ✓ pull-up **off** | ✗ |
| Open-collector / Hall sensor | ✓ pull-up **on** | ✓ |
| Driven 5v or 12v signal (ECU output, powered sensor) | ✓ pull-up **off** | ✓ |
| VR (2-wire magnetic) sensor | ✗ | ✗ |

Inputs 1 and 2 have a switchable pull-up (*Inputs/Outputs → Digital Inputs*) 3 and 4 pullup is always on. 

Inputs accept 0–12v signals up to 10 kHz. VR sensors need an external signal conditioner.

Digital Inputs can drive Parameters via frequency [Digital In](/parameters.html#digital-in) and [Status flags](/status-flags.md)

## Analog Inputs

0–5v inputs for sensors. Keep every signal within **0 - 5v.** Higher inputs can skew other input's readings.

**3-wire sensors** (pressure senders and similar):

| Sensor wire | Connect to |
|---|---|
| Supply | 5v Sensor Supply |
| Ground | Sensor Ground |
| Signal | Analog Input |

Can drive Parameters via a [Analog Linear](/parameters.html#analog-linear) parameter source.

**2-wire temperature sensors (NTC):** 

The inputs have no internal pull-up, so fit a pullup resistor (typically 1kΩ 1%) from the input to the 5v Sensor Supply. Wire one sensor pin to the input and the other to Sensor Ground. 
See [Analog NTC](/parameters.html#analog-ntc).

**Sharing a resistive sensor with the ECU:** 

Connect only the signal wire to the dash, don't fit a pull-up. Enter the ECU's pull-up value in the parameter instead.

{: .tip }
Set **Fault Low / Fault High** on each input (*Inputs/Outputs → Analog Inputs*) so a broken wire shows as a fault instead of a false reading.