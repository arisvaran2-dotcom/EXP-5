# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:* Arisvaran R* | | **Reg. No.:*26018819* | |
|---|---|---|---|
| **Date:*30-11-26* | | **Batch / Section:* 260DJ108* | |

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
<img width="1536" height="1024" alt="line" src="https://github.com/user-attachments/assets/9251cd80-1dc8-4702-b5cf-fb40a4171d5b" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation
<img width="1492" height="919" alt="load" src="https://github.com/user-attachments/assets/4b16ba72-eca2-419f-a8a6-9c3e360fa4cd" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="1437" height="652" alt="Screenshot 2026-12-01 114358" src="https://github.com/user-attachments/assets/679808b0-fe8e-4e66-9e3a-129d864f2b4b" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
<img width="1262" height="626" alt="Screenshot 2026-12-01 114639" src="https://github.com/user-attachments/assets/c3a2d937-2645-41bb-8446-5eb332d46919" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = _10K_ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12 |6.29 |
| 2 |13 |6.29 |
| 3 |14 |6.30 |
| 4 |15 |6.30 |
| 5 |16 |6.30 |
| 6 |17 |6.31 |


### B. Load regulation (Vin = _12 V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |6.0 |
| 2 |200 |6.26 |
| 3 |300 |6.27 |
| 4 |400 |6.28 |
| 5 |500 |6.28 |
| 6 |600 |6.28 |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1536" height="933" alt="line graph" src="https://github.com/user-attachments/assets/16ff008b-2c34-4333-aa5d-f35ab9a868a5" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1514" height="1028" alt="load graph" src="https://github.com/user-attachments/assets/0849da55-190e-4bf7-9fa9-e7e293f38feb" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
