# ESP32-TempMonitor-12

> **Work in progress. Use at your own risk.** The PCB and ESPHome configuration still need testing together on assembled hardware. Verify the wiring and power connections before use.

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

Download and extract [the KiCad source bundle](ESP32-TempMonitor-12-source.zip), then open `board.kicad_pro` in **KiCad 10**. Keep the schematic, PCB, footprint library table and `ESP32-TempMonitor-12.pretty` folder together. KiCad loads the project-local footprints from that folder.

- The bundle includes the schematic (`board.kicad_sch`), PCB layout (`board.kicad_pcb`) and design notes (`DESIGN.md`).
- `scripts/` contains the PCBKit design and board update scripts. The native KiCad project opens without running them.

## Enclosure and assembly

The carrier is a **90 × 90 mm, 1.6 mm, two-layer PCB** with 12 mm corner chamfers. The four mounting holes form a cross on opposing 80 mm centres. The enclosure's moulded bosses and 5 mm nylon spacers support the PCB. Six probe cables enter on each of two opposing sides through the existing membranes.

Orient the DevKitC's Micro-USB socket toward the **USB END** marking. The Wi-Fi antenna sits at the other end, above a keepout on both copper layers.

## ESPHome setup

These examples target ESPHome 2026.11.x. The original six-probe prototype is in use. The new twelve-probe PCB and these configurations still need hardware verification.

1. **Prepare secrets.** Copy [`secrets.example.yaml`](esphome/secrets.example.yaml) to `secrets.yaml` beside both configurations in your ESPHome directory. Fill in your Wi-Fi details, a unique base64 API key generated from 32 random bytes, and a unique OTA password. Keep `secrets.yaml` local.
2. **Discover.** Flash [`discovery.yaml`](esphome/discovery.yaml) over USB and watch the ESPHome startup logs. The four 1-Wire buses scan without sensor declarations.
3. **Assign.** With power off, connect one probe to its intended port, then boot and note its ROM address. Label the probe and repeat for the others. The three ports on each bus are electrically parallel, so the scan cannot identify the physical port. Replace the synthetic addresses in [`example.yaml`](esphome/example.yaml), edit the display names, and remove whole blocks for unused ports. Keep the device name and secrets consistent when switching to the example over OTA. The default update interval is 10 seconds.
4. **Calibrate.** Start with all offsets at zero. Follow the [calibration guide](docs/calibration.md) to compare the probes, apply measured offsets and verify them.
5. **Install.** Fit the labelled probes in their assigned locations and check their readings in Home Assistant. For pipe measurements, verify thermal contact and insulation after fitting.

## Prototype status

The 1:1 paper fit check passed. KiCad's electrical and board design-rule checks passed, and the routed PCB matches the schematic.

The first batch of five PCBs was ordered from JLCPCB on **4 December 2026**. The first assembled board still needs testing. Check each bus with one probe, then run all twelve at the intended cable lengths. Test the two power options separately and check Wi-Fi with the lid closed and the top mounting screw installed.


## Bill of materials

- [Bill of materials and purchasing notes](docs/BOM.md)
- [Spreadsheet-ready BOM (CSV)](docs/BOM.csv)


## Hardware licence

The PCB design is shared for personal, non-commercial use. Hobbyists can have boards fabricated for their own use and pass spares to other makers at cost. See the [hardware licence](LICENSE-HARDWARE.md) for the terms.
