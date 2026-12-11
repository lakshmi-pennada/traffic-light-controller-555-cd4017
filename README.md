# Traffic Light Controller (NE555 Timer & CD4017 Decade Counter)

A group capstone project for **B.Tech ECE (Semester V, Section TT-5)** at **Aditya University**, generating a repeating **Red → Yellow → Green** signal sequence using an **NE555 timer** (astable clock generator) and a **CD4017 decade counter** (sequential state controller) with diode-OR output decoding and LED current-limiting resistors.

> **Team & My Contribution Note:** This was a collaborative group capstone project. **My primary roles were circuit simulation (using OrCAD and Tinkercad) and PCB layout design & verification (using EasyEDA, passing DRC with 0 errors).** The physical hardware implementation was completed by teammates, and because physical hardware cannot be uploaded directly to GitHub, this repository documents the simulation results, PCB layout, 3D view, DRC check, and project files.

---

## Tools, Workflow & Project Roles

| Tool / Platform | Role in This Project | Contribution & Outcome |
| :--- | :--- | :--- |
| **OrCAD** | Circuit schematic & transient simulation | **My role:** Verified clock pulses and sequential Red/Yellow/Green states |
| **Tinkercad** | Virtual simulation & functional check | **My role:** Validated circuit operation and visual signal progression |
| **EasyEDA** | PCB layout design, 3D view & DRC check | **My role:** Designed routed PCB layout, inspected 3D view, and passed DRC with **0 errors** |
| **Physical Hardware** | Physical board realization | Completed by teammates; represented via layout visuals and verification records |

---

## Circuit Architecture & Working Principle

1. **Clock Generation (NE555 Timer):** Configured in astable mode with an RC network ($R_A = 47\text{ k}\Omega$, $R_B = 68\text{ k}\Omega$, $C = 10\;\mu\text{F}$ reference values in report) to generate periodic clock pulses:
   $$T_H \approx 0.693(R_A + R_B)C, \quad T_L \approx 0.693(R_B)C, \quad T_{\text{CLK}} = T_H + T_L$$
2. **Sequential State Counting (CD4017 Decade Counter):** Advances active outputs sequentially on clock transitions, mapped via diode logic and $220\;\Omega$ current-limiting resistors to drive Red, Yellow, and Green LEDs.
3. **Cycle Timing Model:**
   * **Red State ($Q_0\text{–}Q_2$):** $T_R = 3\,T_{\text{CLK}}$
   * **Yellow State ($Q_3\text{–}Q_4$):** $T_Y = 2\,T_{\text{CLK}}$
   * **Green State ($Q_5\text{–}Q_7$):** $T_G = 3\,T_{\text{CLK}}$
   * **Total Cycle:** $T_{\text{cycle}} = 8\,T_{\text{CLK}}$

---

## Circuit Schematic & Simulation Verification

### 1. OrCAD Schematic & Transient Simulation
| OrCAD Circuit Schematic | OrCAD Transient Simulation Waveform |
| :---: | :---: |
| ![OrCAD Circuit Schematic](ORCAD_schematic.png) | ![OrCAD Simulation Waveform](ORCAD_simulation_result.png) |

### 2. Tinkercad Virtual Simulation
| Tinkercad Virtual Simulation |
| :---: |
| ![Tinkercad Simulation](Tinkercad_simulation.png) |

---

## PCB Layout, 3D View & DRC Verification

Designed and verified the PCB layout in **EasyEDA**, confirming that the Design Rule Check passed with **0 DRC errors**.

| EasyEDA PCB 3D View | DRC Verification (0 Errors) |
| :---: | :---: |
| ![PCB Layout 3D View](Layout_3D_view.png) | ![DRC Check Passed with 0 Errors](DRC_check.png) |

---

## Repository Files

* [`ICA report_merged.pdf`](ICA%20report_merged.pdf) — Complete group capstone project report
* [`Traffic Light Controller Review ppt final.pptx`](Traffic%20Light%20Controller%20Review%20ppt%20final.pptx) — Final review presentation slides
* [`PCB_PCB_Traffic_light_controller_2_2026-10-18 (5).pdf`](PCB_PCB_Traffic_light_controller_2_2026-10-18%20(5).pdf) — PCB layout design PDF
* `ORCAD_schematic.png` — Circuit schematic with NE555, CD4017, diodes, resistors, and LEDs
* `ORCAD_simulation_result.png` — Transient waveform showing clock and Red/Yellow/Green sequences
* `Tinkercad_simulation.png` — Virtual simulation view
* `Layout_3D_view.png` — EasyEDA PCB layout 3D component view
* `DRC_check.png` — EasyEDA design check showing **0 DRC errors**
