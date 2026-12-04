# ESP32-TempMonitor-12 bill of materials

Pricing recorded **4 December 2026**. GBP amounts include VAT. Recorded prototype prices are used where available. The enclosure is priced at the supplier's listed rate because the amount paid is unconfirmed. The [CSV](BOM.csv) has the quantities and unrounded allocated costs.

## One controller at prototype prices

| Cost group | Estimate |
| --- | ---: |
| PCB components, including removable plugs and DevKitC | £19.31 |
| Enclosure and mounting hardware | £11.11 |
| **Known UK hardware subtotal** | **£30.42** |
| Bare PCB, including allocated JLCPCB shipping and taxes | **US$1.73** |
| Probes, chosen power source, assembly consumables and UK delivery | To be added |

The one-controller estimate uses the quantities consumed. Pack purchases and prototype spares are recorded separately below. GBP and USD are shown separately without a currency conversion.

## PCB components

| PCB reference | Part | Supplier listing | Listed MPN | Per controller | Prototype quantity | Recorded price or estimate | Per controller |
| --- | --- | --- | --- | ---: | ---: | --- | ---: |
| J1-J12 | Degson 3-pole vertical closed-end PCB header, 3.5 mm | [488708](https://www.switchelectronics.co.uk/products/3-way-3-5mm-vertical-pcb-header-closed-ends-8a-300v) | 15EDGVC-3.5/3P | 12 | 15 | £2.88 15-piece order line | £2.30 |
| J1-J12 mates | Degson 3-pole right-angle screw plug, 3.5 mm | [488694](https://www.switchelectronics.co.uk/products/3-way-3-5mm-right-angle-pluggable-terminal-block-8a-300v) | 15EDGK-3.5/3P | 12 | 15 | £4.32 15-piece order line | £3.46 |
| J13 | Degson 2-pole vertical closed-end PCB header, 3.5 mm | [488707](https://www.switchelectronics.co.uk/products/2-way-3-5mm-vertical-pcb-header-closed-ends-8a-300v) | 15EDGVC-3.5/2P | 1 | 2 | £0.31 2-piece order line | £0.15 |
| J13 mate | Degson 2-pole right-angle screw plug, 3.5 mm | [488693](https://www.switchelectronics.co.uk/products/2-way-3-5mm-right-angle-pluggable-terminal-block-8a-300v) | 15EDGK-3.5/2P | 1 | 2 | £0.55 2-piece order line | £0.28 |
| J14-J15 | 40-way single-row female socket strip, 2.54 mm | [329023](https://www.switchelectronics.co.uk/products/40-way-single-row-pcb-socket-2-54mm) | 329023 | 1 | Unconfirmed | £0.66 each | £0.66 |
| Module fits J14-J15 | Espressif ESP32-DevKitC-32E, 4 MB | [09-1099](https://www.rapidonline.com/espressif-esp32-devkitc-32e-development-board-4mb-storage-1piece-09-1099) | ESP32-DevKitC-32E | 1 | Unconfirmed | £12.38 each | £12.38 |
| R1-R4 | Royal Ohm 4.7 kΩ metal-film axial resistor, 0.25 W | [62-3463](https://www.rapidonline.com/royal-ohm-1-4w-axial-metal-film-resistors-1-100-pieces-cut-tape-551117) | MF0W4FF4701KIT | 4 | 100 | £1.98 pack of 100 | £0.08 |

J1–J12 are A1–D3 in order. The PCB references identify the soldered headers. Their removable plugs and the DevKitC have no separate schematic reference. The three-pole PCB footprints have left and right variants for the same purchased header. The Degson part numbers shown are the supplier-listed variants; any longer factory suffix on the supplied bags has not been confirmed. These match the PCB's 3.5 mm pitch, pole counts and closed-end header style.

One 40-way strip is cut into two 19-way sockets for J14 and J15. The strips were received and three were planned, but the final count is unconfirmed. The last confirmed Rapid basket had two DevKitCs, with a third discussed for free delivery. The final quantity is unconfirmed. R1–R4 use the 4.7 kΩ resistors.

## Enclosure and mounting hardware

| PCB reference | Part | Supplier listing | Listed MPN | Per controller | Prototype quantity | Recorded price or estimate | Per controller |
| --- | --- | --- | --- | ---: | ---: | --- | ---: |
| — | Wiska COMBI 607, black, 110 × 110 × 66 mm | [WK 607B](https://www.tlc-direct.co.uk/Products/WK607B.html) | 10061779 | 1 | 1 | £10.32 listed each, 2026-12-04 | £10.32 |
| H1-H4 | Nylon spacer, unthreaded, 4 mm ID × 8 mm OD × 5 mm | [261421941761](https://www.ebay.co.uk/itm/261421941761) | — | 4 | 10 | £0.99 pack of 10 | £0.40 |
| H1-H4 | 3.5 × 12 mm black steel Phillips pan-head self-tapping screw | Reliable Screws and Bolts via eBay | — | 4 | 50 | £4.93 pack of 50 | £0.39 |

The black Wiska COMBI 607 uses its existing internal bosses. The £10.32 enclosure figure is TLC Direct's inclusive-VAT listing price on the date above. Four spacers and four screws are budgeted for H1–H4. Check the coarse, blunt-tip screws for grip in the 3 mm diameter, 6 mm deep bosses during assembly.

## Sensors, power and consumables

- Up to 12 three-wire DS18B20 probes, with waterproof probe tips where the application requires them.
- One regulated 5 V DC supply, preferably rated at least 1 A, **or** a Micro-USB cable for USB power. Use a data-capable USB cable for first flashing and use one power source at a time.
- Small cable ties for internal cable retention, solder and other hand-assembly consumables.

Purchase prices for these items were not recorded for this build.

## Optional accessories and test stock

| Item | Prototype procurement | Cost | Notes |
| --- | --- | ---: | --- |
| Royal Ohm 3.3 kΩ, 0.25 W, Rapid code [62-3472](https://www.rapidonline.com/royal-ohm-1-4w-axial-metal-film-resistors-1-100-pieces-cut-tape-551117) | 100 | £3.00 per pack | 1-Wire cable tests only. |
| Royal Ohm 2.2 kΩ, 0.25 W, Rapid code [62-3458](https://www.rapidonline.com/royal-ohm-1-4w-axial-metal-film-resistors-1-100-pieces-cut-tape-551117) | 100 | £1.98 per pack | 1-Wire cable tests only. |
| M25 multi-cable stuffing gland | Not purchased | — | Choose for the actual cables and check thread clearance. |
| Wiska SPRINT ESKV 25 BK [10066123](https://www.wiska.com/en/30/pde/10066123/eskv-25-bk.html) | Not purchased | — | Optional M25 gland. |
| Wiska MFD 25/03/045 [10103325](https://www.wiska.com/en/30/pde/10103325/mfd-2503045.html) | Not purchased | — | Three-hole insert for 2.5–4.5 mm cable diameters in a compatible SPRINT 25 gland. |

Correctly sized glands and matching inserts should help preserve the enclosure’s ingress protection. The level achieved depends on cable sizing, fit and installation.

## Bare PCB order and delivery

Five bare boards were ordered from [JLCPCB](https://jlcpcb.com/) on **4 December 2026**. The manufactured KiCad board defines the 90 × 90 mm outline with 12 mm corner chamfers, 1.6 mm thickness and two copper layers. The order used green solder mask and is for hand assembly.

| JLCPCB charge | Five-board order | Allocated per board |
| --- | ---: | ---: |
| Fabrication | US$5.61 | US$1.122 |
| Shipping | US$1.61 | US$0.322 |
| Customs duties and taxes | US$1.44 | US$0.288 |
| **Total delivered** | **US$8.66** | **US$1.732** |

The spacer pack cost £0.99 plus **£2.80 delivery**, or £3.79 delivered. Delivery costs for Switch Electronics, Rapid Electronics, TLC Direct and the screw seller were not recorded. UK delivery is excluded from the per-controller estimate.
