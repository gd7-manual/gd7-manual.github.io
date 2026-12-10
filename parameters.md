---
title: Parameters
nav_order: 4
---

# Parameters
{: .no_toc }

A **parameter** is one value the dash can show, such as RPM, oil pressure or coolant temperature. Every gauge, warning, LED and output reads from a parameter. You choose where each one gets its data from.

1. TOC
{:toc}

---

## Built-in and custom parameters

The dash has **33 built-in parameters** and **8 custom slots**. You'll find all of them under *Data → Parameters*.

Built-in parameters: Ambient Temp, Baro Press, Battery, Boost, Brake Press, Coolant Press, Cut, Diff Oil Temp, EMAP, Fuel Flow, Fuel Level, Fuel Press, Fuel Temp, Gear, Gear Oil Temp, IAT, Ign Angle, Inj Duty, Knock, Lambda, Lateral G, Long G, MAP, Oil Press, Oil Temp, RPM, Speed, Steering Angle, Target Boost, Target Lambda, TPS, Turbo Speed, Water Temp.

Custom slots are blank until you set them up. You name them (two lines of up to 7 characters each) and choose their unit type.

## Source

**Source** is the first row on every parameter's page. It sets where the value comes from:

| Source | Use it for | Available on |
|---|---|---|
| **Off** | Parameter not used. It's hidden from gauges and pickers. | All |
| **ECU CAN** | Read from your ECU using the selected protocol. | Built-ins only |
| **Custom CAN** | Any CAN signal you define yourself. | All |
| **Analog Linear** | A sensor with a straight-line voltage output (pressure senders, fuel level, etc.). | All |
| **Analog NTC** | A thermistor temperature sensor. | Temperature parameters |
| **Digital In** | A frequency signal, such as wheel speed or a flow meter. | Speed, RPM, flow, number and percentage parameters |
| **Math** | Calculated from other parameters. | All |
| **Internal IMU** | The dash's own accelerometer. | Lateral G, Long G |

When a source needs setting up, a **Config →** row appears directly under Source.

### ECU CAN

Choose your ECU under *Inputs/Outputs → CAN → ECU CAN → Protocol*:

- **Haltech**
- **MaxxECU**
- **Link Generic Dash**
- **Megasquirt MS3**
- **Emtron**
- **ECUMaster EMU Black**

Your ECU also has to be set to send the data: see [ECU Protocols](protocols/ecu-protocols.html).

Selecting a protocol sets every built-in parameter that the ECU sends to **ECU CAN**, and turns off the ECU CAN parameters it doesn't send. Parameters on analog, NTC, digital or IMU sources aren't changed.

{: .warning }
Changing the protocol overwrites any custom parameter sources or flag settings you've made. The dash asks you to confirm first.

The ECU CAN page also has:

- **Base ID**: the first CAN ID the ECU transmits on, if your protocol lets you change it.
- **No-data Timeout** (0.5–10 s, default 2 s): how long a parameter can go without new data before it shows `--`. It must be longer than your slowest message's period.

### Custom CAN

For a signal your ECU protocol doesn't include, or a device other than the ECU. *CAN Config →* has:

| Setting | Meaning |
|---|---|
| CAN ID | Message ID (decimal, or hex if *ID Format* is Hex) |
| Start Bit | DBC numbering: byte × 8 + bit within the byte |
| Bit Length | 1–32 |
| Big Endian | Off = Intel (start bit is the LSB). On = Motorola (start bit is the MSB). |
| Signed | Read the value as two's complement |
| Multiplier / Divider / Offset | Value = raw × multiplier ÷ divider + offset |

{: .tip }
The numbers are the same ones a `.dbc` file or your ECU's CAN setup screen gives you. A big-endian 16-bit value in bytes 0–1 is **Start Bit 7, Bit Length 16**.

### Analog Linear

A two-point calibration: enter two voltages and the value at each, and the dash draws a straight line between them. *Analog Config →* has Channel (1–4), Volt Low / Cal Low, Volt High / Cal High, and **Extrapolate**. With Extrapolate off, readings outside your two points are held at the end values.

Calibration values are entered in the parameter's current units.

### Analog NTC

For thermistor temperature sensors. *Analog NTC Config →* has:

- **Channel**: 1–4
- **Sensor**: Bosch NTC (Std), Bosch 0 280 130 017, Bosch Combined, Delphi AC ECT, Delphi AC IAT, Hella 6PT 009 109 041, Motorola
- **Pull-up**: in ohms, default 1000
- **Resistance** and **Temperature**: live readings, so you can check against a thermometer

{: .important }
The analog inputs have no internal pull-up. Fit a **1 kΩ 1 % resistor from the input to the dash's 5 V output**, with the sensor to ground. For air temperature sensors, 2.2 kΩ reduces self-heating. If the sensor is shared with the ECU, don't fit a pull-up at the dash; enter the ECU's pull-up value instead.

Entering the resistor's measured value (e.g. 992 Ω) instead of 1000 removes its tolerance error.

### Digital In

For pulse signals. The value is proportional to frequency, with 0 Hz always reading 0. *Digital In Config →* has Channel (1–4), **Cal Frequency** and **Cal Value**: the value the parameter should read at that frequency.

*Example:* a wheel speed sensor giving 100 Hz at 50 km/h → Cal Frequency 100, Cal Value 50.

### Math

Calculates **(A op B) op C**, strictly left to right. Each of A, B and C is either another parameter or a fixed number, and each op is +, −, × or ÷. Dividing by zero gives 0. The dash refuses a formula that would depend on itself.

Boost ships as **MAP − Baro Press** for ECUs that don't send boost directly.

## Units

Each parameter has a unit type (Temperature, Pressure, Speed…). Where the type has more than one option, there's a **Unit** row to pick one for just this parameter. *Data → Global Units* sets every parameter of a type at once.

Changing units rescales the alert levels and gauge range to match, so a 100 °C warning becomes 212 °F.

**Fuel Level** can show L, gal or %. For %, set **Tank Capacity** on the Fuel Level parameter's page.

## Alerts

| Setting | Meaning |
|---|---|
| **Caution Alert** | Value turns yellow past this level |
| **Warning Alert** | Value turns red past this level, and can trigger a [warning popup](warnings.html) |
| **Cold Alert** | Temperature only: value turns blue below this level |

Each alert has a switch and a level. For parameters where *low* is dangerous (oil pressure, fuel pressure, coolant pressure, fuel level), caution and warning trigger when the value drops *below* the level. On custom slots you choose this with **Invert Alerts**.

Warning always takes priority over caution, and caution over cold.

## Display range and target

- **Min / Max Display**: the range of bar and arc gauges.
- **Target**: draws a target marker on bar and arc gauges.

## Peaks

With **Peak Tracking** on, the dash records the highest value since the last reset, whether or not the parameter is on screen. **Reset Peak** clears this parameter's peak; *Reset All Peaks* on the main menu clears all of them. Peaks also clear at power-up.

## When data stops

If a parameter's source stops sending for longer than the no-data timeout:

- numbers show `--`
- bars and arcs go empty
- colours return to normal
- warnings, LEDs and flags ignore the parameter until data returns

This stops a dead sensor or unplugged CAN bus from showing a frozen, healthy-looking value.
