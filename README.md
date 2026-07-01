# Automotive-Grade Power Supply Design (12V to 3.3V)

Designed a robust, AEC-Q compliant non-isolated synchronous buck converter optimized for harsh automotive environments. Strictly constrained to a 2-layer PCB layout in KiCad, this project prioritizes electromagnetic compatibility (EMI/EMC), thermal efficiency, and high-yield manufacturing reliability.

## 📊 Electrical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Input Voltage** | 9V – 15V DC (Nominal), Protected up to 36V max for transients |
| **Output Voltage** | 3.3V DC |
| **Output Current** | 500mA maximum |
| **Output Power** | 1.65W |
| **Topology** | Synchronous Step-Down (Buck) Converter |
| **Estimated Efficiency**| $\approx$ 86% - 88% (at 12V input, 3.3V output @ 500mA) |
| **Target Ripple** | < 15mV peak-to-peak |

## 🛠️ Key Engineering Features

* **Automotive Firewall Implementation:** Engineered a front-end protection circuit featuring load dump clamping (up to 36V via TVS diode), reverse polarity protection, and a pi-filter to suppress conducted emissions.
* **Component & Topology Selection:** Implemented the TI TPS560430XF-Q1 synchronous buck converter operating at 2.1 MHz to deliberately avoid automotive AM radio band interference. Curated a strict AEC-Q100/101/200 Bill of Materials (BOM).
* **PCB Layout & DFM:** Executed a 2-layer KiCad PCB layout strictly adhering to IPC standards and DFM/DFA rules. Minimized high di/dt loop parasitic inductance and maintained an unbroken bottom-layer ground plane to pass CISPR 25 radiated emissions standards.
* **System Calculations:** Conducted theoretical analyses to guarantee system stability, achieving an estimated 86%-88% efficiency, a target output ripple of < 15mV peak-to-peak, and safe thermal junction temperatures (< 115°C at an 85°C ambient).
* **Validation:** Verified electrical and physical integrity achieving zero errors in KiCad ERC and DRC checks.

## 📂 Repository Contents

* `Schematic/` - Contains the `.kicad_sch` source files.
* `PCB/` - Contains the `.kicad_pcb` layout files.
* `Docs/` - Contains the comprehensive PDF Design Notes, detailing topology justification, efficiency estimates, and thermal calculations.
* `Images/` - Screenshots of the schematic, 3D PCB render, and clean ERC/DRC check results.

## ⚙️ Tools Used
* **EDA Tool:** KiCad (Schematic Capture & PCB Layout)
* **Documentation:** LaTeX

---
*Designed for high-reliability embedded system applications.*
