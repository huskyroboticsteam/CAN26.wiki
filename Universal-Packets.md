> **Last Updated:** 1/27/2026  

## Universal Packets 🌎

### Packet Format (8 bytes)
- **Byte 0:** Command ID = `ACK_REQ (1b) | PacketID (7b)`
- **Byte 1:** Sender ID
- **Bytes 2–7:** **6 Data Bytes** (domain-defined)

---

## Packets
All devices must support all packets listed here.

> **How to use this table:**  
> - Put the **packet type/name** and **PacketID**  
> - Define what each of the **6 data bytes (B2–B7)** mean for that packet  
> - Sender ID is always **Byte 1** and Command ID is always **Byte 0**

| Packet Type / Name | PacketID (7-bit) | Dir | ACK | **B2 (Data0)** | **B3 (Data1)** | **B4 (Data2)** | **B5 (Data3)** | **B6 (Data4)** | **B7 (Data5)** | Notes |
|---|---:|---:|:---:|---|---|---|---|---|---|---|
| EStop | 0x00 | Master→Device | |
| Acknowledge | 0x01 | Device→Master | | failure | commandId | | | | | The general acknowledgement packet |
| HeartBeat | 0x02 | Device→Master | | error (LSB) | -> | -> | error(MSB) | state |
| GetFirmwareVersion | 0x03 | Master→Device | FirmwareVersion |
| FirmwareVersion | 0x04 | Device→Master | | versionID (LSB) | versionID (MSB) | name[0] | name[1] | name[2] | name[3] |

**Dir legend:** Master→Device, Device→Master

**ACK** If `ACK_REQ=1`, receiver must respond with the specified response packet, if no response packet is specified, the general acknowledgement packet should be used.

---

**Additional Info**  
None
