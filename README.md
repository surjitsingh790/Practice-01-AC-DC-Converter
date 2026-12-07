# Practice Project 01 — 12 V AC to DC Converter

A low-voltage, unregulated AC-to-DC converter designed in KiCad as a power electronics and PCB design practice project.

**Design completed:** November 2026 | **CAD:** KiCad 10.0 | **Status:** Schematic and PCB layout complete; hardware validation not confirmed.

![Original KiCad front 3D view](3d-front.webp)

## Learning objectives

- Understand full-wave bridge rectification and capacitive smoothing.
- Select schematic symbols and through-hole footprints.
- Translate a circuit schematic into a routed PCB.
- Document design calculations, component selection and verification requirements.

## Technical specifications

| Parameter | Design information |
|---|---|
| Nominal input | 12 V AC RMS (assumed) |
| Output | Unregulated DC |
| Estimated light-load output | Approximately 15.6 V DC |
| Rectifier | Four 1N4007 diodes |
| Filter capacitance | 1000 µF |
| PCB copper layers | Two configured; routing on B.Cu only |
| PCB thickness | 1.6 mm |
| Track width | 0.2 mm |
| Routed track segments | 36 |
| Assembly | Through-hole |
| Maximum load current | Not established |

## Circuit schematic

![Original circuit schematic](schematic.png)

The input connector J1 feeds a full-wave bridge consisting of D1–D4. Two diodes conduct during each AC half-cycle, maintaining the same output polarity. C1 smooths the rectified waveform. R1 provides a discharge path for the capacitor, while R2 limits current through the LED D5. J2 provides the DC output.

## Engineering calculations

The calculations below are theoretical estimates, not measured results.

### Rectified output voltage

For 12 V RMS sinusoidal input and an assumed 0.7 V forward drop per conducting diode:

- AC peak = 12 × √2 = 16.97 V
- Estimated light-load DC output = 16.97 − 2 × 0.7 = 15.57 V

This circuit is not a regulated 12 V DC supply. Actual voltage depends on source tolerance, load, diode characteristics and ripple.

### Filter capacitor ripple

Approximate peak-to-peak ripple: ΔV ≈ I / (2 × f × C), where f is the AC input frequency and C is capacitance in farads.

For a 60 Hz input and 1000 µF capacitance:

| Illustrative load | Estimated ripple |
|---|---:|
| 50 mA | 0.42 Vpp |
| 100 mA | 0.83 Vpp |
| 200 mA | 1.67 Vpp |

These examples are not approved load ratings; they neglect additional losses and assume steady capacitor discharge between charging peaks.

### LED and bleeder resistor

At an illustrative 15.57 V DC output and 2 V LED forward voltage:

- LED current ≈ (15.57 − 2) / 2200 = 6.17 mA.
- R2 dissipation ≈ 0.084 W.
- R1 dissipation ≈ 15.57² / 10000 = 0.024 W.
- R1–C1 discharge time constant ≈ 10000 × 0.001 = 10 s (bleeder-only estimate).

Component ratings must be checked against worst-case operating conditions.

## PCB layout

![Original KiCad PCB layout and routing](pcb-layout.webp)

The board uses through-hole footprints, with all 36 routed segments on the bottom copper layer. The 0.2 mm trace width is an as-designed value, not a validated current rating.

## 3D board views

| Component side | Solder side |
|---|---|
| ![Original front view](3d-front.webp) | ![Original back view](3d-back.webp) |

These are original KiCad design screenshots, not photographs of manufactured hardware.

## Bill of materials

| Reference | Component | Value | Quantity |
|---|---|---|---:|
| D1–D4 | Rectifier diode | 1N4007 | 4 |
| C1 | Filter capacitor | 1000 µF | 1 |
| R1 | Bleeder resistor | 10 kΩ | 1 |
| R2 | LED series resistor | 2.2 kΩ | 1 |
| D5 | LED | Indicator | 1 |
| J1–J2 | Screw terminal | 2-pin | 2 |

Download the [BOM CSV](bom.csv).

## Design review and future improvements

- Verify ERC and DRC results and document them.
- Review the 0.2 mm power trace widths against load current, copper thickness and allowable temperature rise.
- Correct the non-polarized C1 schematic symbol to match the polarized radial capacitor footprint, and confirm orientation and voltage rating.
- Verify rectifier current, surge and thermal limits.
- Measure output voltage and ripple under controlled loads if a prototype is fabricated.

**Safety:** Use only an isolated low-voltage AC source. Never connect this circuit directly to mains.

See the [validation checklist](docs/validation.md). Hardware performance and fabrication readiness are not claimed.

## Project files

| File | Purpose |
|---|---|
| [Project_1.kicad_pro](Project_1.kicad_pro) | KiCad project configuration |
| [Project_1.kicad_sch](Project_1.kicad_sch) | Editable circuit schematic |
| [Project_1.kicad_pcb](Project_1.kicad_pcb) | Editable PCB layout |
| [bom.csv](bom.csv) | Component list |
| [docs/validation.md](docs/validation.md) | Engineering verification checklist |

To review the design, clone or download this repository and open Project_1.kicad_pro in KiCad 10.0.

## Project outcome

Completed the schematic, footprint selection, PCB layout, routing and visual documentation as a foundational PCB design portfolio project. The original design is retained for learning and future revision.
