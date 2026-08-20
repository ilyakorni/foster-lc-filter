<p align="center">
  <a href="README.md">Русский</a> | <b>English</b> | <a href="README.de.md">Deutsch</a>
</p>

# Dual-Section LC Filter Based on Foster's 1st Canonical Form

This repository contains the analytical synthesis of a reactive one-port network using Foster's 1st canonical form (Mathcad) and circuit simulation verification (Micro-Cap). 

The device is a dual-section LC filter structure with a 50 Ohm system impedance and two attenuation poles (transmission zeroes) at 90 kHz and 110 kHz, synthesized via partial fraction expansion of the reactance function $Z(s)$ according to Foster's reactance theorem.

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
│       ├── calc_analytical_synthesis.png      # Screenshot of the Mathcad calculation sheet (combined)
│       ├── calc_analytical_synthesis_1.png    # Mathcad listing: initial frequencies and scaling factor A
│       ├── calc_analytical_synthesis_2.png    # Mathcad listing: pole residues and component values
│       ├── simulation_circuit_schematic.png   # Micro-Cap circuit schematic diagram
│       ├── simulation_frequency_response.png  # Magnitude (dB) frequency response plot
│       └── simulation_input_impedance.png     # Input impedance magnitude |Z_in(f)| and phase plots
├── .gitignore                                 # Git ignore patterns for EDA temporary files and OS metadata
├── LICENSE                                    # CERN Open Hardware Licence Version 2 - Permissive
├── README.de.md                               # German localized documentation
├── README.en.md                               # English localized documentation
└── README.md                                  # Russian localized documentation
```

---

## 2. Analytical Calculation & Foster Synthesis

According to Foster's reactance theorem, the driving-point impedance $Z(s)$ of the dual-section reactive network is expressed in the 1st Foster canonical form (series connection of capacitors and parallel LC resonant tanks):

$$Z(s) = \frac{\alpha_0}{s} + \frac{2\alpha_2 s}{s^2 + \omega_2^2} + \frac{\alpha_{02}}{s} + \frac{2\alpha_{22} s}{s^2 + \omega_4^2} = \frac{1}{s C_0} + \frac{1}{s C_2 + \frac{1}{s L_2}} + \frac{1}{s C_{02}} + \frac{1}{s C_{22} + \frac{1}{s L_{22}}}$$

### Design Specifications
- Characteristic system impedance: $Z = 50\,\Omega$
- **Section 1 parameters:**
  - $f_0 = 70\text{ kHz}$ ($70 \cdot 10^3\text{ Hz}$)
  - $f_1 = 75\text{ kHz}$ ($75 \cdot 10^3\text{ Hz}$)
  - $f_2 = 90\text{ kHz}$ ($90 \cdot 10^3\text{ Hz}$) — first attenuation pole
- **Section 2 parameters:**
  - $f_r = 95\text{ kHz}$ ($95 \cdot 10^3\text{ Hz}$) — matching frequency
  - $f_3 = 100\text{ kHz}$ ($100 \cdot 10^3\text{ Hz}$)
  - $f_4 = 110\text{ kHz}$ ($110 \cdot 10^3\text{ Hz}$) — second attenuation pole

### Mathematical Derivation

1. Angular frequencies:
   $$\omega_0 = 2\pi \cdot f_0 = 4.398 \cdot 10^5\text{ rad/s}$$
   $$\omega_1 = 2\pi \cdot f_1 = 4.712 \cdot 10^5\text{ rad/s}$$
   $$\omega_2 = 2\pi \cdot f_2 = 5.655 \cdot 10^5\text{ rad/s}$$
   $$\omega_r = 2\pi \cdot f_r = 5.969 \cdot 10^5\text{ rad/s}$$
   $$\omega_3 = 2\pi \cdot f_3 = 6.283 \cdot 10^5\text{ rad/s}$$
   $$\omega_4 = 2\pi \cdot f_4 = 6.912 \cdot 10^5\text{ rad/s}$$

2. Scaling parameter $A$:
   $$A = \omega_r \cdot Z \cdot \frac{(\omega_0^2 - \omega_1^2)(\omega_r^2 - \omega_3^2)}{(\omega_0^2 - \omega_2^2)(\omega_r^2 - \omega_4^2)} = 2.144 \cdot 10^6$$

3. Residues at poles:
   - For Section 1 (pole $\omega_2$):
     $$\alpha_0 = A \cdot \frac{\omega_1^2}{\omega_2^2} = 1.489 \cdot 10^6\text{ rad/s}\cdot\Omega$$
     $$\alpha_2 = \frac{A}{2} \left(1 - \frac{\omega_1^2}{\omega_2^2}\right) = 3.276 \cdot 10^5\text{ rad/s}\cdot\Omega$$
   - For Section 2 (pole $\omega_4$):
     $$\alpha_{02} = A \cdot \frac{\omega_3^2}{\omega_4^2} = 1.772 \cdot 10^6\text{ rad/s}\cdot\Omega$$
     $$\alpha_{22} = \frac{A}{2} \left(1 - \frac{\omega_3^2}{\omega_4^2}\right) = 1.860 \cdot 10^5\text{ rad/s}\cdot\Omega$$

4. Foster canonical component values:
   - **Section 1:**
     - Series capacitor:
       $$C_0 = \frac{1}{\alpha_0} = 671.648 \cdot 10^{-9}\text{ F} = 671.648\text{ nF}$$
     - Parallel tank capacitor:
       $$C_2 = \frac{1}{2 \cdot \alpha_2} = 1.526 \cdot 10^{-6}\text{ F} = 1.526\,\mu\text{F}$$
     - Parallel tank inductor:
       $$L_2 = \frac{2 \cdot \alpha_2}{\omega_2^2} = 2.049 \cdot 10^{-6}\text{ H} = 2.049\,\mu\text{H}$$
     - Tank 1 resonant frequency:
       $$f_{\text{res1}} = \frac{1}{2\pi \sqrt{L_2 \cdot C_2}} = 90.000\text{ kHz}$$
   - **Section 2:**
     - Series capacitor:
       $$C_{02} = \frac{1}{\alpha_{02}} = 564.371 \cdot 10^{-9}\text{ F} = 564.371\text{ nF}$$
     - Parallel tank capacitor:
       $$C_{22} = \frac{1}{2 \cdot \alpha_{22}} = 2.687 \cdot 10^{-6}\text{ F} = 2.687\,\mu\text{F}$$
     - Parallel tank inductor:
       $$L_{22} = \frac{2 \cdot \alpha_{22}}{\omega_4^2} = 778.950 \cdot 10^{-9}\text{ H} = 778.95\text{ nH} = 0.779\,\mu\text{H}$$
     - Tank 2 resonant frequency:
       $$f_{\text{res2}} = \frac{1}{2\pi \sqrt{L_{22} \cdot C_{22}}} = 110.000\text{ kHz}$$

<p align="center">
  <img src="docs/images/calc_analytical_synthesis.png" alt="Mathcad Foster Synthesis Calculation" width="600">
  <br>
  <em>Figure 1 — Foster synthesis derivation worksheet in Mathcad</em>
</p>

---

## 3. Micro-Cap Circuit Implementation

The dual-section Foster network is configured between matched source and load terminations:
- **Signal Generator**: AC source $V_1$ with internal resistance $R_1 = 50\,\Omega$.
- **Section 1**:
  - Series capacitor: $C_1 = 671.648\text{ nF}$.
  - Parallel resonant tank: $L_1 = 2.049\,\mu\text{H}$ and $C_5 = 1.526\,\mu\text{F}$ ($f_{p1} = 90\text{ kHz}$).
- **Section 2**:
  - Series capacitor: $C_3 = 564.371\text{ nF}$.
  - Parallel resonant tank: $L_2 = 778.95\text{ nH}$ and $C_4 = 2.687\,\mu\text{F}$ ($f_{p2} = 110\text{ kHz}$).
- **Load**: Matched termination $R_2 = 50\,\Omega$.

<p align="center">
  <img src="docs/images/simulation_circuit_schematic.png" alt="Micro-Cap Circuit Schematic" width="550">
  <br>
  <em>Figure 2 — Dual-section Foster filter schematic in Micro-Cap</em>
</p>

---

## 4. Simulation Results

Comprehensive small-signal AC frequency analysis was carried out in Micro-Cap across the 50 kHz to 200 kHz band.

### 4.1. Magnitude Frequency Response

<p align="center">
  <img src="docs/images/simulation_frequency_response.png" alt="Micro-Cap Frequency Response" width="700">
  <br>
  <em>Figure 3 — Magnitude frequency response (dB(v(R2)))</em>
</p>

- **First Transmission Zero**: At $f = 90.071\text{ kHz}$, transmission level drops to $-25.897\text{ dB}$.
- **Second Transmission Zero**: At $f = 110.069\text{ kHz}$, transmission level drops to $-26.536\text{ dB}$.
- **Notch Delta**: Across the $\Delta f = 19.998\text{ kHz}$ notch span, the attenuation variation is only $\Delta = -381.433\text{ mdB}$.

### 4.2. Input Impedance Analysis $Z_{in}(f)$ and Phase

<p align="center">
  <img src="docs/images/simulation_input_impedance.png" alt="Micro-Cap Input Impedance Zin(f)" width="700">
  <br>
  <em>Figure 4 — Magnitude of input impedance |v(1)/i(R1)| and input phase response ph(v(1))</em>
</p>

The input impedance characteristic $Z_{in}(f) = |v(1)/i(R_1)|$ directly verifies the analytical design criteria:
1. **Matching Frequency ($f_r = 95\text{ kHz}$)**:
   - At $f = 95.000\text{ kHz}$, the input impedance is $|Z_{in}| = 52.021\,\Omega$ (closely matching the system $50\,\Omega$ characteristic impedance) with phase $\text{ph}(v(1)) = -7.851^\circ$.
2. **High-Frequency Region ($f = 200\text{ kHz}$)**:
   - At $f = 200.000\text{ kHz}$, the input impedance remains $|Z_{in}| = 50.135\,\Omega$ with phase $\text{ph}(v(1)) = -2.098^\circ$, verifying wideband termination performance.

---

## License

Copyright (c) 2026 Ilya Kornilov

This source describes Open Hardware and is licensed under the CERN-OHL-P v2. 
You may redistribute and modify this source and make products using it under 
the terms of the CERN-OHL-P v2 (https://cern.ch/cern-ohl).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, 
INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A 
PARTICULAR PURPOSE. Please see the CERN-OHL-P v2 for applicable conditions.
