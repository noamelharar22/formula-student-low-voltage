# Formula Student | Low-Voltage Systems

Engineering design portfolio for the **Ready-To-Drive (RTD)** and **Power
Distribution Unit (PDU)** subsystems of Bar-Ilan University's Formula Student
team, BIU Racing.

The files show the team's design work: state-machine logic, subsystem
interfaces, power-conversion schematics, design reviews and open engineering
questions. They do not demonstrate completed firmware, a manufactured PCB or
validated vehicle operation. The PDU PCB layout is included as native Altium
files; no fabrication or test results are included.

**How to read this repository:** where documents disagree, the most recent
one is the current design. Each section below states the current design first,
then lists the files from newest to oldest. Older files are kept as design
history.

## My contribution

- Led the collaborative FSM and block-diagram design.
- Participated in the team's shared requirements definition and component
  selection.
- PCB layout of the 24 V to 19 V PDU converter board, as part of a five-member
  team credited on the board's silkscreen.

The electrical schematics and engineering documents are team work, not a claim
of sole authorship. Firmware and testing are handled by a different team; they
are not claimed as my work or as completed results in this portfolio.

## Ready-To-Drive

### Current design (latest review: November 15, 2026)

The proposed RTD controller checks the driver's request, brake input, shutdown
circuit status, tractive-system readiness and precharge status before allowing
the ready-to-drive sequence.

The FSM separates ordinary "not ready" conditions from actual faults:

`INIT` → `WAIT_FOR_RTD` → `BUZZER` → `RTD_ACTIVE`

A `FAULT` state disables the buzzer and `R2D_OK`. The block diagrams route
`R2D_OK`, RTD status and fault signals to the vehicle control unit and dashboard
through a CAN interface; whether `R2D_OK` travels over CAN or a dedicated line
is still an open question. Fault detection methods, reset policy and final
implementation remain design tasks, not demonstrated features.

Buzzer and driver, as decided in the November 15 review:

| Item | Current decision |
| --- | --- |
| Buzzer | Auer Signal ESM 813500405 (12-24 V rated) |
| Buzzer supply | **24 V** from the PDU (changed from 12 V) |
| Buzzer driver MOSFET | 60 V part selected: PANJIT PJA138L (not yet in the schematic) |
| Sound target | Continuous tone for 1-3 s, 80-90 dBA at 2 m |
| Sound check | Sound-level meter included in the BOM for measurement |

The sound target is the team's cited design basis, not an independent check of
current competition rules or proof of acoustic compliance.

### RTD files, newest first

| Date | File | Status |
| --- | --- | --- |
| 2026-11-15 | [RTD_PDR_2026-11-15.pdf](RTD/docs/RTD_PDR_2026-11-15.pdf) | **Current.** Design review: 24 V buzzer supply, MOSFET change |
| 2026-11-12 | [RTD_Buzzer_Selection_2026-11-12.pdf](RTD/docs/RTD_Buzzer_Selection_2026-11-12.pdf) | Buzzer choice still valid; its 12 V supply plan is superseded by the review |
| 2026-10-14 | [RTD_FSM_and_Fault_Definition.pdf](RTD/docs/RTD_FSM_and_Fault_Definition.pdf) | **Current** FSM and fault definition; its 12 V buzzer example predates the review |
| 2026-10-14 | [RTD_Framework_archive.pdf](RTD/docs/RTD_Framework_archive.pdf) | History: earlier architecture with a 12 V buzzer |
| 2026-10-14 | [RTD_Block_Diagram_archive.drawio](RTD/docs/RTD_Block_Diagram_archive.drawio) | History: editable block diagram |
| 2026-09-29 | [RTD_Block_Diagram_2026-09-29_archive.jpg](RTD/images/RTD_Block_Diagram_2026-09-29_archive.jpg) | History: earlier block diagram (12 V buzzer, noise-sensor concept) |
| 2026-09-24 | [RTD_FSM_archive.png](RTD/images/RTD_FSM_archive.png) | History: FSM illustration; the fault-definition document is newer |
| 2026-06-23 | [RTD_4.0_Presentation_archive.pdf](RTD/docs/RTD_4.0_Presentation_archive.pdf) | History: early system presentation |

![RTD block diagram, September 29 (history)](RTD/images/RTD_Block_Diagram_2026-09-29_archive.jpg)

## Power Distribution Unit

### Current design (latest review: November 16, 2026)

The PDU takes a 24 V input and steps it down through cascaded buck converters:

**24 V → 12 V → 5 V → 3.3 V**

