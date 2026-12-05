## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name** |Souraby P | **Reg. No.:** | 26016989 |
|---|---|---|---|
| **Date:** |05/12/2026 | **Batch / Section:** |260DJ084 |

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
<img width="655" height="615" alt="Screenshot 2026-12-05 222808" src="https://github.com/user-attachments/assets/329a4197-4da6-4660-83c3-77c11ed1113d" />


### B. KCL circuit diagram
<img width="752" height="623" alt="Screenshot 2026-12-05 222701" src="https://github.com/user-attachments/assets/09ffb8d9-d53d-4c74-8454-9b8138a79776" />


## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation



<img width="672" height="450" alt="Screenshot 2026-12-05 210240" src="https://github.com/user-attachments/assets/7e372c06-e9dd-4de3-b1fd-4377b3737aaf" />


### B. KCL simulation

<img width="901" height="370" alt="Screenshot 2026-12-05 220932" src="https://github.com/user-attachments/assets/bccd4b8a-8bcc-4670-89a5-e0e8a653c1d3" />



## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="450" height="147" alt="Screenshot 2026-12-05 222411" src="https://github.com/user-attachments/assets/ccdf1d5e-f9b4-4195-ba1d-9f4e019138ae" />


### B. KCL – Current measurements

<img width="436" height="165" alt="Screenshot 2026-12-05 222247" src="https://github.com/user-attachments/assets/87ffba02-5244-4fd5-b301-0a2c3ad13bcf" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="433" height="442" alt="Screenshot 2026-12-05 222003" src="https://github.com/user-attachments/assets/f66bada4-eb56-4543-b1a6-146598abd471" />




### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.



<img width="411" height="596" alt="Screenshot 2026-12-05 221725" src="https://github.com/user-attachments/assets/b6cc88c2-c926-432b-aaaf-b36eb6802384" />

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
