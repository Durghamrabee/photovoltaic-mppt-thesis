# Design and Implementation of an MPPT Controller for Photovoltaic Systems

**B.Sc. graduation project · Electronics and Communications Engineering · Al-Muthanna University · April 2026**

We compared five maximum power point tracking (MPPT) algorithms in MATLAB/Simulink, modeled a DC–DC buck converter in Proteus, and built an Arduino-controlled prototype. The design addresses a practical trade-off: how quickly can the controller respond to changing sunlight while keeping power oscillations small once it reaches the maximum power point?

**[Read the full thesis (PDF, 86 pages)](./MPPT_Controller_for_Photovoltaic_Systems_Graduation_Thesis_2026.pdf)** · [Algorithm comparison](#algorithm-comparison) · [Hardware tests](#hardware-tests) · [Figure gallery](#figure-gallery)

![Prototype connected to a solar panel and multimeter, with close-ups of the converter board and oscilloscope test bench](./docs/prototype.jpg)

*Figure 4.17, p. 69. The prototype during solar panel and laboratory tests.*

## How the controller works

As irradiance and cell temperature change, the voltage at which a photovoltaic panel delivers maximum power shifts. The controller uses voltage and current measurements to adjust the pulse-width modulation (PWM) duty cycle. This changes the load the panel sees through the buck converter and moves its operating point along the power–voltage curve.

The **variable-step incremental conductance** algorithm uses larger duty-cycle steps when the conductance error is large and smaller steps as the error approaches zero. In the simulation, the step ranged from **0.0005 to 0.01** of the duty cycle (Section 3.4.8).

## Algorithm comparison

Each algorithm ran against the same five-second simulated solar day. Irradiance rose from 200 to 1,000 W/m² and fell back to 200 W/m². The model varied cell temperature with irradiance from 29 to 45 °C.

| MPPT algorithm | Settling time | Steady-state power ripple |
| --- | --- | --- |
| Perturb and Observe (P&O) | Slow | High |
| Incremental Conductance (INC) | Fast | Low |
| Adaptive P&O | Fast | Medium |
| **Variable-step INC** | **Very fast** | **Very low** |
| Hybrid INC and P&O | Fast | Low to medium |

*Source: Table 4.2, p. 56. These are qualitative ratings from the Simulink study.*

**Variable-step INC settled fastest and showed the least ripple** under this profile. The hardware tests examined converter behavior separately. They did not compare all five algorithms on the bench.

## Hardware tests

The Proteus model pairs an **Arduino Micro** with an **IR2104** gate driver and a MOSFET buck stage. Voltage dividers and an **ACS712** sensor provide voltage and current feedback.

[View the Proteus schematic](./docs/proteus.png) · [Compare the simulated and measured waveforms](#figure-gallery)

We tested the prototype with a photovoltaic panel and a regulated DC supply. Oscilloscope captures show the gate signal, switching-node voltage, inductor current and output ripple. The inductor current remained above zero during the recorded interval, consistent with continuous conduction at that operating point.

The laboratory tests covered a limited power range. The thesis leaves a full efficiency and thermal characterization for future work.

## Figure gallery

Open a section to browse the original figures or select an image to view it at full size. The page numbers match the thesis.

<details>
<summary><strong>MATLAB/Simulink · Model, inputs and five power traces</strong> · Figures 4.1–4.7</summary>

**Figure 4.1 · Irradiance and cell temperature over the simulated day** (p. 47)

[![Irradiance and cell temperature over the simulated day](./docs/matlab-simulink/fig-4-01-irradiance-temperature.png)](./docs/matlab-simulink/fig-4-01-irradiance-temperature.png)

**Figure 4.2 · Complete Simulink model of the MPPT charge controller** (p. 49)

[![Complete Simulink model of the MPPT charge controller](./docs/matlab-simulink/fig-4-02-simulink-model.png)](./docs/matlab-simulink/fig-4-02-simulink-model.png)

**Figure 4.3 · PV power with fixed-step Perturb and Observe** (p. 50)

[![PV power with fixed-step Perturb and Observe](./docs/matlab-simulink/fig-4-03-power-po.png)](./docs/matlab-simulink/fig-4-03-power-po.png)

**Figure 4.4 · PV power with Incremental Conductance** (p. 51)

[![PV power with Incremental Conductance](./docs/matlab-simulink/fig-4-04-power-inc.png)](./docs/matlab-simulink/fig-4-04-power-inc.png)

**Figure 4.5 · PV power with adaptive Perturb and Observe** (p. 52)

[![PV power with adaptive Perturb and Observe](./docs/matlab-simulink/fig-4-05-power-adaptive-po.png)](./docs/matlab-simulink/fig-4-05-power-adaptive-po.png)

**Figure 4.6 · PV power with variable-step Incremental Conductance** (p. 53)

[![PV power with variable-step Incremental Conductance](./docs/matlab-simulink/fig-4-06-power-variable-step-inc.png)](./docs/matlab-simulink/fig-4-06-power-variable-step-inc.png)

**Figure 4.7 · PV power with hybrid tracking** (p. 54)

[![PV power with hybrid tracking](./docs/matlab-simulink/fig-4-07-power-hybrid.png)](./docs/matlab-simulink/fig-4-07-power-hybrid.png)

</details>

<details>
<summary><strong>Proteus · Circuit, simulated waveforms and virtual terminal</strong> · Figures 4.8–4.16</summary>

**Figure 4.8 · Proteus schematic of the MPPT buck converter** (p. 58)

[![Proteus schematic of the MPPT buck converter](./docs/proteus.png)](./docs/proteus.png)

**Figure 4.9 · Gate drive PWM signal** (p. 60)

[![Gate drive PWM signal](./docs/proteus/fig-4-09-gate-pwm.png)](./docs/proteus/fig-4-09-gate-pwm.png)

**Figure 4.10 · PV input voltage during startup** (p. 61)

[![PV input voltage during startup](./docs/proteus/fig-4-10-pv-voltage.png)](./docs/proteus/fig-4-10-pv-voltage.png)

**Figure 4.11 · Voltage across the load** (p. 62)

[![Voltage across the load](./docs/proteus/fig-4-11-load-voltage.png)](./docs/proteus/fig-4-11-load-voltage.png)

**Figure 4.12 · Voltage at the output of the inductor** (p. 63)

[![Voltage at the output of the inductor](./docs/proteus/fig-4-12-inductor-output-voltage.png)](./docs/proteus/fig-4-12-inductor-output-voltage.png)

**Figure 4.13 · Switching-node voltage** (p. 64)

[![Switching-node voltage](./docs/proteus/fig-4-13-switching-node.png)](./docs/proteus/fig-4-13-switching-node.png)

**Figure 4.14 · Inductor current** (p. 65)

[![Inductor current](./docs/proteus/fig-4-14-inductor-current.png)](./docs/proteus/fig-4-14-inductor-current.png)

**Figure 4.15 · Output voltage ripple** (p. 66)

[![Output voltage ripple](./docs/proteus/fig-4-15-output-ripple.png)](./docs/proteus/fig-4-15-output-ripple.png)

**Figure 4.16 · Virtual terminal readings** (p. 67)

[![Virtual terminal readings](./docs/proteus/fig-4-16-virtual-terminal.png)](./docs/proteus/fig-4-16-virtual-terminal.png)

</details>

<details>
<summary><strong>Oscilloscope · Measurements from the physical prototype</strong> · Figures 4.18–4.21</summary>

**Figure 4.18 · Gate drive PWM signal** (p. 70)

[![Gate drive PWM signal](./docs/oscilloscope/fig-4-18-gate-pwm.jpg)](./docs/oscilloscope/fig-4-18-gate-pwm.jpg)

**Figure 4.19 · Switching-node voltage during the transient** (p. 72)

[![Switching-node voltage during the transient](./docs/oscilloscope/fig-4-19-switching-node.jpg)](./docs/oscilloscope/fig-4-19-switching-node.jpg)

**Figure 4.20 · Inductor current ripple** (p. 74)

[![Inductor current ripple](./docs/oscilloscope/fig-4-20-inductor-current.jpg)](./docs/oscilloscope/fig-4-20-inductor-current.jpg)

**Figure 4.21 · Output voltage ripple** (p. 76)

[![Output voltage ripple](./docs/oscilloscope/fig-4-21-output-ripple.jpg)](./docs/oscilloscope/fig-4-21-output-ripple.jpg)

</details>

<details>
<summary><strong>System architecture and algorithm flowcharts</strong> · Figures 3.1–3.11</summary>

**Figure 3.1 · Research workflow** (p. 21)

[![Research workflow](./docs/diagrams/fig-3-01-methodology.jpg)](./docs/diagrams/fig-3-01-methodology.jpg)

**Figure 3.2 · Solar charge controller architecture** (p. 23)

[![Solar charge controller architecture](./docs/diagrams/fig-3-02-controller-architecture.jpg)](./docs/diagrams/fig-3-02-controller-architecture.jpg)

**Figure 3.3 · MATLAB/Simulink simulation workflow** (p. 29)

[![MATLAB/Simulink simulation workflow](./docs/diagrams/fig-3-03-simulink-workflow.jpg)](./docs/diagrams/fig-3-03-simulink-workflow.jpg)

**Figure 3.4 · MPPT algorithm selection** (p. 31)

[![MPPT algorithm selection](./docs/diagrams/fig-3-04-algorithm-selector.png)](./docs/diagrams/fig-3-04-algorithm-selector.png)

**Figure 3.5 · Fixed-step Perturb and Observe** (p. 34)

[![Fixed-step Perturb and Observe](./docs/diagrams/fig-3-05-fixed-step-po.png)](./docs/diagrams/fig-3-05-fixed-step-po.png)

**Figure 3.6 · Incremental Conductance** (p. 36)

[![Incremental Conductance](./docs/diagrams/fig-3-06-incremental-conductance.jpg)](./docs/diagrams/fig-3-06-incremental-conductance.jpg)

**Figure 3.7 · Adaptive Perturb and Observe** (p. 37)

[![Adaptive Perturb and Observe](./docs/diagrams/fig-3-07-adaptive-po.png)](./docs/diagrams/fig-3-07-adaptive-po.png)

**Figure 3.8 · Variable-step Incremental Conductance** (p. 39)

[![Variable-step Incremental Conductance](./docs/diagrams/fig-3-08-variable-step-inc.jpg)](./docs/diagrams/fig-3-08-variable-step-inc.jpg)

**Figure 3.9 · Hybrid control logic** (p. 40)

[![Hybrid control logic](./docs/diagrams/fig-3-09-hybrid.png)](./docs/diagrams/fig-3-09-hybrid.png)

**Figure 3.10 · PV source, buck converter and feedback paths** (p. 42)

[![PV source, buck converter and feedback paths](./docs/diagrams/fig-3-10-buck-system.jpg)](./docs/diagrams/fig-3-10-buck-system.jpg)

**Figure 3.11 · Proteus implementation workflow** (p. 44)

[![Proteus implementation workflow](./docs/diagrams/fig-3-11-proteus-workflow.jpg)](./docs/diagrams/fig-3-11-proteus-workflow.jpg)

</details>

[Figure 4.17 · Prototype and test bench, p. 69](./docs/prototype.jpg)

### Simulated and measured waveforms

The simulation and bench tests used different operating conditions. Use these pairs to compare waveform shapes.

| Signal | Proteus | Oscilloscope |
| --- | --- | --- |
| Gate PWM | [Fig. 4.9](./docs/proteus/fig-4-09-gate-pwm.png) | [Fig. 4.18](./docs/oscilloscope/fig-4-18-gate-pwm.jpg) |
| Switching node | [Fig. 4.13](./docs/proteus/fig-4-13-switching-node.png) | [Fig. 4.19](./docs/oscilloscope/fig-4-19-switching-node.jpg) |
| Inductor current | [Fig. 4.14](./docs/proteus/fig-4-14-inductor-current.png) | [Fig. 4.20](./docs/oscilloscope/fig-4-20-inductor-current.jpg) |
| Output ripple | [Fig. 4.15](./docs/proteus/fig-4-15-output-ripple.png) | [Fig. 4.21](./docs/oscilloscope/fig-4-21-output-ripple.jpg) |

## Guide to the thesis

| Topic | Pages |
| --- | --- |
| Variable-step and hybrid control logic | 38–41 |
| Simulated sunlight profile and power traces | 47–56 |
| Proteus circuit, components and switching waveforms | 57–68 |
| Prototype photographs and oscilloscope captures | 69–78 |
| Limitations and future work | 82–83 |

This repository contains the thesis and all 32 numbered figures from Chapters 3 and 4. The Simulink model, Proteus project and Arduino firmware are not included.

**Authors** · Durgham Rabee and Zainab Zahed  
**Supervisor** · Dr. Aws H. Jrew  
College of Engineering, Al-Muthanna University, Iraq
