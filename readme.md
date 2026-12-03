# Distributed Cyber-Physical Rotary Grain-Jar Filling & Gravimetric Dosing Station

[![Institution](https://img.shields.io/badge/Institution-NITK%20Surathkal-blue.svg)]()
[![Course](https://img.shields.io/badge/Course-Applied%20Cyber--Physical%20Systems-green.svg)]()
[![Platform](https://img.shields.io/badge/Platform-NI%20ELVIS%20II%2B%20(Dev2)-orange.svg)]()
[![Software](https://img.shields.io/badge/Control-LabVIEW%20%7C%20NI--DAQmx-yellow.svg)]()

A distributed cyber-physical grain packaging station developed by **Group 4** at the **National Institute of Technology Karnataka (NITK), Surathkal**. The system combines a four-slot rotary indexing turntable, a mechanically isolated two-stage gravimetric dispensing tower, deterministic LabVIEW C-Script FSM control, a 4 Hz JSON digital twin, and cross-node UDP telemetry.

---

## Table of Contents
- [Overview & Design Rationale](#overview--design-rationale)
- [System Architecture](#system-architecture)
- [Hardware I/O Matrix (NI ELVIS II+ Dev2)](#hardware-io-matrix-ni-elvis-ii-dev2)
- [Electrical & Power Isolation](#electrical--power-isolation)
- [Control Software & Finite-State Machine](#control-software--finite-state-machine)
- [Digital Twin & UDP Telemetry](#digital-twin--udp-telemetry)
- [Safety Interlocks](#safety-interlocks)
- [Engineering Highlights & Lessons Learned](#engineering-highlights--lessons-learned)
- [Future Scope](#future-scope)
- [Team (Group 4)](#team-group-4)

---

## Overview & Design Rationale

Traditional time-based dispensers suffer from flow-rate variations caused by hopper level changes and grain bridging, while direct-weighing rotary platforms suffer from **NEMA 17 stepper motor vibration** and **empty jar tare weight variations**.

To solve this, the station implements a **Two-Stage Hollow-Ramp Gravimetric Architecture**:
1. **Stage 1 (Overhead Conical Hopper & Throat Barrier):** Bulk grain is metered via **Servo 1** with a hopper-mounted vibration motor to prevent bridging. A Laser + LDR optical barrier monitors the throat for leakage.
2. **Stage 2 (Isolated Weighing Chamber):** Grain drops into an inclined hollow ramp mounted on an isolated **6 kg Load Cell**. Once the exact net target mass is confirmed, **Servo 2** opens to discharge the batch into the waiting jar below.
3. **Rotary Indexing Turntable:** A 4-slot turntable driven by a **NEMA 17 stepper motor** indexes Red (`100 g`), Green (`200 g`), and Blue (`300 g`) jars beneath the dispensing chute.

---

## System Architecture

| Layer | Components | Responsibility |
| :--- | :--- | :--- |
| **Material Handling** | Conical hopper, Servo 1 gate, hollow inclined ramp, Servo 2 exit gate | Store, meter, weigh, and discharge grain batches |
| **Rotary Indexing** | 4-slot turntable, NEMA 17 stepper motor, A4988 driver | Position empty and filled jars |
| **Sensing** | FC-51 IR proximity, 6 kg load cell, TCS3200 colour sensor, Laser/LDR pair | Detect jar arrival, live mass, recipe colour, and chute leakage |
| **Control** | NI ELVIS II+ (`Dev2`), LabVIEW, NI-DAQmx, C-Script Formula Node | Real-time I/O, parallel stepper clocking, filtering, and FSM logic |
| **Supervision** | LabVIEW HMI, HTML/JSON Digital Twin (`4 Hz`), LAN UDP (`Port 5005`) | Live visualization, batch metrics, and cross-node fault interlocks |

---

## Hardware I/O Matrix (NI ELVIS II+ `Dev2`)

### Inputs (Sensors)
| Channel | Sensor | Function & Configuration |
| :--- | :--- | :--- |
| `AI0+` | FC-51 IR Proximity Sensor | Detects jar arrival/clearance (`ir > 0.5` halts turntable) |
| `AI1+` / `AI1-` | 6 kg Load Cell | Differential bridge (`Green A+` / `White A-`) for live mass feedback |
| `AI2+` | GL5528 LDR + $10\text{ k}\Omega$ Divider | Laser throat-barrier leakage detection (`dark > 0.5`) |
| `AI3+` | TCS3200 Colour Sensor | Recipe identification (`> 6500 Hz` threshold; `S0/S1` tied to $+5\text{ V}$ for 100% scaling) |
| `DIO2` / `DIO3` | TCS3200 `S2` / `S3` | Photodiode colour filter selection |

### Outputs (Actuators & Indicators)
| Channel | Actuator / Driver | Function |
| :--- | :--- | :--- |
| `DIO4` / `DIO1` | A4988 Stepper Driver (`STEP` / `DIR`) | Rotary turntable indexing via dedicated $15\text{ ms}$ toggle loop |
| `CTR0 OUT` / `CTR1 OUT` | Servo 1 (Hopper) & Servo 2 (Ramp Exit) | Dedicated hardware PWM channels for gate actuation |
| `DIO6` | 1027 Vibration Motor (via NPN switch) | Agitates hopper wall during Stage 1 fill to prevent bridging |
| `DIO5` | Active Buzzer (via NPN + $1\text{ k}\Omega$) | Audible fault alarm on latched watchdog trigger |
| `DIO0` | Status LED (via $470\ \Omega$) | Visual system status / fault indication |

---

## Electrical & Power Isolation

To prevent actuator current spikes from corrupting analog sensor readings, the wiring is organized on a **4-zone soldered perfboard** with strict power-domain separation:
- **Clean Logic Rail:** NI ELVIS II+ $+5\text{ V}$ supplies low-current sensors (IR, LDR divider, Laser, TCS3200).
- **Actuator Rails (Keithley 2231A-30-3):**
  - $+12\text{ V}$ motor rail for A4988 `VMOT` (locally decoupled with a $100\ \mu\text{F}$ capacitor).
  - Separate $+5\text{ V}$ high-current rail for Servo 1 and Servo 2.
- **Star Grounding:** All external power supply returns and NI ELVIS II+ grounds converge at a single star-ground point to eliminate ground loops and load-cell drift.

---

## Control Software & Finite-State Machine

The LabVIEW application separates time-critical actuation from supervisory logic using **parallel loops**:
- **Parallel Stepper Loop:** Toggles `DIO4` every $15\text{ ms}$ ($30\text{ ms}$ period, $\approx 33.3\text{ steps/s}$) when `rot == 1`, preventing colour scans or network I/O from stalling the turntable.
- **Signal Conditioning:** 5-sample moving-average filter via shift registers, allow-gated auto-tare in States 0 and 4, and a **3-consecutive-reading debounce (`cw >= 3`)** to reject impact noise.

### FSM State Sequence
| State | Name | Actions & Transition Condition |
| :---: | :--- | :--- |
| **0** | **Seek & Auto-Tare** | Gates closed, auto-tare enabled (`allow = 1`), turntable rotates (`rot = 1`) until IR detects a jar. |
| **1** | **Read & Assign** | Turntable locks; scans jar label for $1000\text{ ms}$ (`tset`) to assign target: **Red (`100 g`)**, **Green (`200 g`)**, or **Blue (`300 g`)**. |
| **2** | **Stage 1 Fill** | Opens Servo 1 and enables hopper vibrator (`vib = 1`); advances when `cw >= 3` at target mass. |
| **3** | **Stage 2 Dump** | Closes Servo 1, stops vibrator, opens Servo 2 for $5000\text{ ms}$ (`tdump`) to discharge grain into the jar. |
| **4** | **Log, Settle & Tare** | Closes Servo 2, waits $500\text{ ms}$ (`tclose`), increments jar count & cumulative mass, and re-tares. |
| **5** | **Clearance Indexing** | Rotates turntable for $\ge 1000\text{ ms}$ until IR beam clears; returns to **State 0**. |
| **9** | **Fault Latch** | Immediately locks all actuators (`a1 = 0`, `a2 = 0`, `rot = 0`, `vib = 0`) and latches LED/buzzer (`flt = 1`). |

---

## Digital Twin & UDP Telemetry

- **Browser Digital Twin (`detailed_dashboard.html`):** LabVIEW writes live state, target mass, measured weight, colour code, and batch counters to `C:\ACPS\telemetry.json` at **4 Hz ($250\text{ ms}$)**.
- **Cross-Node UDP Telemetry (`Port 5005`):** Streams lightweight status packets at **4 Hz** over Ethernet/LAN to a supervisory/partner DAQ node and listens for remote emergency fault flags (`uflt`).
  ```text
  NODE:GRP4_DEV2 | STATE:2 | COL:1 | TARGET:200.0 | WEIGHT:199.4 | JARS:8 | TOTAL_G:1200.0 | FAULT:0
  ```
- **Why UDP?** Connectionless transmission avoids TCP handshake stalls, keeping local mechanical safety loops deterministic.

---

## Safety Interlocks

The **State 9 Watchdog** triggers an immediate actuator shutdown and requires a **manual operator reset (`rst`)** after fault clearance under any of the following conditions:
1. **Chute Leakage:** LDR throat barrier detects stray grain (`dark > 0.5`) for $> 500\text{ ms}$ while Servo 1 is closed.
2. **Flow Anomaly / Watchdog Timeout:** Filling exceeds $120,000\text{ ms}$ (`tout`), indicating an empty hopper or bridged grain.
3. **Remote Emergency Fault:** Partner DAQ node asserts `uflt > 0.5` over UDP.

---

## Engineering Highlights & Lessons Learned

- **Stepper Pulse Isolation:** Moved `DIO4` step generation to a dedicated $15\text{ ms}$ parallel loop to eliminate stalls during colour scanning.
- **Ambient Light Rejection:** Observed a $5200\text{ Hz}$ room-light baseline on the TCS3200; introduced a $6500\text{ Hz}$ threshold with `S0/S1` at 100% scaling.
- **Full Servo Sweep Calibration:** Expanded PWM sweep mapping to ensure tight mechanical sealing of the hopper and ramp gates.
- **Non-Blocking Network I/O:** Isolated UDP reads from the main control loop after identifying that a $25\text{ s}$ blocking read timeout could halt local actuation.

---

## Future Scope

- **Coarse-to-Fine Dribble Control:** Throttle Servo 1 to $\approx 35^\circ$ at $85\%$ of target weight to minimize overshoot.
- **Iterative Learning Control (ILC):** Auto-learn in-flight falling grain mass to trigger pre-cutoff closure.
- **OLS Flow-Rate Diagnostics:** Real-time $dm/dt$ ($\text{g/s}$) regression to detect chute clogs before the watchdog expires.
- **Downstream Capping & Reject Station:** Automated lid press and reject arm at Station 3.
- **SPC Analytics:** Live OEE histograms and timestamped CSV batch exports.

---

## Team (Group 4)

| Member | Roll No. | Department | Subsystem / Domain |
| :--- | :---: | :---: | :--- |
| **Siva Sri Harsha Pulipati** | `262MC031` | ECE | Dual Formula Node FSM, parallel stepper loop, UDP interlock & 4 Hz JSON Digital Twin |
| **Kongari Pedda Sai Swetha** | `262MC010` | ECE | NI ELVIS II+ `Dev2` pinout, 4-zone perfboard power isolation & sensor conditioning |
| **Shambhuraj Rahul Gaikwad** | `262MC027` | ME | System identity, 2-stage gravimetric isolation architecture & conical hopper mechanics |
| **Meshach P** | `267ME009` | ME | Rotary turntable kinematics (NEMA 17 + A4988), dual-servo metering & hollow-ramp dynamics |
