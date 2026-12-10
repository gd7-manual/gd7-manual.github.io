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

## Digital Ouputs

## Digital Inputs

## Analog Inputs