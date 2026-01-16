> **Last Updated:** 1/15/2026  
> **Bit position in 11-bit ID:** 9

## Overview 🔋
The **Power Domain 🔋** defines packets and behaviors for boards that manage or distribute power (battery, power distro, e-fuses, telemetry, etc.).

- **Who implements this domain:** TODO (list board types)
- **What this domain guarantees:** TODO (1–3 bullets)
- **Safety notes:** TODO (brownout, cutoff rules, default states)

---

## Required Packets (Must Implement) 🔴
Any device that claims the Power Domain bit **must** implement all packets in this section.

### Packet List
| PacketID (7-bit) | Name | Direction | ACK Default | Rate | Purpose |
|---|---|---:|---:|---:|---|
| TODO | TODO | TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO | TODO | TODO |

> **Direction:** Master→Device, Device→Master, Broadcast  
> **ACK Default:** Required / Optional / Never

---

## Command Formats 🟢
All Power Domain commands use the standard **Command ID** format:
- **Byte0:** `ACK_REQ (1b) | PacketID (7b)`
- **Bytes1–7:** Packet payload (domain-defined)

### Command: TODO (PacketID: TODO) 🔵
**When used:** TODO  
**Who listens:** TODO  
**Payload (8 bytes):**
| Byte | Field | Type | Units | Notes |
|---:|---|---|---|---|
| 0 | Command ID | bitfield | - | `ACK_REQ | PacketID` |
| 1 | TODO | u8 / i16 / u16 / etc | TODO | TODO |
| 2 | TODO |  |  |  |
| 3 | TODO |  |  |  |
| 4 | TODO |  |  |  |
| 5 | TODO |  |  |  |
| 6 | TODO |  |  |  |
| 7 | TODO |  |  |  |

**Receiver behavior:**  
- TODO (what the board does)  
- TODO (edge cases, clamping, invalid values)

**ACK / Response (if ACK_REQ = 1):**
- **Response PacketID:** TODO  
- **Payload format:** TODO  
- **Timing requirement:** TODO (e.g., within 10ms)

---

## Telemetry & Reporting 📈
Describe periodic data and how often it’s expected.

### Telemetry: TODO
| Field | Source | Rate | Units | Notes |
|---|---|---:|---|---|
| TODO | TODO | TODO | TODO | TODO |

---

## Faults, Alerts, and Safety 🧯
Define how faults are reported + what “safe mode” means.

### Fault Codes
| Code | Name | Severity | Meaning | Suggested Action |
|---:|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

### Safety Defaults
- On reset: TODO  
- On CAN silence (timeout): TODO  
- On brownout: TODO  

---

## Examples ✅
### Example 1 — Request Battery Telemetry (ACK)
- **ID:** TODO (domain bits + UUID rules)  
- **Data:** `Byte0 = 1|PacketID`, rest TODO  
- **Expected response:** TODO

### Example 2 — Domain Broadcast Command
- **ID:** Power domain bit set, UUID = 0x00  
- **Data:** TODO
