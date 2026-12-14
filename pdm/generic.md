---
title: Generic PDM protocol
parent: PDM
nav_order: 1
---

# Generic PDM protocol
{: .no_toc }

---

## Overview

| **Default base ID** | 222 (0xDE) |
| **Frames** | 5, at base ID + 2 to base ID + 6 |
| **Channels** | Up to 8 |
| **Byte order** | Little endian (Intel), unsigned |

Bytes are numbered 0–7 within each frame. 16-bit values take two bytes, low byte first.

## Base + 2: device status

Default ID 224 (0xE0).

| Bytes | Value | Units |
|---|---|---|
| 0 | Not used | |
| 1 (bits 0–3) | Device state | See [Device states](#device-states) |
| 2–3 | Total current | 1 A |
| 4–5 | Battery voltage | 0.1 V |
| 6–7 | Board temperature | 0.1 °C |

## Base + 3: channel currents 1–4

Default ID 225 (0xE1).

| Bytes | Value | Units |
|---|---|---|
| 0–1 | Channel 1 current | 1 A |
| 2–3 | Channel 2 current | 1 A |
| 4–5 | Channel 3 current | 1 A |
| 6–7 | Channel 4 current | 1 A |

## Base + 4: channel currents 5–8

Default ID 226 (0xE2).

| Bytes | Value | Units |
|---|---|---|
| 0–1 | Channel 5 current | 1 A |
| 2–3 | Channel 6 current | 1 A |
| 4–5 | Channel 7 current | 1 A |
| 6–7 | Channel 8 current | 1 A |

## Base + 5: channel states

Default ID 227 (0xE3). Four bits per channel. See [Channel states](#channel-states).

| Byte | Bits 0–3 | Bits 4–7 |
|---|---|---|
| 0 | Channel 1 | Channel 2 |
| 1 | Channel 3 | Channel 4 |
| 2 | Channel 5 | Channel 6 |
| 3 | Channel 7 | Channel 8 |
| 4–7 | Not used | |

## Base + 6: channel reset counts

Default ID 228 (0xE4). One byte per channel: byte 0 is channel 1, through byte 7 for channel 8.

## State values

### Device states

| Value | State |
|---|---|
| 0 | Run |
| 1 | Sleep |
| 2 | Over temperature |
| 3 | Error |

### Channel states

| Value | State |
|---|---|
| 0 | Off |
| 1 | On |
| 2 | Overcurrent |
| 3 | Fault |
