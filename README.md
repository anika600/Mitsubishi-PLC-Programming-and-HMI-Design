# MELSEC PLC Ecosystem, Ladder Programming & HMI Design

This repository contains the complete portfolio of industrial automation projects engineered during my technical internship within the **Project Engineering Department (PED)** of the **Factory Automation Industrial Division (FAID)** at **Mitsubishi Electric India Pvt. Ltd.** The project leverages Mitsubishi Electric's flagship programming environments to design, simulate, and integrate robust Programmable Logic Controller (PLC) sequences with high-fidelity Human-Machine Interface (HMI) graphics.

---

## ⚠️ Software Prerequisites (Required for Viewing & Simulation)
To open, inspect, and run the ladder programs and HMI projects in this repository, you will need the following software suites installed on your machine:
* **GX Works3** – Required to view and edit the `.gx3` PLC ladder logic source projects.
* **GT Designer3** – Required to open and modify the `.g2g` HMI screen configuration files.
* **GX Simulator3 & GT Simulator3** – Necessary to execute the virtual PLC-to-HMI link and run the interactive simulations directly on your PC without physical hardware.

---

## 🛠️ Tech Stack & Industrial Software
* **PLC Programming IDE:** GX Works3 (v1.x)
* **PLC Hardware Platform Emulated:** MELSEC iQ-R Series (R120 CPU)
* **HMI Design Environment:** GT Designer3 (GOT2000 Series / GT27)
* **Simulation Suites:** GX Simulator3 & GT Simulator3 
---

## 🏗️ Technical Competencies Demonstrated
* **Control Logic Engineering:** Proficient implementation of standard bit logic, self-holding circuits, cascaded timer networks, and gated counter chains.
* **Supervisory Architecture:** Custom mapping of touch switches, multi-state status indicators, real-time numeric data registers, and multi-screen navigation panels.
* **Advanced HMI Features:** Multilingual runtime language switching, system health telemetry (communication pulse generation via CPU special registers), and system alarm logging.

---

## 💻 Summary of Completed Programs & Exercises
Comprehensive industrial automation repository containing PLC ladder logic programs (GX Works3) and HMI application screens (GT Designer3) engineered during an internship at Mitsubishi Electric India. Features 9+ automated sequences—including sequential mixers, interlocked motor controls, logic gate emulations, and an advanced bilingual alarm management system—simulated on the high-performance MELSEC iQ-R Series (R120 CPU) platform.

### 1. Core Logic & Control Sequences
* **Exercise 1: Start-Stop Lamp Control** * *Concept:* Foundational self-holding (latching) circuit mimicking an electrical relay network without utilizing fixed `SET`/`RST` instructions. Operates via bit device mapping (`X0`/`X1` to `Y0`).
* **Exercise 2: Priority Determination System (Quiz Buzzer)**
  * *Concept:* Multi-input latching using a stringent programmatic mutual interlock. Once the first team hits their switch (`X0`, `X1`, or `X2`), it isolates competing branches via series Normally Closed (`NC`) contacts, locking in the shared buzzer (`Y3`).
* **Exercise 3: Forward/Reverse Rotation Control of an Induction Motor**
  * *Concept:* Critical dual electrical and programmatic interlock safety logic. Eliminates phase-to-phase short circuits by ensuring directional contactor coils (`Y1`/`Y2`) can never energize simultaneously.

### 2. Time & Count-Driven Automation
* **Exercise 4: Sequential Timer-Based Mixer Control**
  * *Concept:* Cascaded On-Delay Timer (`TON`) network (`T0`, `T1`, `T2`). Delays downstream process elements sequentially (10s, 5s, 7s) with live time-elapsed metrics exposed to the supervisor terminal.
* **Exercise 5: Off-Delay Circuit (Motor & Lubrication Pump)**
  * *Concept:* Off-delay timing pattern. Ensures that while a main drive motor (`Y0`) halts instantly on a stop command, a dedicated lubrication system (`Y1`) remains operational for a 10-second coast-down phase.
* **Exercise 6: Object Counter with Horn Alarm**
  * *Concept:* Gated up-counter (`C0`, Preset `K20`) driven by a digital proximity sensor (`X0`). Input triggers are isolated via an upstream internal execution flag (`M0`) so sorting only logs counts during active process window states.
* **Exercise 7: Paint Spray Conveyor Automation**
  * *Concept:* Integrated counter-timer-interlock with autonomous cycle reset. Tracks 15 target objects, stops the main feed conveyor motor (`Y1`), switches on a chemical spray system (`Y0`) for 25 seconds, and cleanly clears the hardware registers automatically for the next batch cycle.

### 3. Capstone Exercises & Advanced Modules
* **Traffic Light Control Program:** Coordinated 4-intersection traffic management grid utilizing a continuous self-healing loop of cyclic cascaded timers.
* **Boolean Logic Gates Emulation:** Complete implementation of fundamental Boolean functions (`AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`, `XNOR`) completely modeled using Ladder Diagram contacts and branches.
* **Advanced User Alarm & Diagnostics Platform:** * Dual-source command structure allowing remote software operation (`M0`) alongside local field buttons (`X0`).
  * Real-time User Alarm Display mapping structural system transitions directly to historical event registers.
  * **Dynamic Language Switching:** Utilizing a dedicated word device data register (`D40`) to on-the-fly translate system labels and alarms between **English** and **Japanese**.
  * **Communication Heartbeat:** Mapping the PLC internal 1-second clock pulse special relay (`SM412`) to a flashing display LED (`Y1`) to instantly signal physical communication link health to human operators.

---

## 📊 Cross-Platform Hardware Benchmarking
Part of Phase 1 involved a comprehensive architectural comparison of the foundational MELSEC product families:

| Feature / Series | F Series (FX) | iQ-F Series | MELSEC-L Series | MELSEC-Q Series | MELSEC iQ-R Series |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Target Domain** | Entry-Level Compact | Small/Med Machine | High Space-Efficiency | Large Rack Multi-CPU | Next-Gen Industry 4.0 |
| **Basic Speed** | ~200 ns | ~34 ns | 9.5 ns | 9.5 ns | **~1 ns** |
| **Max I/O Points** | 128 | 256 | 4,096 | 4,096 | **16,384** |
| **Program Capacity**| 8K - 16K steps | 64K - 128K steps | 20K - 120K steps | 30K - 252K steps | **40K - 4000K steps**|
| **Built-in Network**| RS-422/485 | Ethernet / SD | Ethernet / USB | Multi-Bus System | **Gigabit Bus (iQ Platform)**|

---
