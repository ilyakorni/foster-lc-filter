<p align="center">
  <a href="README.md">Русский</a> | <b>English</b> | <a href="README.de.md">Deutsch</a>
</p>

# Foster 1st Canonical Form LC Filter (100 kHz)

This repository contains the analytical synthesis of a reactive one-port network using Foster's 1st canonical form (Mathcad) and circuit simulation verification (Micro-Cap). 

The device is an LC filter section with a 50 Ohm system impedance, 100 kHz passband operation, and a transmission zero (notch) at 110 kHz, synthesized via partial fraction expansion of the reactance function $Z(s)$ according to Foster's reactance theorem.

---

## 1. Project Structure

The standardized repository structure is organized as follows:

```
├── cad/
│   └── .gitkeep                               # Directory for 3D CAD mechanical and enclosure models
├── calculations/
│   └── elliptic_filter_synthesis.xmcd         # Analytical Foster synthesis worksheet in Mathcad 14.0
├── simulation/
│   └── elliptic_notch_filter.cir              # Circuit schematic and AC simulation in Micro-Cap 12
├── docs/
│   └── images/
│       ├── calc_analytical_synthesis.png      # Screenshot of the Mathcad calculation sheet
│       ├── simulation_circuit_schematic.png   # Micro-Cap circuit schematic diagram
│       ├── simulation_frequency_response.png  # Magnitude (dB) and Phase frequency response plots
│       └── simulation_input_impedance.png     # Input impedance magnitude |Z_in(f)| and phase plots
├── .gitignore                                 # Git ignore patterns for EDA temporary files and OS metadata
├── LICENSE                                    # CERN Open Hardware Licence Version 2 - Permissive
├── README.de.md                               # German localized documentation
├── README.en.md                               # English localized documentation
└── README.md                                  # Russian localized documentation
```

---

## 2. Analytical Calculation & Foster Synthesis

According to Foster's reactance theorem, the driving-point impedance $Z(s)$ of the reactive network is expressed in the 1st Foster canonical form (series connection of a capacitor and parallel LC resonant tanks):

$$Z(s) = \frac{\alpha_0}{s} + \frac{2\alpha_2 s}{s^2 + \omega_2^2} = \frac{1}{s C_0} + \frac{1}{s C_2 + \frac{1}{s L_2}}$$

### Design Specifications
- Reference passband frequency: $f_0 = 100\text{ kHz}$ ($100 \cdot 10^3\text{ Hz}$)
- Characteristic system impedance: $Z_0 = 50\,\Omega$
- Cutoff frequency: $f_c = 90\text{ kHz}$ ($90 \cdot 10^3\text{ Hz}$)
- Matching characteristic frequency: $f_Z = 95\text{ kHz}$ ($95 \cdot 10^3\text{ Hz}$)
- Attenuation pole frequency (notch): $f_p = 110\text{ kHz}$ ($110 \cdot 10^3\text{ Hz}$)

### Mathematical Derivation

1. Angular frequencies:
   $$\omega_Z = 2\pi \cdot f_Z = 5.969 \cdot 10^5\text{ rad/s}$$
   $$\omega_1 = 2\pi \cdot f_0 = 6.283 \cdot 10^5\text{ rad/s}$$
   $$\omega_0 = 2\pi \cdot f_c = 5.655 \cdot 10^5\text{ rad/s}$$
   $$\omega_2 = 2\pi \cdot f_p = 6.912 \cdot 10^5\text{ rad/s}$$

2. Scaling parameter $A$:
   $$A = \omega_Z \cdot Z_0 \cdot \frac{\omega_Z^2 - \omega_2^2}{\omega_Z^2 - \omega_1^2} = 9.413 \cdot 10^7$$

3. Residues at poles $\alpha_0$ and $\alpha_2$:
   $$\alpha_0 = A \cdot \frac{\omega_1^2}{\omega_2^2} = 7.779 \cdot 10^7\text{ rad/s}\cdot\Omega$$
   $$\alpha_2 = \frac{A}{2} \left(1 - \frac{\omega_1^2}{\omega_2^2}\right) = 8.168 \cdot 10^6\text{ rad/s}\cdot\Omega$$

4. Foster canonical component values:
   - Series capacitor:
     $$C_0 = \frac{1}{\alpha_0} = 12.855 \cdot 10^{-9}\text{ F} = 12.855\text{ nF}$$
   - Parallel tank capacitor:
     $$C_2 = \frac{1}{2 \cdot \alpha_2} = 61.214 \cdot 10^{-9}\text{ F} = 61.214\text{ nF}$$
   - Parallel tank inductor:
     $$L_2 = \frac{2 \cdot \alpha_2}{\omega_2^2} = 34.198 \cdot 10^{-6}\text{ H} = 34.198\text{ }\mu\text{H}$$

