<p align="center">
  <a href="README.md">Русский</a> | <a href="README.en.md">English</a> | <b>Deutsch</b>
</p>

# LC-Filter nach der 1. kanonischen Foster-Form (100 kHz)

Dieses Repository enthält die analytische Synthese eines Reaktanz-Zweipols nach der 1. kanonischen Foster-Form in Mathcad sowie die Schaltungssimulation in Micro-Cap.

Die Struktur bildet ein passives Filterglied mit einem System-Wellenwiderstand von 50 Ohm, einer Durchlassfrequenz von 100 kHz und einer Übertragungsnullstelle (Dämpfungspol) bei 110 kHz, synthetisiert durch Partialbruchzerlegung der Reaktanzfunktion $Z(s)$ gemäß dem Fosterschen Reaktanztheorem.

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
│       ├── calc_analytical_synthesis.png      # Screenshot des Mathcad-Berechnungsblatts
│       ├── simulation_circuit_schematic.png   # Schaltplan des Filters in Micro-Cap
│       ├── simulation_frequency_response.png  # Amplituden- (dB) und Phasenfrequenzgang
│       └── simulation_input_impedance.png     # Eingangsimpedanz |Z_in(f)| und Phasenfrequenzgang
├── .gitignore                                 # Ausschlussregeln für EDA-Zwischendateien und OS-Metadaten
├── LICENSE                                    # CERN Open Hardware Licence Version 2 - Permissive
├── README.de.md                               # Deutsche Dokumentation
├── README.en.md                               # Englische Dokumentation
└── README.md                                  # Russische Dokumentation
```

---

## 2. Analytische Berechnung & Foster-Synthese

Gemäß dem Fosterschen Reaktanztheorem für verlustlose Zweipole wird die Eingangsimpedanz $Z(s)$ in der 1. kanonischen Foster-Form (Reihenschaltung einer Kapazität und paralleler LC-Schwingkreise) dargestellt:

$$Z(s) = \frac{\alpha_0}{s} + \frac{2\alpha_2 s}{s^2 + \omega_2^2} = \frac{1}{s C_0} + \frac{1}{s C_2 + \frac{1}{s L_2}}$$

### Entwurfsparameter
- Referenzfrequenz des Durchlassbereichs: $f_0 = 100\text{ kHz}$ ($100 \cdot 10^3\text{ Hz}$)
- Wellenwiderstand des Systems: $Z_0 = 50\,\Omega$
- Grenzfrequenz: $f_c = 90\text{ kHz}$ ($90 \cdot 10^3\text{ Hz}$)
- Anpassungsfrequenz: $f_Z = 95\text{ kHz}$ ($95 \cdot 10^3\text{ Hz}$)
- Dämpfungspolfrequenz (Kerbfrequenz): $f_p = 110\text{ kHz}$ ($110 \cdot 10^3\text{ Hz}$)

### Mathematische Herleitung

1. Kreisfrequenzen:
   $$\omega_Z = 2\pi \cdot f_Z = 5.969 \cdot 10^5\text{ rad/s}$$
   $$\omega_1 = 2\pi \cdot f_0 = 6.283 \cdot 10^5\text{ rad/s}$$
   $$\omega_0 = 2\pi \cdot f_c = 5.655 \cdot 10^5\text{ rad/s}$$
   $$\omega_2 = 2\pi \cdot f_p = 6.912 \cdot 10^5\text{ rad/s}$$

2. Skalierungsparameter $A$:
   $$A = \omega_Z \cdot Z_0 \cdot \frac{\omega_Z^2 - \omega_2^2}{\omega_Z^2 - \omega_1^2} = 9.413 \cdot 10^7$$

3. Residuen in den Polen $\alpha_0$ und $\alpha_2$:
   $$\alpha_0 = A \cdot \frac{\omega_1^2}{\omega_2^2} = 7.779 \cdot 10^7\text{ rad/s}\cdot\Omega$$
   $$\alpha_2 = \frac{A}{2} \left(1 - \frac{\omega_1^2}{\omega_2^2}\right) = 8.168 \cdot 10^6\text{ rad/s}\cdot\Omega$$

4. Bauelementewerte der kanonischen Foster-Schaltung:
   - Reihenkapazität:
     $$C_0 = \frac{1}{\alpha_0} = 12.855 \cdot 10^{-9}\text{ F} = 12.855\text{ nF}$$
   - Parallelkreis-Kapazität:
     $$C_2 = \frac{1}{2 \cdot \alpha_2} = 61.214 \cdot 10^{-9}\text{ F} = 61.214\text{ nF}$$
   - Parallelkreis-Induktivität:
     $$L_2 = \frac{2 \cdot \alpha_2}{\omega_2^2} = 34.198 \cdot 10^{-6}\text{ H} = 34.198\text{ }\mu\text{H}$$

Resonanzfrequenz des Parallelkreises $L_2 \parallel C_2$:
$$f_{\text{res}} = \frac{1}{2\pi \sqrt{L_2 \cdot C_2}} = 110.000\text{ kHz}$$

<p align="center">
  <img src="docs/images/calc_analytical_synthesis.png" alt="Mathcad Foster-Synthese" width="400">
  <br>
  <em>Abbildung 1 — Berechnungsblatt der analytischen Foster-Synthese in Mathcad</em>
</p>

---

## 3. Schaltungsimplementierung in Micro-Cap

Die 1. kanonische Foster-Struktur ist zwischen Quelle und Last geschaltet:
- **Signalquelle**: Harmonische Spannungsquelle $V_1$ mit $R_1 = 50\,\Omega$.
- **Reihenzweig (Foster)**: Kapazität $C_1 = C_0 = 12.855\text{ nF}$.
- **Parallel-Resonanzzweig (Foster)**: Schwingkreis aus $L_1 = 34.198\,\mu\text{H}$ und $C_2 = 61.214\text{ nF}$, der die Polstelle bei $110\text{ kHz}$ bildet.
- **Lastwiderstand**: Angepasster Abschluss $R_2 = 50\,\Omega$.

<p align="center">
  <img src="docs/images/simulation_circuit_schematic.png" alt="Micro-Cap Schaltplan" width="500">
  <br>
  <em>Abbildung 2 — Foster-Filterstruktur in Micro-Cap</em>
</p>

---

## 4. Simulationsergebnisse

In Micro-Cap wurde eine Kleinsignal-AC-Analyse im Frequenzbereich von 50 kHz bis 200 kHz durchgeführt.

### 4.1. Amplituden- und Phasenfrequenzgang

<p align="center">
  <img src="docs/images/simulation_frequency_response.png" alt="Micro-Cap Frequenzgang" width="700">
  <br>
  <em>Abbildung 3 — Amplituden- (dB(v(R2))) und Phasenfrequenzgang (ph(v(1))) des Filters</em>
</p>

- **Übertragungsverhalten im Durchlassbereich**: Bei $f = 100.220\text{ kHz}$ beträgt die Ausgangsspannung an $R_2$ genau $-6.025\text{ dB}$. Unter Berücksichtigung des idealen Teilungsverhältnisses von $-6.021\text{ dB}$ liegt die Eigen-Einfügedämpfung unter $0.005\text{ dB}$.
- **Dämpfung im Sperrbereich (Nullstelle)**: Bei $f = 110.063\text{ kHz}$ sinkt die Übertragung auf $-74.227\text{ dB}$ (über $68.201\text{ dB}$ relative Sperrdämpfung).
- **Phasenverhalten**: Die Phasenkurve $\text{ph}(v(1))$ zeigt einen stetigen Nulldurchgang im Resonanzbereich ($1.828^\circ$ bei $100.220\text{ kHz}$ und $-0.136^\circ$ bei $110.063\text{ kHz}$).

### 4.2. Eingangsimpedanzanalyse $Z_{in}(f)$

<p align="center">
  <img src="docs/images/simulation_input_impedance.png" alt="Micro-Cap Eingangsimpedanz Zin(f)" width="700">
  <br>
  <em>Abbildung 4 — Frequenzabhängigkeit des Betrags der Eingangsimpedanz |v(1)/i(R1)| und der Phase ph(v(1))</em>
</p>

Die Eingangsimpedanzkennlinie $Z_{in}(f) = |v(1)/i(R_1)|$ bestätigt die Auslegungskriterien:
1. **Impedanzanpassungspunkt ($f_Z = 95\text{ kHz}$)**:
   - Bei $f = 95.008\text{ kHz}$ beträgt der Eingangsimpedanzbetrag $|Z_{in}| = 49.942\,\Omega$, was exakt dem Nennwellenwiderstand $Z_0 = 50\,\Omega$ entspricht (Abweichung unter $0.12\%$).
2. **Serien-Nullstelle ($f_0 = 100\text{ kHz}$)**:
   - Bei $f = 100.055\text{ kHz}$ sinkt die Impedanz auf $|Z_{in}| = 1.220\,\Omega \approx 0\,\Omega$, wodurch eine nahezu verlustfreie Leistungsübertragung an die Last erfolgt.
3. **Polfrequenz ($f_p = 110\text{ kHz}$)**:
   - Bei $110\text{ kHz}$ strebt die Impedanz gegen unendlich ($|Z_{in}| \to \infty$) infolge der Antiresonanz des Schwingkreises $L_1 \parallel C_2$.

---

## Lizenz

Copyright (c) 2026 Ilya Kornilov

Diese Quelle beschreibt Open Hardware (offene Hardware) und ist unter der CERN-OHL-P v2 lizenziert. 
Sie dürfen diese Quelle unter den Bedingungen der CERN-OHL-P v2 (https://cern.ch/cern-ohl) 
weiterverbreiten, modifizieren und Produkte auf deren Grundlage herstellen.

Diese Quelle wird OHNE JEGLICHE AUSDRÜCKLICHE ODER STILLSCHWEIGENDE GEWÄHRLEISTUNG vertrieben, 
EINSCHLIESSLICH DER GEWÄHRLEISTUNG DER MARKTGÄNGIGKEIT, ZUFRIEDENSTELLENDEN QUALITÄT ODER EIGNUNG 
FÜR EINEN BESTIMMTEN ZWECK. Die geltenden Bedingungen entnehmen Sie bitte der CERN-OHL-P v2.