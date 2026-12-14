---
title: ECU Protocols
nav_order: 4.5
has_children: true
---

# ECU Protocols
{: .no_toc }

Haltech IC7 is the default protocol, as many ECU's support it without much config. 

Choose the matching protocol under *Inputs/Outputs → CAN → ECU CAN → Protocol* (see [Parameters → ECU CAN](/parameters.html#ecu-can)).

Whatever the ECU, the CAN bit rate must match on both ends: *Inputs/Outputs → CAN → Bit Rate* on the dash.

A list of protocols and what data is sent is in the next section.

**More to be added by request!**

---

## Recommended Protocol per ECU Type

| ECU | Set in ECU software | Set in dash |
| --- | --- | --- |
| Haltech (all) | Default IC7 Output | [Haltech](haltech.html) |
| Link G4X + | Haltech IC7 | [Haltech](haltech.html) |
| Link G4/G4+ | Generic Dash (v1) | [Link Generic Dash](link-generic-dash.html) |
| MaxxECU | Default CAN protocol | [MaxxECU](maxxecu.html) |
| Megasquirt MS3 / MS3X | CAN Realtime Data Broadcasting | [Megasquirt MS3](megasquirt.html) |
| Emtron | Pre-defined Transmit Set 1 | [Emtron](emtron.html) |
| ECUMaster EMU Black | EMU CAN stream | [ECUMaster EMU Black](emu-black.html) |
| Adaptronic | Haltech output (v2) | [Haltech](haltech.html) |
