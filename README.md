# Mini-Tank ESP8266

<p align="center">
  <img src="assets/mini-tank-cover.webp" width="100%" alt="Mini-Tank ESP8266 FU-C, an educational robotics PCB for learning SMD and through-hole soldering. KiCad render of the 35 × 57.5 mm board.">
</p>

<p align="center">
  <strong>ESP8266 controller board for a small tracked toy vehicle</strong><br>
  <a href="#hardware">Hardware</a> ·
  <a href="#open-in-kicad">KiCad project</a> ·
  <a href="#board-step">Board STEP</a> ·
  <a href="#manufacturing">Manufacturing</a> ·
  <a href="LICENSE">AGPLv3</a>
</p>

The **Mini-Tank ESP8266** uses an ESP-12E module for Wi-Fi control and an L293D dual H-bridge to drive the left and right DC motors independently. The PCB also provides a headlight connection and four mounting holes for the tracked chassis.

> **FU-C · Board design.** This release contains the PCB, schematic, and board STEP. Chassis CAD is in preparation. The saved design passed the enabled KiCad electrical and design-rule checks, with zero unconnected items and zero schematic-to-PCB mismatches. CAM approval and physical checks on a pilot board are pending.

## 3D views

<p align="center">
  <a href="assets/mini-tank-top.webp"><img src="assets/mini-tank-top.webp" width="48%" alt="Top render of FU-C showing the ESP-12E, the upper board notch, and the L293D."></a>
  <a href="assets/mini-tank-bottom.webp"><img src="assets/mini-tank-bottom.webp" width="48%" alt="Bottom render of FU-C showing the four mounting holes and through-hole leads."></a>
</p>

<details>
<summary>See the board in motion</summary>

<p align="center">
  <img src="assets/mini-tank-orbit.gif" width="95%" alt="A loop of native KiCad renders of Mini-Tank ESP8266 FU-C from several angles.">
</p>

</details>

## Hardware

| Feature | FU-C |
| --- | --- |
| Wireless module | Ai-Thinker ESP-12E with Espressif ESP8266 and an integrated Wi-Fi antenna |
| Motor driver | L293D dual H-bridge for two brushed DC motors |
| Logic supply | AMS1117 3.3 V regulator |
| Board outline | 35 × 57.5 mm, with four 3.0 mm unplated mounting holes |
| PCB construction | Single-sided FR-4 with top copper and six 0 Ω links |
| Connectors | Four 2-pin, 2.54 mm headers |

| Header | Pin 1 | Pin 2 |
| --- | --- | --- |
| CN1 · Power | Battery positive | Ground |
| CN2 · Right motor | Motor A | Motor B |
| CN3 · Left motor | Motor A | Motor B |
| CN4 · Headlight | Anode | Switched return |

## Open in KiCad

1. Clone the repository or download the ZIP from the **Code** menu.
2. Open [Carrinho_Face_Unica.kicad_pro](hardware/Carrinho_Face_Unica.kicad_pro) with **KiCad 10**.
3. Open the [schematic](hardware/Carrinho_Face_Unica.kicad_sch) or [PCB layout](hardware/Carrinho_Face_Unica.kicad_pcb) from the project manager.

The [PDF schematic](docs/schematic.pdf) is available for quick reference. The project includes its local symbols and footprints. Some vendor 3D component models are external dependencies for the populated KiCad view. The renders above show the board with those models loaded and the ESP-12E model aligned to the FU-C footprint outline.

## Board STEP

[Download the Mini-Tank ESP8266 bare PCB STEP](mechanical/mini-tank-esp8266-board.step).

The file is a solid model of the FU-C board outline with its edge cutouts and all 28 drilled holes. The exported substrate measures **35 × 57.5 × 1.51 mm**. The fabrication package specifies a **1.60 mm finished board thickness**. Use the finished thickness and component clearances when fitting the chassis.

## Manufacturing

The FU-C files are intended for CAM review and first-article fabrication. Use the included fabrication drill file for the single-sided build. It specifies **28 non-plated holes** and calls for the top copper pads to be retained at the 24 electrical holes.

| File | Contents |
| --- | --- |
| [Gerbers and drill files](manufacturing/mini-tank-esp8266-fu-c-gerbers.zip) | Front copper, mask, silkscreen, outline, and fabrication drill data |
| [Full BOM](manufacturing/full-bom.csv) | Components and manufacturer part numbers |
| [JLCPCB SMT BOM](manufacturing/jlcpcb-smt-bom.csv) · [SMT CPL](manufacturing/jlcpcb-smt-cpl.csv) | Surface-mount assembly and placement files |
| [Top assembly drawing](manufacturing/top-assembly.pdf) · [Bottom assembly drawing](manufacturing/bottom-assembly.pdf) | Component and connector placement |

The L293D is inserted from the top. The four headers are inserted from the bottom. Solder all through-hole terminals on the copper side.

## License

The Mini-Tank ESP8266 design is licensed under the [GNU Affero General Public License v3.0](LICENSE). See [NOTICE](NOTICE.txt) for third-party model notices.
