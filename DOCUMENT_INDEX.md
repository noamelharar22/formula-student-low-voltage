# Document index and revision notes

Snapshot prepared from the team's Drive folders on November 22, 2026, and
updated on December 4, 2026 with the PDU PCB layout. Document contents are
unchanged, except that team members' names were removed for privacy. Filenames
are normalized for GitHub navigation, and documents are exported as PDF. This
is a curated set, not a full mirror.

The Altium PCB file is the exception to the PDF rule. Before upload, its
silkscreen credit was shortened to the author's name plus the other team
members' initials (T.O.Y.T), and local folder paths were removed from the file.
The layout itself is unchanged.

**Rule for conflicts:** when two documents disagree, the one with the later
date is the current design. Older documents are kept as design history.

## RTD (newest first)

| Date | File | Notes |
| --- | --- | --- |
| 2026-11-15 | `RTD_PDR_2026-11-15.pdf` | **Current.** Buzzer supply changed from 12 V to 24 V; MOSFET rating raised (40 V agreed, then a 60 V PANJIT PJA138L selected, not yet in the schematic). |
| 2026-11-12 | `RTD_Buzzer_Selection_2026-11-12.pdf` | Buzzer model and acoustic/mechanical requirements remain valid. Its 12 V supply plan is superseded by the November 15 review. |
| 2026-10-14 | `RTD_FSM_and_Fault_Definition.pdf` | **Current** FSM and fault definition. Separates not-ready states from real faults; fault detection and reset policy remain open. Its 12 V buzzer example predates the November 15 review. |
| 2026-10-14 | `RTD_Framework_archive.pdf` | History. Earlier architecture with a 12 V buzzer and 0/12 V inputs routed through the PDU. |
| 2026-10-14 | `RTD_Block_Diagram_archive.drawio` | History. Editable diagram; shows a 24 V buzzer supply and 5 V inputs routed via the VCU. |
| 2026-09-29 | `RTD_Block_Diagram_2026-09-29_archive.jpg` | History. 12 V buzzer and a noise-sensor feedback concept; not a claim that acoustic feedback was implemented. |
| 2026-09-24 | `RTD_FSM_archive.png` | History. FSM illustration; the fault-definition document is newer. |
| 2026-06-23 | `RTD_4.0_Presentation_archive.pdf` | History. Early system presentation; not proof of implementation. |

## PDU (newest first)

| Date | File | Notes |
| --- | --- | --- |
| 2026-12-02 | `PCB_24to19_PDU.PcbDoc` | **Current.** Altium PCB layout V3 of the 24 V → 19 V board: ISL85410FRZ, five 1 A fused outputs, 4 layers. No fabrication or test results included. |
| 2026-12-02 | `PDU_24to19.PrjPcb` | Altium project file. Lists the schematic and libraries, which are not included. |
| 2026-11-16 | `PDU_PDR_5V_to_3V3.pdf` | **Current.** Review result: changes required (output capacitors, PG connections, EN no longer connected to the VCU). Layout approval not recorded. |
| 2026-11-15 | `PDU_5V_to_3V3_Engineering_Review_2026-11-15.pdf` | ISL85410FRZ design calculations for schematic rev 0.1. Not load-tested; predates the November 16 changes. |
| 2026-11-15 | `PDU_5V_to_3V3_Schematic_Explanation_2026-11-15.pdf` | Explains schematic rev 0.1; predates the November 16 changes. |
| 2026-11-15 | `PDU_5V_to_3V3_Schematic_v0.1_2026-11-15.png` | Altium schematic export, rev 0.1, before the November 16 changes. |
| 2026-11-02 | `PDU_Framework.pdf` | **Current** system purpose, architecture and interfaces. |
| 2026-10-26 | `PDU_Block_Diagram.drawio` | **Current** editable block diagram (24 V → 12 V → 5 V → 3.3 V). |

## Not included

- Blank review templates for the 24-to-12 V and 12-to-5 V stages.
- The PDU folder labeled not relevant, and older or duplicate drafts.
- Power-budget spreadsheets, vendor datasheets and Windows shortcuts.
- The Altium schematic (`24to19.SchDoc`), component libraries, simulation files
  and generated outputs for the 24 V → 19 V board.

No license or sole-authorship claim has been added to team material.
