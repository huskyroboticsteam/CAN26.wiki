> **Last Updated:** 1/15/2026  
> **Applies To:** HayCAN 2026 Rover Protocol  
> **Bit position in 11-bit ID:** Bit 10  

## Overview 💨
The **Motor Domain 💨** defines packets for any board that controls motors (BLDC, DC, actuators, etc.).

- **Who implements this domain:** TODO
- **Supported control modes:** TODO (duty, velocity, position, current, etc.)
- **Priority behaviors:** TODO (what must be fast/real-time)

---

## Required Packets (Must Implement) 🔴
| PacketID (7-bit) | Name | Direction | ACK Default | Rate | Purpose |
|---|---|---:|---:|---:|---|
| TODO | Set Output / Setpoint | Master→Device | Optional | TODO | TODO |
| TODO | Motor Telemetry | Device→Master | Never | TODO | TODO |
| TODO | Stop / Disable | Master→Device | Optional | TODO | TODO |

---

## Command Formats 🟢
### Control Command: TODO (PacketID: TODO) 🔵
**When used:** TODO (teleop, autonomy, startup)  
**Payload:**
| Byte | Field | Type | Units | Notes |
|---:|---|---|---|---|
| 0 | Command ID | bitfield | - | `ACK_REQ | PacketID` |
| 1 | Channel / Motor Index | u8 | - | TODO |
| 2–3 | Setpoint | i16 / u16 | TODO | scaling TODO |
| 4 | Mode | u8 | enum | 0=duty, 1=vel, 2=pos, ... |
| 5 | Enable Flags | u8 | bitfield | TODO |
| 6–7 | Reserved / CRC / extra | TODO | TODO | TODO |

**Receiver behavior:**  
- TODO (apply mode, clamp, ramping)  
- TODO (timeout behavior)

**ACK / Response (if ACK_REQ = 1):** TODO

---

## Timing & Watchdogs ⏱️
Define what happens if commands stop arriving.

- **Command timeout:** TODO ms  
- **Fail-safe action:** TODO (stop all motors, hold, brake, coast)  
- **Recovery rule:** TODO

---

## Telemetry & Diagnostics 📈
### Telemetry Packet: TODO (PacketID: TODO)
| Field | Type | Units | Notes |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### Diagnostics
| Diagnostic | Trigger | Report Method | Notes |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

---

## Faults & Safety 🧯
| Fault | Condition | Severity | Action |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

---

## Examples ✅
### Example — Set Motor 2 Velocity
- **ID:** TODO  
- **Data:** TODO  
- **Expected behavior:** TODO
