# Traffic Light Controller (NE555 Timer & CD4017 Decade Counter)

A group capstone project for **B.Tech ECE (Semester V, Section TT-5)** at **Aditya University**, implementing a repeating **Red → Yellow → Green** traffic signal sequence using an **NE555 timer** (astable clock pulse generator) and a **CD4017 decade counter** (sequential state controller) with diode-OR output decoding and $220\;\Omega$ LED current-limiting resistors[cite: 2, 3, 16].

> **Team & My Contribution Note:** This was a collaborative group capstone project. **My roles were circuit simulation & functional verification (using OrCAD and Tinkercad) and PCB layout design & verification (using EasyEDA, passing DRC with 0 errors).** Physical hardware board work was completed by teammates; since physical hardware cannot be uploaded to GitHub, this repository showcases the simulation visuals, PCB layout, 3D view, DRC check, and project files[cite: 2, 3, 16, 39].

---

## Project Roles & Multi-Tool Workflow

| Tool / Platform | Role in This Project | Contribution & Key Outcome |
| :--- | :--- | :--- |
| **OrCAD** | Circuit schematic & transient simulation | **My role:** Verified clock pulses and sequential Red, Yellow, and Green states[cite: 18, 25] |
| **Tinkercad** | Virtual circuit simulation & verification | **My role:** Validated circuit behavior and LED sequence progression[cite: 20, 24] |
| **EasyEDA** | PCB layout design, 3D view & DRC check | **My role:** Created routed PCB layout, reviewed 3D view, and passed DRC with **0 errors**[cite: 22, 39] |
| **Physical Hardware** | Hardware board realization | Completed by teammates; documented via layout visuals and verification records[cite: 2, 19, 22] |

---

## How the Circuit Works

1. **Clock Generation (NE555 Timer):** Operates in astable mode with an RC timing network ($R_A = 47\text{ k}\Omega$, $R_B = 68\text{ k}\Omega$, $C = 10\;\mu\text{F}$ reference values in report) to generate periodic clock pulses[cite: 10, 17]:
   $$T_H \approx 0.693(R_A + R_B)C, \quad T_L \approx 0.693(R_B)C, \quad T_{\text{CLK}} = T_H + T_L$$
2. **Sequential State Logic (CD4017 Decade Counter):** Steps through decoded outputs on each clock pulse, combining states through diodes and $220\;\Omega$ current-limiting resistors to drive Red, Yellow, and Green LEDs[cite: 10, 11, 16].
3. **Timing Allocation:**
   * **Red State ($Q_0\text{–}Q_2$):** $T_R = 3\,T_{\text{CLK}}$
   * **Yellow State ($Q_3\text{–}Q_4$):** $T_Y = 2\,T_{\text{CLK}}$
   * **Green State ($Q_5\text{–}Q_7$):** $T_G = 3\,T_{\text{CLK}}$
   * **Full Cycle:** $T_{\text{cycle}} = 8\,T_{\text{CLK}}$[cite: 25, 26]

---

## Simulation & Functional Verification

### OrCAD Schematic & Transient Simulation
| Circuit Schematic (OrCAD) | Transient Simulation Waveform (OrCAD) |
| :---: | :---: |
| ![OrCAD Circuit Schematic](ORCAD_schematic.png) | ![OrCAD Simulation Waveform](ORCAD_simulation_result.png) |

### Tinkercad Virtual Simulation
| Virtual Simulation View (Tinkercad) |
| :---: |
| ![Tinkercad Simulation](Tinkercad_simulation.png) |

---

## PCB Layout, 3D View & DRC Verification

PCB layout was designed and verified in **EasyEDA**, passing Design Rule Check with **0 DRC errors**[cite: 39].

| EasyEDA PCB 3D View | DRC Verification (0 Errors) |
| :---: | :---: |
| ![PCB Layout 3D View](Layout_3D_view.png) | ![DRC Check Passed with 0 Errors](DRC_check.png) |

---

## Repository Files

* [`ICA report_merged.pdf`](ICA%20report_merged.pdf) — Group capstone project report[cite: 39]
* [`Traffic Light Controller Review ppt final.pptx`](Traffic%20Light%20Controller%20Review%20ppt%20final.pptx) — Final review presentation[cite: 39]
* [`PCB_PCB_Traffic_light_controller_2_2026-10-18 (5).pdf`](PCB_PCB_Traffic_light_controller_2_2026-10-18%20(5).pdf) — PCB routing layout PDF[cite: 32, 39]
* `ORCAD_schematic.png` — Schematic diagram with NE555, CD4017, diodes, resistors, and LEDs[cite: 16, 39]
* `ORCAD_simulation_result.png` — Transient waveform of clock and Red/Yellow/Green outputs[cite: 18, 25, 39]
* `Tinkercad_simulation.png` — Virtual circuit simulation screenshot[cite: 20, 39]
* `Layout_3D_view.png` — EasyEDA 3D PCB view[cite: 39]
* `DRC_check.png` — EasyEDA DRC verification screenshot (**0 DRC errors**)[cite: 39]
