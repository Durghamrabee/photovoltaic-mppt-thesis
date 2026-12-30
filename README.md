# Design and Implementation of an MPPT Controller for Photovoltaic Systems

**B.Sc. graduation project · Electronics and Communications Engineering · Al-Muthanna University · April 2026**

We compared five maximum power point tracking (MPPT) algorithms in MATLAB/Simulink, modeled a DC–DC buck converter in Proteus, and built an Arduino-controlled prototype. The design addresses a practical trade-off: how quickly can the controller respond to changing sunlight while keeping power oscillations small once it reaches the maximum power point?

**[Read the full thesis (PDF, 86 pages)](./MPPT_Controller_for_Photovoltaic_Systems_Graduation_Thesis_2026.pdf)** · [Algorithm comparison](#algorithm-comparison) · [Hardware tests](#hardware-tests)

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

<details>
<summary>View the Proteus schematic (Figure 4.8, p. 58)</summary>

![Proteus circuit showing the Arduino Micro, IR2104 driver, MOSFET buck stage and sensing circuits](./docs/proteus.png)

</details>

We tested the prototype with a photovoltaic panel and a regulated DC supply. Oscilloscope captures show the gate signal, switching-node voltage, inductor current and output ripple. The inductor current remained above zero during the recorded interval, consistent with continuous conduction at that operating point.

The laboratory tests covered a limited power range. The thesis leaves a full efficiency and thermal characterization for future work.

## Guide to the thesis

| Topic | Pages |
| --- | --- |
| Variable-step and hybrid control logic | 38–41 |
| Simulated sunlight profile and power traces | 47–56 |
| Proteus circuit, components and switching waveforms | 57–68 |
| Prototype photographs and oscilloscope captures | 69–78 |
| Limitations and future work | 82–83 |

This repository contains the thesis and selected figures. The Simulink model, Proteus project and Arduino firmware are not included.

**Authors** · Durgham Rabee and Zainab Zahed  
**Supervisor** · Dr. Aws H. Jrew  
College of Engineering, Al-Muthanna University, Iraq