It includes fused branches, controlled loads, and converter enable and
power-good signals. The 5 V to 3.3 V stage uses the **Renesas ISL85410FRZ**.

The November 16 review concluded that the 5 V to 3.3 V schematic **needs
changes** before layout:

| Topic | Required change | Status |
| --- | --- | --- |
| Output capacitors | Evaluate increasing them from 2 to 7 | Open |
| Power-good (PG) | Fix the PG connections in the schematic | Open |
| Enable (EN) | Remove the connection to the VCU; align with the other converter boards | Open |

### 24 V to 19 V converter PCB (layout V3, December 2, 2026)

A four-layer Altium layout of a 24 V to 19 V buck converter board with five
fused 19 V outputs. Facts below are read from the layout file.

| Item | Value |
| --- | --- |
| Controller | Renesas ISL85410FRZ synchronous buck (U1) |
| Inductor | 22 µH shielded, 3 A rated (L1) |
| Output setting | Feedback divider 90.9 kΩ / 2.94 kΩ, 0.1 % resistors |
| Input | J1, 2-pin 3.0 mm header, marked "Input 24V" |
| Input capacitors | 2 × 10 µF, 50 V, X7R, 1210 |
| Output capacitors | 7 × 10 µF, 50 V, X7R, 1210 |
| Outputs | J2, Molex Micro-Fit 3.0 2×5 right-angle, marked "Output 19V"; five branches, each with a 1 A fuse (F1-F5) |
| Test points | VIN, VOUT, GND, PHASE, SYNC, SHDN |
| Board | About 70 × 42 mm; 4 copper layers (Top, GND1, GND2, Bottom); all parts on the top side |

With the ISL85410's 0.6 V feedback reference, this divider gives a nominal
output of about 19.1 V. That is a calculation, not a measurement.

Not included: the schematic (`24to19.SchDoc`) and component libraries that the
project file lists, so the project opens with those documents missing. The
`.PcbDoc` opens on its own in Altium Designer.

### PDU files, newest first

| Date | File | Status |
| --- | --- | --- |
| 2026-12-02 | [PCB_24to19_PDU.PcbDoc](PDU/altium/PCB_24to19_PDU.PcbDoc) | **Current.** Altium PCB layout V3, 24 V to 19 V board |
| 2026-12-02 | [PDU_24to19.PrjPcb](PDU/altium/PDU_24to19.PrjPcb) | Altium project file for the 24 V to 19 V board |
| 2026-11-16 | [PDU_PDR_5V_to_3V3.pdf](PDU/docs/PDU_PDR_5V_to_3V3.pdf) | **Current.** Design review and required changes |
| 2026-11-15 | [PDU_5V_to_3V3_Engineering_Review_2026-11-15.pdf](PDU/docs/PDU_5V_to_3V3_Engineering_Review_2026-11-15.pdf) | Calculations for schematic rev 0.1; predates the review changes |
| 2026-11-15 | [PDU_5V_to_3V3_Schematic_Explanation_2026-11-15.pdf](PDU/docs/PDU_5V_to_3V3_Schematic_Explanation_2026-11-15.pdf) | Explains schematic rev 0.1; predates the review changes |
| 2026-11-15 | [PDU_5V_to_3V3_Schematic_v0.1_2026-11-15.png](PDU/images/PDU_5V_to_3V3_Schematic_v0.1_2026-11-15.png) | Schematic rev 0.1, before the review changes |
| 2026-11-02 | [PDU_Framework.pdf](PDU/docs/PDU_Framework.pdf) | **Current** system purpose and architecture |
| 2026-10-26 | [PDU_Block_Diagram.drawio](PDU/docs/PDU_Block_Diagram.drawio) | **Current** editable block diagram |

![5 V to 3.3 V schematic, rev 0.1 (before review changes)](PDU/images/PDU_5V_to_3V3_Schematic_v0.1_2026-11-15.png)

## Files and tools

- `.drawio`: editable diagrams for diagrams.net.
- `.pdf`: all documents and the presentation, viewable directly on GitHub.
- `.PcbDoc` / `.PrjPcb`: Altium Designer PCB layout and project file. GitHub
  cannot preview them; download and open them in Altium Designer.
- `_archive` in a filename marks material from the team's RTD archive folder.
- Most original documents are in Hebrew.

This package contains documentation, schematic images and the Altium layout of
the 24 V to 19 V PDU board. It does not contain executable MCU/CAN firmware. See
[DOCUMENT_INDEX.md](DOCUMENT_INDEX.md) for revision notes.

## Scope

Educational portfolio material. These files are not instructions for safely
operating or building a vehicle.
