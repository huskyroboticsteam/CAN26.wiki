** Our Boards**  🪟 
---

> **Last Updated:** 1/15/2026

## Board Registry 📚
Fill one row per CAN device. Keep packet lists short.

| UUID (hex) | Board Name | Device Type | Domains (🔋/💨/🥽) | CAN Bitrate | MCU | Power In | Location on Rover | **Publishes (Dev→Master)** | **Accepts (Master/Bcast→Dev)** | Default/Safe State | Timeout/Failsafe | FW Repo/Branch | HW Rev | Status | Notes |
|---:|---|---|---|---:|---|---|---|---|---|---|---|---|---|---|---|
| 0x?? | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| 0x?? | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| 0x?? | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

### Cell Formatting Suggestions (to keep it readable)
- **Domains:** `🔋💨🥽` or `P/M/Periph`
- **Publishes / Accepts:** use one of:
  - `12, 18, 3A` (just PacketIDs)
  - `BatteryTelem(12), Fault(18)` (preferred)
- **Timeout/Failsafe:** `No cmd 200ms → stop`, `No bus 2s → safe-off`

---
## Optional: Common Abbreviations
- **Dev→Master** = device publishes telemetry/status
- **Master/Bcast→Dev** = commands/config/broadcasts the board listens to
