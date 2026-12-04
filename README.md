## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Meganath.G | **Reg. No.:** |26019301  |
|---|---|---|---|
| **Date:** | 28.11.26| **Batch / Section:** |26ODJ102 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

*<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/f6726f70-c755-4094-892f-16864764b868" />

*

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

*<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/60bd1709-763c-42ea-bb8f-201ae63ef756" />

*

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

*<img width="1050" height="493" alt="{4F0D0E4B-86F9-43CA-8C8D-C956A4ED5758}" src="https://github.com/user-attachments/assets/cae1d1ed-e837-44ed-b370-d2ff71c839ec" />

*

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

*<img width="1048" height="504" alt="{D08C6FD4-E466-4B51-8E8A-24A0AC5EDCBA}" src="https://github.com/user-attachments/assets/f255054f-c164-46fd-b9ed-6fc73fea2f99" />


*

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/90f70eb2-33d6-40a5-86c0-4eb95f8f323c" />



### B. KCL – Current measurements

<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/97a5847e-fda6-4b8e-9db2-88c72202043a" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

*<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6b8e50b8-d1c1-407b-805a-40e497edb959" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/c1f241b0-f060-48fd-afa9-2b9541a78cbb" />

*

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

*<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/dc33185a-6df2-4356-9fa0-362577ddf90e" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/e7eb36e8-0260-453a-8837-671d6610f01f" />

*

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
