# Design and Implementation of an MPPT Controller for Photovoltaic Systems

**B.Sc. graduation project · Electronics and Communications Engineering · Al-Muthanna University · April 2026**

We compared five maximum power point tracking (MPPT) algorithms in MATLAB/Simulink, modeled a DC–DC buck converter in Proteus, and built an Arduino-controlled prototype. The design addresses a practical trade-off: how quickly can the controller respond to changing sunlight while keeping power oscillations small once it reaches the maximum power point?

**[Read the full thesis (PDF, 86 pages)](./MPPT_Controller_for_Photovoltaic_Systems_Graduation_Thesis_2026.pdf)** · [Algorithm comparison](#algorithm-comparison) · [Waveform pairs](#simulated-and-measured-waveforms)

## Figure gallery

All 32 figures appear below in thesis order. Select any image to open the original at full resolution.

| Jump to | Figures |
| --- | --- |
| [System design](#system-design) | 3.1–3.2 |
| [MPPT algorithms](#mppt-algorithms) | 3.3–3.9 |
| [Converter design](#converter-design) | 3.10–3.11 |
| [MATLAB and Simulink](#matlab-and-simulink) | 4.1–4.7 |
| [Proteus simulation](#proteus-simulation) | 4.8–4.16 |
| [Hardware tests](#hardware-tests) | 4.17–4.21 |

### System design

The first two diagrams trace the project from the PV model to the laboratory bench.

#### Figure 3.1 · Research workflow

<p align="center">
  <a href="./docs/diagrams/fig-3-01-methodology.jpg"><img src="./docs/diagrams/fig-3-01-methodology.jpg" alt="Figure 3.1 — Research workflow" width="420"></a>
</p>

We started with a mathematical model of the photovoltaic (PV) source, then tested the tracking algorithms in Simulink. Proteus let us examine the switching circuit before we built and measured the prototype. *Thesis, p. 21.*

#### Figure 3.2 · Solar charge controller architecture

<p align="center">
  <a href="./docs/diagrams/fig-3-02-controller-architecture.jpg"><img src="./docs/diagrams/fig-3-02-controller-architecture.jpg" alt="Figure 3.2 — Solar charge controller architecture" width="900"></a>
</p>

Follow the power path from the panel to the buck converter and DC load. The feedback path returns voltage and current measurements to the controller, which adjusts the pulse-width modulation (PWM) duty cycle to move the panel toward its maximum power point. *Thesis, p. 23.*

[Back to figure index](#figure-gallery)

### MPPT algorithms

The five control methods share the same inputs and differ in how they update the duty cycle.

#### Figure 3.3 · MATLAB/Simulink simulation workflow

<p align="center">
  <a href="./docs/diagrams/fig-3-03-simulink-workflow.jpg"><img src="./docs/diagrams/fig-3-03-simulink-workflow.jpg" alt="Figure 3.3 — MATLAB/Simulink simulation workflow" width="420"></a>
</p>

At each sample, the model calculates panel power as **P = V × I**. Changes in voltage, current and power feed the selected tracking algorithm. Its new duty cycle determines how the converter loads the panel during the next interval. *Thesis, p. 29.*

#### Figure 3.4 · MPPT algorithm selection

<p align="center">
  <a href="./docs/diagrams/fig-3-04-algorithm-selector.png"><img src="./docs/diagrams/fig-3-04-algorithm-selector.png" alt="Figure 3.4 — MPPT algorithm selection" width="420"></a>
</p>

The mode input selects one of five algorithms. Each branch accepts the same voltage and current signals and returns a duty cycle, so the rest of the model stays the same across the five runs. *Thesis, p. 31.*

#### Figure 3.5 · Fixed-step Perturb and Observe

<p align="center">
  <a href="./docs/diagrams/fig-3-05-fixed-step-po.png"><img src="./docs/diagrams/fig-3-05-fixed-step-po.png" alt="Figure 3.5 — Fixed-step Perturb and Observe" width="420"></a>
</p>

Perturb and Observe (P&O) makes a small change and checks whether panel power increased. If power falls, the controller reverses direction. The fixed step keeps moving the operating point even when it is close to the peak. *Thesis, p. 34.*

#### Figure 3.6 · Incremental Conductance

<p align="center">
  <a href="./docs/diagrams/fig-3-06-incremental-conductance.jpg"><img src="./docs/diagrams/fig-3-06-incremental-conductance.jpg" alt="Figure 3.6 — Incremental Conductance" width="420"></a>
</p>

Incremental Conductance (INC) estimates the slope of the power–voltage curve. Near the peak, **ΔI/ΔV ≈ −I/V**, so the controller can hold the duty cycle. The separate branch for a near-zero voltage change avoids dividing by a very small number. *Thesis, p. 36.*

#### Figure 3.7 · Adaptive Perturb and Observe

<p align="center">
  <a href="./docs/diagrams/fig-3-07-adaptive-po.png"><img src="./docs/diagrams/fig-3-07-adaptive-po.png" alt="Figure 3.7 — Adaptive Perturb and Observe" width="420"></a>
</p>

Adaptive P&O varies the step size with the magnitude of the power change. A large change permits a larger correction, while a small change calls for a finer adjustment near the peak. *Thesis, p. 37.*

#### Figure 3.8 · Variable-step Incremental Conductance

<p align="center">
  <a href="./docs/diagrams/fig-3-08-variable-step-inc.jpg"><img src="./docs/diagrams/fig-3-08-variable-step-inc.jpg" alt="Figure 3.8 — Variable-step Incremental Conductance" width="420"></a>
</p>

The controller uses the conductance error to set the duty-cycle step between **0.0005 and 0.01**. The sign selects the direction of the correction, and the magnitude determines how far to move. Near zero error, the controller holds its setting. *Thesis, p. 39.*

#### Figure 3.9 · Hybrid control logic

<p align="center">
  <a href="./docs/diagrams/fig-3-09-hybrid.png"><img src="./docs/diagrams/fig-3-09-hybrid.png" alt="Figure 3.9 — Hybrid control logic" width="420"></a>
</p>

The hybrid controller compares the absolute change in power with a threshold. It uses INC above the threshold and P&O for smaller changes, then limits the resulting duty cycle before the next sample. *Thesis, p. 40.*

[Back to figure index](#figure-gallery)

### Converter design

The next two diagrams connect the control logic to the switching hardware.

#### Figure 3.10 · PV source, buck converter and feedback paths

<p align="center">
  <a href="./docs/diagrams/fig-3-10-buck-system.jpg"><img src="./docs/diagrams/fig-3-10-buck-system.jpg" alt="Figure 3.10 — PV source, buck converter and feedback paths" width="900"></a>
</p>

The upper path carries power through the switch, inductor and output filter to the load. The lower path shows how the Arduino uses sensor readings to change the PWM command, closing the control loop. *Thesis, p. 42.*

#### Figure 3.11 · Proteus implementation workflow

<p align="center">
  <a href="./docs/diagrams/fig-3-11-proteus-workflow.jpg"><img src="./docs/diagrams/fig-3-11-proteus-workflow.jpg" alt="Figure 3.11 — Proteus implementation workflow" width="420"></a>
</p>

The Proteus workflow connects the buck stage to the IR2104 driver, adds voltage and current sensing, and runs the controller. The virtual terminal then shows how the readings change as the Arduino updates the duty cycle. *Thesis, p. 44.*

[Back to figure index](#figure-gallery)

### MATLAB and Simulink

All five simulations use the same solar profile. The plots use different vertical scales, so check the axis labels before comparing amplitudes.

#### Figure 4.1 · Irradiance and cell temperature over the simulated day

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-01-irradiance-temperature.png"><img src="./docs/matlab-simulink/fig-4-01-irradiance-temperature.png" alt="Figure 4.1 — Irradiance and cell temperature over the simulated day" width="900"></a>
</p>

The upper plot shows irradiance rising from **200 to 800 W/m²** in the first second, reaching **1,000 W/m²** at 3 s, then falling to **200 W/m²** at 5 s. The lower plot shows the modeled cell temperature following the same profile from 29 to 45 °C and back. *Thesis, p. 47.*

#### Figure 4.2 · Complete Simulink model of the MPPT charge controller

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-02-simulink-model.png"><img src="./docs/matlab-simulink/fig-4-02-simulink-model.png" alt="Figure 4.2 — Complete Simulink model of the MPPT charge controller" width="900"></a>
</p>

Read the model from left to right. The solar inputs drive the PV array, the measurement signals feed the MPPT block, and the PWM generator drives the converter switch. The scope at the upper right records the response. *Thesis, p. 49.*

#### Figure 4.3 · PV power with fixed-step Perturb and Observe

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-03-power-po.png"><img src="./docs/matlab-simulink/fig-4-03-power-po.png" alt="Figure 4.3 — PV power with fixed-step Perturb and Observe" width="900"></a>
</p>

The yellow power trace oscillates most visibly at startup. The oscillations shrink as irradiance rises, and the trace reaches its maximum near the 3 s peak in the input profile. *Thesis, p. 50.*

#### Figure 4.4 · PV power with Incremental Conductance

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-04-power-inc.png"><img src="./docs/matlab-simulink/fig-4-04-power-inc.png" alt="Figure 4.4 — PV power with Incremental Conductance" width="900"></a>
</p>

During the first ramp, successive peaks and troughs move closer together. The trace becomes smoother after the 1 s change in slope. A short disturbance appears again when irradiance starts to fall near 3 s. *Thesis, p. 51.*

#### Figure 4.5 · PV power with adaptive Perturb and Observe

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-05-power-adaptive-po.png"><img src="./docs/matlab-simulink/fig-4-05-power-adaptive-po.png" alt="Figure 4.5 — PV power with adaptive Perturb and Observe" width="900"></a>
</p>

The initial oscillations diminish as the controller adjusts its step size. Around the 3 s peak, the trace changes direction with the irradiance profile. Table 4.2 rates its steady-state ripple below that of fixed-step P&O. *Thesis, p. 52.*

#### Figure 4.6 · PV power with variable-step Incremental Conductance

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-06-power-variable-step-inc.png"><img src="./docs/matlab-simulink/fig-4-06-power-variable-step-inc.png" alt="Figure 4.6 — PV power with variable-step Incremental Conductance" width="900"></a>
</p>

Look at the intervals just after 1 s and 3 s. The oscillations fade as the controller reduces its step size. The thesis ranks this method highest for settling time and steady-state ripple under the simulated profile. *Thesis, p. 53.*

#### Figure 4.7 · PV power with hybrid tracking

<p align="center">
  <a href="./docs/matlab-simulink/fig-4-07-power-hybrid.png"><img src="./docs/matlab-simulink/fig-4-07-power-hybrid.png" alt="Figure 4.7 — PV power with hybrid tracking" width="900"></a>
</p>

The early oscillations give way to a smoother rise toward the 3 s peak. The trace shows the combined response of the two methods. Identifying the exact handover times would require a separate record of the selected mode. *Thesis, p. 54.*

[Back to figure index](#figure-gallery)

### Proteus simulation

The schematic and virtual instruments show how the converter responds during startup and over individual switching cycles.

#### Figure 4.8 · Proteus schematic of the MPPT buck converter

<p align="center">
  <a href="./docs/proteus.png"><img src="./docs/proteus.png" alt="Figure 4.8 — Proteus schematic of the MPPT buck converter"></a>
</p>

The Arduino Micro sends PWM to the IR2104 gate driver, which drives the buck converter’s MOSFET. The inductor and output capacitors smooth the switched voltage. Voltage dividers and the ACS712 provide feedback to the controller. *Thesis, p. 58.*

#### Figure 4.9 · Gate drive PWM signal

<p align="center">
  <a href="./docs/proteus/fig-4-09-gate-pwm.png"><img src="./docs/proteus/fig-4-09-gate-pwm.png" alt="Figure 4.9 — Gate drive PWM signal"></a>
</p>

The yellow pulse shows the gate command going high and returning low. Its width gives the on-time. Calculating duty cycle also requires the duration of a complete switching period, as illustrated by the repeating pulses in Figure 4.18. *Thesis, p. 60.*

#### Figure 4.10 · PV input voltage during startup

<p align="center">
  <a href="./docs/proteus/fig-4-10-pv-voltage.png"><img src="./docs/proteus/fig-4-10-pv-voltage.png" alt="Figure 4.10 — PV input voltage during startup"></a>
</p>

The input voltage overshoots at startup. Each successive peak is smaller, revealing a damped response as the converter moves toward its operating point. *Thesis, p. 61.*

#### Figure 4.11 · Voltage across the load

<p align="center">
  <a href="./docs/proteus/fig-4-11-load-voltage.png"><img src="./docs/proteus/fig-4-11-load-voltage.png" alt="Figure 4.11 — Voltage across the load"></a>
</p>

The sharp initial peak gives way to a slower downward slope across the displayed interval. This view captures the startup response. Figure 4.15 uses a shorter time scale to reveal the ripple between switching cycles. *Thesis, p. 62.*

#### Figure 4.12 · Voltage at the output of the inductor

<p align="center">
  <a href="./docs/proteus/fig-4-12-inductor-output-voltage.png"><img src="./docs/proteus/fig-4-12-inductor-output-voltage.png" alt="Figure 4.12 — Voltage at the output of the inductor"></a>
</p>

The voltage at the output side of the inductor rings briefly and then settles. The shrinking oscillations show how the inductor and capacitors exchange energy after startup. Figure 4.14 shows the current through the inductor. *Thesis, p. 63.*

#### Figure 4.13 · Switching-node voltage

<p align="center">
  <a href="./docs/proteus/fig-4-13-switching-node.png"><img src="./docs/proteus/fig-4-13-switching-node.png" alt="Figure 4.13 — Switching-node voltage"></a>
</p>

The switching node changes voltage sharply each time the MOSFET switches. Compare these pulses with the smoother load voltage in Figure 4.11 to see how the output filter changes the waveform. *Thesis, p. 64.*

#### Figure 4.14 · Inductor current

<p align="center">
  <a href="./docs/proteus/fig-4-14-inductor-current.png"><img src="./docs/proteus/fig-4-14-inductor-current.png" alt="Figure 4.14 — Inductor current"></a>
</p>

The current rises while the switch supplies energy to the inductor and falls as the inductor releases energy. The repeating triangular ramps are characteristic of buck-converter operation. *Thesis, p. 65.*

#### Figure 4.15 · Output voltage ripple

<p align="center">
  <a href="./docs/proteus/fig-4-15-output-ripple.png"><img src="./docs/proteus/fig-4-15-output-ripple.png" alt="Figure 4.15 — Output voltage ripple"></a>
</p>

The small repeating variation rides on the DC output. During each switching cycle, the output capacitor charges or discharges according to the difference between inductor current and load current. *Thesis, p. 66.*

#### Figure 4.16 · Virtual terminal readings

<p align="center">
  <a href="./docs/proteus/fig-4-16-virtual-terminal.png"><img src="./docs/proteus/fig-4-16-virtual-terminal.png" alt="Figure 4.16 — Virtual terminal readings"></a>
</p>

Each line pairs the charging state and duty command with voltage, current and output power. The **BULK** and **FLOAT** labels make it possible to follow state changes alongside the electrical readings. *Thesis, p. 67.*

[Back to figure index](#figure-gallery)

### Hardware tests

We tested the prototype with a PV panel and a regulated DC supply. The oscilloscope captures document one set of laboratory conditions. They do not establish efficiency across the full operating range.

#### Figure 4.17 · Prototype and laboratory setup

<p align="center">
  <a href="./docs/prototype.jpg"><img src="./docs/prototype.jpg" alt="Figure 4.17 — Prototype and laboratory setup" width="900"></a>
</p>

The top photographs show multimeter checks with the PV panel connected. The lower photographs show the assembled board and the oscilloscope test bench. We also used a regulated DC supply for repeatable input conditions. *Thesis, p. 69.*

#### Figure 4.18 · Gate drive PWM signal

<p align="center">
  <a href="./docs/oscilloscope/fig-4-18-gate-pwm.jpg"><img src="./docs/oscilloscope/fig-4-18-gate-pwm.jpg" alt="Figure 4.18 — Gate drive PWM signal"></a>
</p>

The repeated high and low intervals show the gate command on the physical circuit. Compare the width of a high interval with the distance between consecutive rising edges to see the fraction of each cycle spent on. *Thesis, p. 70.*

#### Figure 4.19 · Switching-node voltage during the transient

<p align="center">
  <a href="./docs/oscilloscope/fig-4-19-switching-node.jpg"><img src="./docs/oscilloscope/fig-4-19-switching-node.jpg" alt="Figure 4.19 — Switching-node voltage during the transient"></a>
</p>

The oscillations have their largest amplitude at the left of the capture and decay toward the right. This view shows how the transient develops over time, while Figure 4.13 shows individual simulated switching pulses. *Thesis, p. 72.*

#### Figure 4.20 · Inductor current ripple

<p align="center">
  <a href="./docs/oscilloscope/fig-4-20-inductor-current.jpg"><img src="./docs/oscilloscope/fig-4-20-inductor-current.jpg" alt="Figure 4.20 — Inductor current ripple" width="900"></a>
</p>

The measured current has a short rising ramp and a longer falling ramp. The thesis identifies this operating point as continuous conduction, where the inductor retains current between switching cycles. *Thesis, p. 74.*

#### Figure 4.21 · Output voltage ripple

<p align="center">
  <a href="./docs/oscilloscope/fig-4-21-output-ripple.jpg"><img src="./docs/oscilloscope/fig-4-21-output-ripple.jpg" alt="Figure 4.21 — Output voltage ripple"></a>
</p>

At **20 mV per division**, the oscilloscope reveals a narrow band of variation on the output. Compare it with the regular sawtooth in Figure 4.15. The laboratory trace also includes high-frequency variation visible at this scale. *Thesis, p. 76.*

[Back to figure index](#figure-gallery)

## Algorithm comparison

| MPPT algorithm | Settling time | Steady-state power ripple |
| --- | --- | --- |
| Perturb and Observe (P&O) | Slow | High |
| Incremental Conductance (INC) | Fast | Low |
| Adaptive P&O | Fast | Medium |
| **Variable-step INC** | **Very fast** | **Very low** |
| Hybrid INC and P&O | Fast | Low to medium |

*Source: Table 4.2, p. 56. These are qualitative ratings from the Simulink study.*

**Variable-step INC settled fastest and showed the least ripple** under this profile. The hardware tests examined converter behavior separately. They did not compare all five algorithms on the bench.

## Simulated and measured waveforms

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
