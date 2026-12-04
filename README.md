## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |MANOSHREE N  | **Reg. No.:** | 212225040228 |
|---|---|---|---|
| **Date:** | | **Batch / Section:** |B.E CSE |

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

<img width="1600" height="1473" alt="image" src="https://github.com/user-attachments/assets/5f7a6719-4bb2-4645-8959-d6b030c169b4" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1389" alt="image" src="https://github.com/user-attachments/assets/415ae860-e2da-40db-93b0-39aef7ded8af" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="927" height="423" alt="image" src="https://github.com/user-attachments/assets/d689266d-e501-4b7e-ab9b-9ea805161c92" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="922" height="463" alt="image" src="https://github.com/user-attachments/assets/8cba5e5e-36f6-4263-83e5-cd4c4a471fa7" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1600" height="860" alt="image" src="https://github.com/user-attachments/assets/abcbfa1c-0bc4-43be-b9d7-8efe8a4091a2" />


### B. KCL – Current measurements

<img width="1600" height="802" alt="image" src="https://github.com/user-attachments/assets/c1e0701e-674e-4ce8-88bc-aeaae03fab0d" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1260" alt="image" src="https://github.com/user-attachments/assets/4fa97f09-9ef7-47a5-a73a-e7e5efb74ecd" />

<img width="1600" height="673" alt="image" src="https://github.com/user-attachments/assets/e594b5e3-8b77-4d73-b415-00cdae15d5ad" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1510" height="1600" alt="image" src="https://github.com/user-attachments/assets/0a2bb11b-6d03-4eab-8d22-52d7ceb72b8d" />

<img width="1600" height="770" alt="image" src="https://github.com/user-attachments/assets/75844014-c31c-4a26-a2f3-c856ce9a43e7" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
