<p align="center">
  <a href="README.md">Русский</a> | <a href="README.en.md">English</a> | <b>Deutsch</b>
</p>

# Zweigliedriger LC-Filter nach der 1. kanonischen Foster-Form

Dieses Repository enthält die analytische Synthese eines Reaktanz-Zweipols nach der 1. kanonischen Foster-Form in Mathcad sowie die Schaltungssimulation in Micro-Cap.

Die Struktur bildet ein passives Filter mit einem System-Wellenwiderstand von 50 Ohm und zwei Dämpfungspolen (Übertragungsnullstellen) bei 90 kHz und 110 kHz, synthetisiert durch Partialbruchzerlegung der Reaktanzfunktion $Z(s)$ gemäß dem Fosterschen Reaktanztheorem.

---

## 1. Projektstruktur

Die standardisierte Repository-Struktur ist wie folgt gegliedert:

```
├── cad/
│   └── .gitkeep                               # Verzeichnis für 3D-CAD-Modelle und Gehäusekonstruktionen
├── calculations/
│   └── elliptic_filter_synthesis.xmcd         # Analytische Foster-Syntheseberechnung in Mathcad 14.0
├── simulation/
│   └── elliptic_notch_filter.cir              # Schaltplan und AC-Simulation in Micro-Cap 12
├── docs/
│   └── images/
│       ├── calc_analytical_synthesis.png      # Screenshot des Mathcad-Berechnungsblatts (kombiniert)
│       ├── calc_analytical_synthesis_1.png    # Mathcad: Ausgangsfrequenzen und Skalierungsfaktor A
│       ├── calc_analytical_synthesis_2.png    # Mathcad: Polresiduen und Bauteilwerte
│       ├── simulation_circuit_schematic.png   # Schaltplan des Filters in Micro-Cap
│       ├── simulation_frequency_response.png  # Amplitudenfrequenzgang (dB)
│       └── simulation_input_impedance.png     # Eingangsimpedanz |Z_in(f)| und Phasenfrequenzgang
├── .gitignore                                 # Ausschlussregeln für EDA-Zwischendateien und OS-Metadaten
├── LICENSE                                    # CERN Open Hardware Licence Version 2 - Permissive
├── README.de.md                               # Deutsche Dokumentation
├── README.en.md                               # Englische Dokumentation
└── README.md                                  # Russische Dokumentation
```

---

## 2. Analytische Berechnung & Foster-Synthese

Gemäß dem Fosterschen Reaktanztheorem für verlustlose Zweipole wird die Eingangsimpedanz $Z(s)$ der zweigliedrigen Struktur in der 1. kanonischen Foster-Form (Reihenschaltung von Kapazitäten und parallelen LC-Schwingkreisen) dargestellt:

$$Z(s) = \frac{\alpha_0}{s} + \frac{2\alpha_2 s}{s^2 + \omega_2^2} + \frac{\alpha_{02}}{s} + \frac{2\alpha_{22} s}{s^2 + \omega_4^2} = \frac{1}{s C_0} + \frac{1}{s C_2 + \frac{1}{s L_2}} + \frac{1}{s C_{02}} + \frac{1}{s C_{22} + \frac{1}{s L_{22}}}$$

### Entwurfsparameter
- Wellenwiderstand des Systems: $Z = 50\,\Omega$
- **Parameter des 1. Gliedes:**
  - $f_0 = 70\text{ kHz}$ ($70 \cdot 10^3\text{ Hz}$)
  - $f_1 = 75\text{ kHz}$ ($75 \cdot 10^3\text{ Hz}$)
  - $f_2 = 90\text{ kHz}$ ($90 \cdot 10^3\text{ Hz}$) — 1. Dämpfungspol
- **Parameter des 2. Gliedes:**
  - $f_r = 95\text{ kHz}$ ($95 \cdot 10^3\text{ Hz}$) — Anpassungsfrequenz
  - $f_3 = 100\text{ kHz}$ ($100 \cdot 10^3\text{ Hz}$)
  - $f_4 = 110\text{ kHz}$ ($110 \cdot 10^3\text{ Hz}$) — 2. Dämpfungspol

### Mathematische Herleitung

