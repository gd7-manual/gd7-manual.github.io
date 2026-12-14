---
title: Parameters
nav_order: 4
---

# Parameters
{: .no_toc }

A **parameter** is one value the dash can show, such as RPM, oil pressure or coolant temperature. Every gauge, warning, LED and output reads from a parameter.

1. TOC
{:toc}

---

## Built-in and custom parameters

The dash has **33 built-in parameters** and **8 custom slots**.

Built-in parameters:

| Ambient Temp  | Diff Oil Temp | Gear Oil Temp | Long G         | Target Boost  |
| Baro Press    | EMAP          | IAT           | MAP            | Target Lambda |
| Battery       | Fuel Flow     | Ign Angle     | Oil Press      | TPS           |
| Boost         | Fuel Level    | Inj Duty      | Oil Temp       | Turbo Speed   |
| Brake Press   | Fuel Press    | Knock         | RPM            | Water Temp    |
| Coolant Press | Fuel Temp     | Lambda        | Speed          |               |
| Cut           | Gear          | Lateral G     | Steering Angle |               |

Custom slots are blank until set up. Set a name (two lines of up to 7 characters each) and choose their unit type, source, and warnings.

## Source

Configured on each parameter's menu page.
By default, they pull from the ECU CAN stream where available, and can be changed to these sources:

| Source | Used for | Available on |
|---|---|---|
| **Off**           | Not used & hidden from gauges and pickers | All |
| **ECU CAN**       | Read from ECU using the selected protocol | Built-ins only |
| **Custom CAN**    | Any CAN signal defined by the user | All |
| **Analog Linear** | Sensor with a linear voltage output (pressure senders, fuel level, etc.) | All |
| **Analog NTC**    | Thermistor temperature sensor | Temperature parameters |
| **Digital In**    | A frequency signal, such as wheel speed or a flow meter | Speed, RPM, flow, number and percentage parameters |
| **Math**          | Calculated from other parameters | All |
| **Internal IMU**  | Built-in accelerometer | Lateral G, Long G |

When a source needs setting up, a **Config →** row appears directly under Source.

### ECU CAN

Choose ECU under *Inputs/Outputs → CAN → ECU CAN → Protocol*:

- **Haltech**
- **MaxxECU**
- **Link Generic Dash**
- **Megasquirt MS3**
- **Emtron**
- **ECUMaster EMU Black**
- **+ more to come**

The ECU also has to be set up to send the data: see [ECU Protocols](protocols/ecu-protocols.html).

Selecting a protocol sets every built-in parameter that the ECU sends to **ECU CAN**, and turns off any parameters that were previously set to ECU CAN. Parameters on analog, NTC, digital or IMU sources aren't changed.

{: .warning }
Changing the protocol overwrites any custom parameter sources or flag settings you've made.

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

### Analog Linear

Two-point calibration, enter two voltages and the value at each. *Analog Config →* has Channel (1–4), Volt Low / Cal Low, Volt High / Cal High, and **Extrapolate**. With Extrapolate off, readings outside your two points are held at the end values.

Calibration values are entered in the parameter's current units.

### Analog NTC

For thermistor temperature sensors. *Analog NTC Config →* has:

- **Channel**: 1–4
- **Sensor**: Bosch NTC (Std), Bosch 0 280 130 017, Bosch Combined, Delphi AC ECT, Delphi AC IAT, Hella 6PT 009 109 041, Motorola **+ more to be added**
- **Pull-up**: in ohms, default 1000
- **Resistance** and **Temperature**: live readings, so you can check against a thermometer

See [Connections: Analog NTC](parameters#analog-ntc) for wiring information.

Entering the resistor's measured value (e.g. 992 Ω) instead of 1000 removes its tolerance error.

### Digital In

For pulse signals. The value is proportional to frequency, with 0 Hz always reading 0. *Digital In Config →* has Channel (1–4), **Cal Frequency** and **Cal Value**: the value the parameter should read at that frequency.

*Example:* a wheel speed sensor giving 100 Hz at 50 km/h → Cal Frequency 100, Cal Value 50.

See [Connections: Digital Inputs](parameters#digital-in) for wiring information.

### Math

Calculates **(A op B) op C**, strictly left to right. Each of A, B and C is either another parameter or a fixed number, and each op is +, −, × or ÷. Dividing by zero gives 0. The dash refuses a formula that would depend on itself.

The calculations are done in **native units** - kpa, °C, km/h, litres, lambda, and converted to the chosen unit.

**Boost** defaults as **MAP − Baro Press** for ECUs that don't send boost/MGP directly.

## Units

Each parameter has a unit type (Temperature, Pressure, Speed…). Where the type has more than one option, there's a **Unit** row to pick one for just this parameter. 

*Data → Global Units* sets every parameter of a type at once.

Changing units rescales the alert levels and gauge range to match, so a 100 °C warning becomes 212 °F.

**Fuel Level** can show L, gal or %. For %, set **Tank Capacity** on the Fuel Level parameter's page.

## Alerts

| Setting | Meaning |
|---|---|
| **Caution Alert** | Value turns yellow past this level |
| **Warning Alert** | Value turns red past this level, and can trigger a [warning popup](warnings.html) |
| **Cold Alert** | Temperature only. Value turns blue below this level |

Each alert has a switch and a level. For parameters where *low* is dangerous (oil pressure, fuel pressure, coolant pressure, fuel level), caution and warning trigger when the value drops *below* the level. On custom slots this is toggled with **Invert Alerts**.

Warning always takes priority over caution, and caution takes priority over cold.

## Display range and target

- **Min / Max Display**: the range of bar and arc gauges.
- **Target**: draws a target marker on bar and arc gauges.

## Peaks

With **Peak Tracking** on, the dash records the highest value since the last reset, whether or not the parameter is on screen. **Reset Peak** clears this parameter's peak.

*Reset All Peaks* on the main menu clears all of them. Peaks also clear at power-up.
