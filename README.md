# Solar PV Maximum Power Point Tracking (MPPT) using P&O and Boost Converter

Simulink implementation of a standalone **213 W Solar PV** system with a **DC-DC Boost Converter**, **Perturb & Observe (P&O) MPPT** controller, and a **Discrete PI Voltage Loop** (`10 kHz` PWM).

## System Specifications
* **PV Module:** `1Soltech 1STH-215-P` (1 series module × 1 parallel string)
  * Rated $P_{mpp} = 213.15\text{ W}$, $V_{mpp} = 29.0\text{ V}$, $I_{mpp} = 7.35\text{ A}$ at $1000\text{ W/m}^2$, $25^\circ\text{C}$
* **Boost Converter & Filter Sizing ($f_{sw} = 10\text{ kHz}$):**
  * Input Decoupling RC Branch: $R_{in} = 0.1\ \Omega$, $C_{in} = 330\ \mu\text{F}$
  * Boost Inductor: $L = 2\text{ mH}$ (continuous conduction mode)
  * Output Filter Capacitor: $C_{out} = 680\ \mu\text{F}$
  * Resistive Load: $R_{load} = 17\ \Omega$
* **Control Architecture:**
  * **MPPT Algorithm:** Perturb & Observe (P&O) sampled at $1\text{ kHz}$ ($T_s = 1\text{ ms}$) with step size $\Delta V = 0.05\text{ V}$
  * **Voltage Controller:** Discrete PI controller ($K_p = 0.02$, $K_i = 1.5$) regulating $V_{PV} - V_{ref}$ at $T_s = 5\ \mu\text{s}$

## Simulation Results

### PV Output Power ($P_{PV}$ settles at ~213 W)
![PV Output Power](PPV_waveform.png)

### Load Output Voltage ($V_{out}$ settles at ~59 V)
![Load Output Voltage](Vout_waveform.png)
