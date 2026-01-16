Official CAN document: https://www.ti.com/lit/an/sloa101b/sloa101b.pdf?ts=1767840505177

This page provides a more detailed look on CAN's protocol. Read through the Home page first to understand how we interpret the 11-bit identifier and 8-byte payload.

<img src="https://github.com/user-attachments/assets/36881773-9c85-426a-ad4c-59a6984e61fc"
     alt="Abstracted CAN Packet Diagram"
     width="100%">

> Standard CAN Packet's Bit Fields

## What CAN is (in one paragraph)
CAN is a **multi-master, broadcast** serial bus designed for robust communication in noisy environments. Instead of point-to-point transfers, nodes broadcast short messages (e.g., sensor values), and any node that cares can consume them—helping keep data consistent across the system.

---

## Standard vs Extended Identifiers
- **Standard CAN:** 11-bit identifier → **2048** IDs. 
- **Extended CAN:** 29-bit identifier → **~537 million** IDs.
CAN uses **CSMA/CD + arbitration on message priority**: nodes wait for bus idle, and collisions are resolved via **bit-wise arbitration** on the identifier field.

---

## Arbitration (why “0 wins”)
CAN arbitration is **non-destructive**: if two nodes transmit at once, the higher-priority message continues without corruption. Priority is encoded in the identifier: **lower numeric ID = higher priority**. A **dominant bit overwrites** a recessive bit on the bus, so if you transmit recessive but read dominant, you lost arbitration and stop.
TI notes this “inverted” relationship between bus state and logic pins is why transceivers often **default/pull high** so the bus naturally sits in a **recessive** state when nothing is driving.