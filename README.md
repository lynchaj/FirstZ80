# FirstZ80

A modern [KiCad](https://www.kicad.org/) re-imagining of Thomas Scherrer's classic minimum Z80 test circuit, routed with KiCad and [FreeRouting](https://freerouting.org/).

![FirstZ80 PCB Preview](./FirstZ80.jpg)

## Overview

**FirstZ80** implements a minimal Zilog Z80 microprocessor bring-up and verification circuit in modern open-source EDA tooling. In a classic minimum Z80 test configuration, the data bus is held in a known state so the CPU continuously steps through `NOP` instructions, allowing builders to verify clock generation, reset behavior, and address-line activity visually.

This repository also serves as the baseline hardware reference for comparison with the **edu_sbc** educational single-board computer project.

![Z80 Test Animation](./z80test.gif)

## Hardware & Design Workflow

* **EDA Suite:** KiCad (`FirstZ80.kicad_pro`, `FirstZ80.kicad_sch`, `FirstZ80.kicad_pcb`)
* **PCB Autorouting:** Specctra / FreeRouting (`FirstZ80.dsn`, `FirstZ80.rules`, `FirstZ80.ses`)
* **Manufacturing Outputs:** Ready-to-fabricate Gerber files (`Gerbers/`) and Bill of Materials (`bom/`, `FirstZ80.csv`, `FirstZ80.xml`)
* **Printable Documentation:** Schematic and PCB layout PDFs (`FirstZ80.schematic.pdf`, `FirstZ80.PCB.pdf`)

## Repository Structure

| Path | Description |
| :--- | :--- |
| `FirstZ80.kicad_pro` | KiCad project configuration file |
| `FirstZ80.kicad_sch` | KiCad electrical schematic |
| `FirstZ80.kicad_pcb` | KiCad printed circuit board layout |
| `FirstZ80.kicad_prl` | KiCad local project settings |
| `FirstZ80.schematic.pdf` | Exported schematic diagram (PDF) |
| `FirstZ80.PCB.pdf` | Exported PCB layout drawing (PDF) |
| `FirstZ80.dsn` / `.rules` / `.ses` | Specctra design, routing rules, and FreeRouting session files |
| `FirstZ80.csv` / `FirstZ80.xml` | Component list and netlist/BOM exports |
| `Gerbers/` | PCB fabrication Gerber and drill files |
| `bom/` | Bill of Materials directory |
| `FirstZ80.jpg` | Rendered or photographed view of the PCB |
| `z80test.gif` | Animated demonstration of the Z80 test circuit in operation |
| `LICENSE` | BSD 3-Clause License |

## Getting Started

### Viewing the Schematic & Board Layout

1. Clone or download this repository:
   ```bash
   git clone https://github.com/lynchaj/FirstZ80.git
   ```
2. Open `FirstZ80.kicad_pro` in **KiCad** to inspect or modify the schematic and PCB layout.
3. For quick viewing without KiCad installed, open `FirstZ80.schematic.pdf` and `FirstZ80.PCB.pdf`.

### Manufacturing & Assembly

1. **Order PCBs:** Compress or upload the contents of the `Gerbers/` directory to your preferred PCB fabrication house.
2. **Source Components:** Review `FirstZ80.csv` and the files in `bom/` to gather the required Z80 CPU, passive components, indicators, and connectors.
3. **Assemble & Verify:** Populate the board, apply regulated +5V power, and verify reset and address bus stepping as demonstrated in `z80test.gif`.

## References & Related Projects

* **Thomas Scherrer Z80-Family Official Support Page:** Original minimum Z80 tester circuit concept (`z80.info`)
* **edu_sbc:** Educational single-board computer project using `FirstZ80` as a baseline reference

## License

This project is licensed under the **BSD 3-Clause License**. See the [LICENSE](./LICENSE) file for full details.
