# ESP32-TempMonitor-12

A through-hole carrier PCB for an Espressif **ESP32-DevKitC-32E** and up to **12 powered DS18B20 temperature probes**. It fits a **Wiska COMBI 607** enclosure and is intended for ESPHome and Home Assistant. The DevKitC mounts in two 19-pin sockets and can be removed.

## Sensor wiring

Each probe plugs into a three-pole Degson 3.5 mm terminal. Match the probe wires to the PCB labels **+3V3, DATA, GND**. Verify the wire functions against the probe's documentation before connecting it.

| Bus | ESP32 GPIO | Probe terminals |
| --- | --- | --- |
| A | GPIO32 | A1, A2, A3 |
| B | GPIO33 | B1, B2, B3 |
| C | GPIO25 | C1, C2, C3 |
| D | GPIO26 | D1, D2, D3 |

Each bus has one **4.7 kΩ** pull-up from DATA to 3.3 V. The probes use three-wire powered mode. The prototype test plan uses cable runs of approximately **3 m**.

## Power

Power the board through the DevKitC's **Micro-USB** port or through the two-pole Degson terminal marked **+5V** and **GND**, using a regulated 5 V DC supply. The DevKitC's onboard 3.3 V regulator powers the probes in either mode.

**Use one power source at a time. Disconnect the external 5 V supply before plugging in USB.**

## Open the KiCad project

Open [board.kicad_pro](board.kicad_pro) in **KiCad 10**. Keep the schematic, PCB, footprint library table and `ESP32-TempMonitor-12.pretty` folder together. KiCad loads the project-local footprints from that folder.

- [Schematic](board.kicad_sch) and [PCB layout](board.kicad_pcb)
- [Design notes](DESIGN.md)
- `scripts/` contains the PCBKit design and board update scripts. The native KiCad project opens without running them.

## Enclosure and assembly

The carrier is a **90 × 90 mm, 1.6 mm, two-layer PCB** with 12 mm corner chamfers. The four mounting holes form a cross on opposing 80 mm centres. The enclosure's moulded bosses and 5 mm nylon spacers support the PCB. Six probe cables enter on each of two opposing sides through the existing membranes.

Orient the DevKitC's Micro-USB socket toward the **USB END** marking. The Wi-Fi antenna sits at the other end, above a keepout on both copper layers.

## Prototype status

The 1:1 paper fit check passed. KiCad's electrical and board design-rule checks passed, and the routed PCB matches the schematic.

The first assembled board still needs testing. Check each bus with one probe, then run all twelve at the intended cable lengths. Test the two power options separately and check Wi-Fi with the lid closed and the top mounting screw installed.
