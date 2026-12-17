# NFC-Business-Card

## Project Description

This project is a custom-designed NFC business card PCB created using KiCad. The card is designed to provide a modern and convenient way to share contact information through NFC technology. Instead of relying entirely on traditional printed business cards, this design uses an NFC-enabled PCB to make information sharing easier and more interactive.

## Design Decisions

The PCB was designed with a compact business-card form factor in mind. Special attention was given to component placement and PCB routing to keep the design organized and functional. The front and back silkscreen elements were also considered during the design process to give the board a clean and polished appearance.

## Bill of Materials (BOM)

The Bill of Materials is included in `bom.csv`.

## Bill of Materials (BOM)

The project uses four main electronic components:

| Designator | Component | Footprint | Quantity | LCSC Part Number |
|---|---|---|---|---|
| C1 | 220n Capacitor | 0603 | 1 | — |
| D1 | LED | 0805 | 1 | — |
| R1 | 47 Resistor | 0603 | 1 | — |
| U1 | NT3H2111W0FHKH NFC IC | XQFN-8 | 1 | C710403 |

The complete manufacturing BOM is provided in `bom.csv`.

**JLCPCB Estimated Manufacturing Cost:** To be added after checking the JLCPCB quotation.

## Project Files

- `bom.csv` – Bill of Materials.
- `NFC_business_card_PCB.zip` – Gerber fabrication files.
- `designators.csv` – Component designator information.
- `positions.csv` – Component placement information.
- `netlist.ipc` – IPC netlist export.
- KiCad schematic and PCB design files.

## Tools Used

- KiCad – Schematic and PCB design.
- JLCPCB Fabrication Toolkit – Manufacturing file generation.

- ## Screenshots

### PCB Layout
<img width="1915" height="1078" alt="image" src="https://github.com/user-attachments/assets/77c658c2-2010-4abb-b86b-d1d377f456eb" />


### Circuit Schematic
<img width="1600" height="893" alt="image" src="https://github.com/user-attachments/assets/e6f46a3e-128b-4e85-815b-b030ac76597e" />