1. Kreisfrequenzen:
   $$\omega_0 = 2\pi \cdot f_0 = 4.398 \cdot 10^5\text{ rad/s}$$
   $$\omega_1 = 2\pi \cdot f_1 = 4.712 \cdot 10^5\text{ rad/s}$$
   $$\omega_2 = 2\pi \cdot f_2 = 5.655 \cdot 10^5\text{ rad/s}$$
   $$\omega_r = 2\pi \cdot f_r = 5.969 \cdot 10^5\text{ rad/s}$$
   $$\omega_3 = 2\pi \cdot f_3 = 6.283 \cdot 10^5\text{ rad/s}$$
   $$\omega_4 = 2\pi \cdot f_4 = 6.912 \cdot 10^5\text{ rad/s}$$

2. Skalierungsparameter $A$:
   $$A = \omega_r \cdot Z \cdot \frac{(\omega_0^2 - \omega_1^2)(\omega_r^2 - \omega_3^2)}{(\omega_0^2 - \omega_2^2)(\omega_r^2 - \omega_4^2)} = 2.144 \cdot 10^6$$

3. Residuen in den Polen:
   - Für das 1. Glied (Pol $\omega_2$):
     $$\alpha_0 = A \cdot \frac{\omega_1^2}{\omega_2^2} = 1.489 \cdot 10^6\text{ rad/s}\cdot\Omega$$
     $$\alpha_2 = \frac{A}{2} \left(1 - \frac{\omega_1^2}{\omega_2^2}\right) = 3.276 \cdot 10^5\text{ rad/s}\cdot\Omega$$
   - Für das 2. Glied (Pol $\omega_4$):
     $$\alpha_{02} = A \cdot \frac{\omega_3^2}{\omega_4^2} = 1.772 \cdot 10^6\text{ rad/s}\cdot\Omega$$
     $$\alpha_{22} = \frac{A}{2} \left(1 - \frac{\omega_3^2}{\omega_4^2}\right) = 1.860 \cdot 10^5\text{ rad/s}\cdot\Omega$$

4. Bauelementewerte der Foster-Schaltung:
   - **1. Glied:**
     - Reihenkapazität:
       $$C_0 = \frac{1}{\alpha_0} = 671.648 \cdot 10^{-9}\text{ F} = 671.648\text{ nF}$$
     - Parallelkreis-Kapazität:
       $$C_2 = \frac{1}{2 \cdot \alpha_2} = 1.526 \cdot 10^{-6}\text{ F} = 1.526\,\mu\text{F}$$
     - Parallelkreis-Induktivität:
       $$L_2 = \frac{2 \cdot \alpha_2}{\omega_2^2} = 2.049 \cdot 10^{-6}\text{ H} = 2.049\,\mu\text{H}$$
     - Resonanzfrequenz des 1. Kreises:
       $$f_{\text{res1}} = \frac{1}{2\pi \sqrt{L_2 \cdot C_2}} = 90.000\text{ kHz}$$
   - **2. Glied:**
     - Reihenkapazität:
       $$C_{02} = \frac{1}{\alpha_{02}} = 564.371 \cdot 10^{-9}\text{ F} = 564.371\text{ nF}$$
     - Parallelkreis-Kapazität:
       $$C_{22} = \frac{1}{2 \cdot \alpha_{22}} = 2.687 \cdot 10^{-6}\text{ F} = 2.687\,\mu\text{F}$$
     - Parallelkreis-Induktivität:
       $$L_{22} = \frac{2 \cdot \alpha_{22}}{\omega_4^2} = 778.950 \cdot 10^{-9}\text{ H} = 778.95\text{ nH} = 0.779\,\mu\text{H}$$
     - Resonanzfrequenz des 2. Kreises:
       $$f_{\text{res2}} = \frac{1}{2\pi \sqrt{L_{22} \cdot C_{22}}} = 110.000\text{ kHz}$$

<p align="center">
  <img src="docs/images/calc_analytical_synthesis.png" alt="Mathcad Foster-Synthese" width="600">
  <br>
  <em>Abbildung 1 — Berechnungsblatt der analytischen Foster-Synthese in Mathcad</em>
</p>

---

## 3. Schaltungsimplementierung in Micro-Cap

