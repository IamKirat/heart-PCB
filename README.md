# Light Ornament LED Circuit

A KiCad design for a light ornament with ten LEDs driven by a 555 timer and a 4017 decade counter. The project includes the editable schematic and PCB, a BOM, and a Gerber archive.

![PCB layout in KiCad](/heart-PCB/images/board-layout.png)

<img width="602" height="590" alt="image" src="https://github.com/user-attachments/assets/7d501c25-1e3a-4bb1-914f-d50cd7e0cbd5" />

## Bill of Materials (BOM) & Cost Breakdown

The LED chaser circuit uses a NE555 timer and CD4017 decade counter to create a sequential flashing LED pattern. A 50kΩ variable resistor controls the flashing speed.

### 1. Component List

Component prices are reference prices from DigiKey, in USD. Prices are subject to change.

| Designator | Component | Qty | DigiKey Part Number / Model | Unit Price (USD) |
|---|---|---:|---|---:|
| C1 | 10nF Ceramic Capacitor | 1 | [D103Z25Z5VF6TJ5R](https://www.digikey.in/en/products/detail/vishay-beyschlag-draloric-bc-components/D103Z25Z5VF6TJ5R/2830069) | ~$0.05* |
| C2 | 1µF, 50V Electrolytic Capacitor | 1 | [860020672005](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/860020672005/5728796) | $0.10 |
| D1–D10 | 3mm Red LED | 10 | [Everlight 204-10SDRD/S530-A3-L](https://www.digikey.com/en/products/detail/everlight-electronics-co-ltd/204-10SDRD-S530-A3-L/29722705) | $0.07469* |
| J1 | 2-pin, 2.54mm Female Connector | 1 | [Molex 0022022025](https://www.digikey.com/en/products/detail/molex/0022027023/3157167) | $0.25 |
| R1 | 470Ω Resistor, ¼W | 1 | [YAGEO MFR-25FBF52-470R](https://www.digikey.com/en/products/detail/yageo/MFR-25FBF52-470R/9138172) | $0.11 |
| R2 | 1kΩ Resistor, ¼W | 1 | [YAGEO MFR-25FRF52-1K](https://www.digikey.com/en/products/filter/through-hole-resistors/53) | $0.11 |
| RV1 | 50kΩ Trimmer Potentiometer | 1 | [Vishay T93YA503KT20](https://www.digikey.com/en/products/detail/vishay-sfernice/T93YA503KT20/1587723) | $2.11 |
| U1 | NE555P Timer IC, DIP-8 | 1 | [Texas Instruments NE555P](https://www.digikey.com/en/products/detail/texas-instruments/NE555P/277057) | $0.59 |
| U2 | CD4017BE Decade Counter, DIP-16 | 1 | [Texas Instruments CD4017BE](https://www.digikey.com/en/products/detail/texas-instruments/CD4017BE/67253) | $1.39 |

\* C1 and LED prices are based on high-volume pricing tiers, not practical single-piece purchase prices. The LED listing has a 3,000-piece minimum. The T93YA listing is currently out of stock.

**Important:** The 1µF capacitor listed has a 5mm body diameter rather than the PCB footprint's 4mm. Verify or update the footprint before ordering. The connector listing also needs final footprint verification.

### 2. PCB Manufacturing Cost

**Manufacturer:** [JLCPCB](https://jlcpcb.com/)

| Specification | Details |
|---|---|
| PCB Type | Custom PCB |
| Material | FR-4 |
| Layers | 2 |
| Board Thickness | 1.6mm |
| Copper Weight | 1oz |
| Assembly | Hand soldered |
| Quantity | 5 prototypes |
| Manufacturing Price | To be confirmed |

JLCPCB advertises prototype pricing starting at **$2.00 for 5 standard PCBs up to 100 × 100mm**, excluding shipping and applicable taxes.

The final manufacturing cost depends on the actual Gerber dimensions, finish, board specifications and shipping destination.

[Get a JLCPCB quote](https://jlcpcb.com/help/article/how-do-i-place-an-order)

### 3. Estimated Project Cost

| Expense | Estimated Cost |
|---|---:|
| Electronic components | ~$5.46* |
| PCB fabrication | To be confirmed |
| Shipping | Not included |
| Taxes / Import Duties | Not included |
| **Total** | **To be confirmed** |

\* The component estimate prorates bulk-only prices for individual quantities. It is an indicative BOM valuation, not a verified checkout total.

### 4. Notes

- Component pricing is based on DigiKey reference listings.
- PCB manufacturing is handled by JLCPCB.
- Components are manually soldered onto the PCB.
- Manufacturing and shipping costs may vary depending on order specifications and destination.
- Component footprints should be checked against the KiCad PCB design before purchasing.

*Prices last checked: December 2026.*

## Project files

- `heart_PCB.kicad_pro` — KiCad project settings
- `heart_PCB.kicad_sch` — schematic source
- `heart_PCB.kicad_pcb` — PCB source
- `bom.csv` — bill of materials
- `gerbers.zip` — Gerber and drill files

<img width="851" height="206" alt="image" src="https://github.com/user-attachments/assets/0feba5dc-8912-42b4-8cc4-8b6bad079a1f" />


## Board status

The board layout is in progress. The current KiCad view reports unrouted connections, so inspect and finish routing and run design rule checks before sending these Gerbers for fabrication.