Resonant frequency of the $L_2 \parallel C_2$ tank:
$$f_{\text{res}} = \frac{1}{2\pi \sqrt{L_2 \cdot C_2}} = 110.000\text{ kHz}$$

<p align="center">
  <img src="docs/images/calc_analytical_synthesis.png" alt="Mathcad Foster Synthesis Calculation" width="400">
  <br>
  <em>Figure 1 — Foster synthesis derivation worksheet in Mathcad</em>
</p>

---

## 3. Micro-Cap Circuit Implementation

The 1st Foster canonical form network is configured between matched source and load terminations:
- **Signal Generator**: AC source $V_1$ with internal resistance $R_1 = 50\,\Omega$.
- **Series Foster Branch**: Capacitor $C_1 = C_0 = 12.855\text{ nF}$.
- **Parallel Foster Resonant Branch**: Tank formed by $L_1 = 34.198\,\mu\text{H}$ and $C_2 = 61.214\text{ nF}$, yielding infinite impedance at $110\text{ kHz}$.
- **Load**: Matched termination $R_2 = 50\,\Omega$.

<p align="center">
  <img src="docs/images/simulation_circuit_schematic.png" alt="Micro-Cap Circuit Schematic" width="500">
  <br>
  <em>Figure 2 — Foster filter section schematic in Micro-Cap</em>
</p>

---

## 4. Simulation Results

Comprehensive small-signal AC frequency analysis was carried out in Micro-Cap across the 50 kHz to 200 kHz band.

### 4.1. Transmission and Phase Response

<p align="center">
  <img src="docs/images/simulation_frequency_response.png" alt="Micro-Cap Frequency Response" width="700">
  <br>
  <em>Figure 3 — Magnitude response (dB(v(R2))) and phase response (ph(v(1)))</em>
</p>

- **Passband Transmission**: At $f = 100.220\text{ kHz}$, the output voltage across $R_2$ is $-6.025\text{ dB}$. After subtracting the nominal matched voltage divider level of $-6.021\text{ dB}$, net insertion loss is under $0.005\text{ dB}$.
- **Stopband Rejection at Transmission Zero**: At $f = 110.063\text{ kHz}$, transmission drops to $-74.227\text{ dB}$, providing $68.201\text{ dB}$ of relative rejection.
- **Phase Response**: The $\text{ph}(v(1))$ characteristic exhibits a smooth zero-crossing around antiresonance ($1.828^\circ$ at $100.220\text{ kHz}$ and $-0.136^\circ$ at $110.063\text{ kHz}$).

### 4.2. Input Impedance Analysis $Z_{in}(f)$

<p align="center">
  <img src="docs/images/simulation_input_impedance.png" alt="Micro-Cap Input Impedance Zin(f)" width="700">
  <br>
  <em>Figure 4 — Magnitude of input impedance |v(1)/i(R1)| and input phase response ph(v(1))</em>
</p>

The input impedance characteristic $Z_{in}(f) = |v(1)/i(R_1)|$ directly verifies the analytical Foster design criteria:
1. **Impedance Matching Point ($f_Z = 95\text{ kHz}$)**:
   - At $f = 95.008\text{ kHz}$, the input impedance is $|Z_{in}| = 49.942\,\Omega$, matching the specified nominal characteristic impedance $Z_0 = 50\,\Omega$ within $0.12\%$.
2. **Series Zero Point ($f_0 = 100\text{ kHz}$)**:
   - At the passband operating frequency ($f = 100.055\text{ kHz}$), the impedance drops to $|Z_{in}| = 1.220\,\Omega \approx 0\,\Omega$, enabling full power transmission into the load.
3. **Infinite Impedance Pole ($f_p = 110\text{ kHz}$)**:
   - Near $110\text{ kHz}$, $|Z_{in}| \to \infty$ due to the parallel resonance of the $L_1 \parallel C_2$ tank, producing a deep attenuation notch.

---

## License

Copyright (c) 2026 Ilya Kornilov

This source describes Open Hardware and is licensed under the CERN-OHL-P v2. 
You may redistribute and modify this source and make products using it under 
the terms of the CERN-OHL-P v2 (https://cern.ch/cern-ohl).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, 
INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A 
PARTICULAR PURPOSE. Please see the CERN-OHL-P v2 for applicable conditions.