Die zweigliedrige Foster-Struktur ist zwischen Quelle und Last geschaltet:
- **Signalquelle**: Harmonische Spannungsquelle $V_1$ mit $R_1 = 50\,\Omega$.
- **1. Foster-Glied**:
  - Reihenkapazität: $C_1 = 671.648\text{ нФ}$.
  - Parallelschwingkreis: $L_1 = 2.049\,\mu\text{H}$ und $C_5 = 1.526\,\mu\text{F}$ ($f_{p1} = 90\text{ kHz}$).
- **2. Foster-Glied**:
  - Reihenkapazität: $C_3 = 564.371\text{ nF}$.
  - Parallelschwingkreis: $L_2 = 778.95\text{ nH}$ und $C_4 = 2.687\,\mu\text{F}$ ($f_{p2} = 110\text{ kHz}$).
- **Lastwiderstand**: Angepasster Abschluss $R_2 = 50\,\Omega$.

<p align="center">
  <img src="docs/images/simulation_circuit_schematic.png" alt="Micro-Cap Schaltplan" width="550">
  <br>
  <em>Abbildung 2 — Zweigliedrige Foster-Filterstruktur in Micro-Cap</em>
</p>

---

## 4. Simulationsergebnisse

In Micro-Cap wurde eine Kleinsignal-AC-Analyse im Frequenzbereich von 50 kHz bis 200 kHz durchgeführt.

### 4.1. Amplitudenfrequenzgang

<p align="center">
  <img src="docs/images/simulation_frequency_response.png" alt="Micro-Cap Frequenzgang" width="700">
  <br>
  <em>Abbildung 3 — Amplitudenfrequenzgang (dB(v(R2))) des Filters</em>
</p>

- **Erste Übertragungsnullstelle**: Bei $f = 90.071\text{ kHz}$ beträgt der Übertragungsfaktor $-25.897\text{ dB}$.
- **Zweite Übertragungsnullstelle**: Bei $f = 110.069\text{ kHz}$ beträgt der Übertragungsfaktor $-26.536\text{ dB}$.
- **Pegeldifferenz im Sperrbereich**: Über die Bandbreite von $\Delta f = 19.998\text{ kHz}$ beträgt die Variation lediglich $\Delta = -381.433\text{ mdB}$.

### 4.2. Eingangsimpedanzanalyse $Z_{in}(f)$ und Phase

<p align="center">
  <img src="docs/images/simulation_input_impedance.png" alt="Micro-Cap Eingangsimpedanz Zin(f)" width="700">
  <br>
  <em>Abbildung 4 — Frequenzabhängigkeit des Betrags der Eingangsimpedanz |v(1)/i(R1)| und der Phase ph(v(1))</em>
</p>

Die Eingangsimpedanzkennlinie $Z_{in}(f) = |v(1)/i(R_1)|$ bestätigt die Auslegungskriterien:
1. **Anpassungsfrequenz ($f_r = 95\text{ kHz}$)**:
   - Bei $f = 95.000\text{ kHz}$ beträgt der Eingangsimpedanzbetrag $|Z_{in}| = 52.021\,\Omega$ (nah am Nennwellenwiderstand $50\,\Omega$) mit einer Phase von $\text{ph}(v(1)) = -7.851^\circ$.
2. **Hochfrequenzbereich ($f = 200\text{ kHz}$)**:
   - Bei $f = 200.000\text{ kHz}$ liegt die Impedanz bei $|Z_{in}| = 50.135\,\Omega$ mit $\text{ph}(v(1)) = -2.098^\circ$, was eine breitbandige Anpassung belegt.

---

## Lizenz

Copyright (c) 2026 Ilya Kornilov

Diese Quelle beschreibt Open Hardware (offene Hardware) und ist unter der CERN-OHL-P v2 lizenziert. 
Sie dürfen diese Quelle unter den Bedingungen der CERN-OHL-P v2 (https://cern.ch/cern-ohl) 
weiterverbreiten, modifizieren und Produkte auf deren Grundlage herstellen.

Diese Quelle wird OHNE JEGLICHE AUSDRÜCKLICHE ODER STILLSCHWEIGENDE GEWÄHRLEISTUNG vertrieben, 
EINSCHLIESSLICH DER GEWÄHRLEISTUNG DER MARKTGÄNGIGKEIT, ZUFRIEDENSTELLENDEN QUALITÄT ODER EIGNUNG 
FÜR EINEN BESTIMMTEN ZWECK. Die geltenden Bedingungen entnehmen Sie bitte der CERN-OHL-P v2.
