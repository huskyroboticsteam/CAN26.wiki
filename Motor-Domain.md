> **Last Updated:** 1/27/2026  
> **Bit position in 11-bit ID:** 10

## Motor Domain 💨 

### Packet Format (8 bytes)
- **Byte 0:** Command ID = `ACK_REQ (1b) | PacketID (7b)`
- **Byte 1:** Sender ID
- **Bytes 2–7:** **6 Data Bytes** (domain-defined)

---

## Packets
Any device that claims the Motor Domain bit is expected to implement some number of the packets listed here (Depending on the motor type).

> **How to use this table:**  
> - Put the **packet type/name** and **PacketID**  
> - Define what each of the **6 data bytes (B2–B7)** mean for that packet  
> - Sender ID is always **Byte 1** and Command ID is always **Byte 0**

| Packet Type / Name | PacketID (7-bit) | Dir | ACK | **B2 (Data0)** | **B3 (Data1)** | **B4 (Data2)** | **B5 (Data3)** | **B6 (Data4)** | **B7 (Data5)** | Notes |
|---|---:|---:|:---:|---|---|---|---|---|---|---|
| LimitSwitchAlert | 0x05 | Device→Master | | motorId | switchStatus | | | | | |
| Stepper_DriveRevolutions | 0x06 | Master→Device | | numRevolutions (LSB) | -> | -> | numRevolutions (MSB) |
| BLDC_SetInputMode | 0x07 | Master→Device | | controlMode | inputMode |
| BLDC_SetInputPosition | 0x08 | Master→Device | | position (LSB) | -> | -> | position (MSB) | feedForwardVelocity (LSB) | feedForwardVelocity (MSB) |
| BLDC_SetInputVelocity | 0x09 | Master→Device | | velocity (LSB) | -> | -> | velocity (MSB) | feedForwardTorque (LSB) | feedForwardTorque (MSB) |
| BLDC_DirectWrite | 0x0A | Master→Device | | endpointID (LSB) | endpointID (MSB) | value (LSB) | -> | -> | value (MSB) |
| BLDC_DirectRead | 0x0B | Master→Device | BLDC_DirectReadResult | endpointID (LSB) | endpointID (MSB) |
| BLDC_DirectReadResult | 0x0C | Device→Master | | endpointID (LSB) | endpointID (MSB) | value (LSB) | -> | -> | value (MSB) |
| BLDC_GetEncoderEstimates | 0x0D | Master→Device | BLDC_EncoderEstimates | encoderID |
| BLDC_EncoderEstimates | 0x0E | Device→Master | | position (LSB) | -> | position (MSB) | velocity (LSB) | -> | velocity (MSB) |
| BLDC_SetAxisState | 0x11 | Master→Device | | axisState (LSB) | -> | -> | axisState (MSB) |

**Dir legend:** Master→Device, Device→Master

**ACK** If `ACK_REQ=1`, receiver must respond with the specified response packet, if no response packet is specified, the general acknowledgement packet should be used.

---

**Additional Info**  
None
