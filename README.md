# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Mrityunjay.I| **Reg. No.:** |26013063 |
|---|---|---|---|
| **Date:** |02/12/26 | **Batch / Section:** | EE305-19EE305-26ODJ102|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="971" height="482" alt="Screenshot 2026-12-01 191343" src="https://github.com/user-attachments/assets/bdfc62fa-ac05-4918-acb4-dfeba5849eb2" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1086" height="425" alt="Screenshot 2026-12-01 191435" src="https://github.com/user-attachments/assets/1ce9c436-9b14-4e1b-8de5-99dac6f2a3d7" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1600" height="889" alt="image" src="https://github.com/user-attachments/assets/aed2d762-e4ef-495b-9f79-90f017be72df" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1600" height="895" alt="image" src="https://github.com/user-attachments/assets/d96ea387-248f-400d-b9be-ea32e5b890fa" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 50 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |6 |1.20 |
| 2 |8 |1.60 |
| 3 |10 |2.00 |
| 4 |12 |2.40 |
| 5 |14 |2.80 |
| 6 |16 |3.20 |
| 7 |18 |3.60 |
| 8 |20 |4.00 |

### B. Load regulation (Vin = 20 V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |1000 |6.29 |
| 2 |800 |6.29 |
| 3 |600 |6.29 |
| 4 |400 |6.28 |
| 5 |300 |6.28 |
| 6 |200 |6.27 |
| 7 |150 |6.26 |
| 8 |100 |6.22 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1167" height="637" alt="Screenshot 2026-12-01 192135" src="https://github.com/user-attachments/assets/c5a98dac-ba17-44c0-8bbe-0d3c5d38ed18" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1130" height="642" alt="Screenshot 2026-12-01 192220" src="https://github.com/user-attachments/assets/d08f501b-97d0-430d-bb6f-a0863cc74d46" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
