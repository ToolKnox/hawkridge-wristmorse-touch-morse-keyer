# WristMorse Touch Morse Keyer for M5StickC PLUS

![M5StickC PLUS with the printed WristMorse touch paddle add-on showing the menu](images/cover.jpg)

A wrist-worn Morse code trainer and CW keyer. A small printed add-on with two capacitive touch paddles and a 3.5 mm key jack plugs onto the 8-pin header of an M5StickC PLUS. The firmware gives you a touch keyer with a side tone, Koch and echo trainers, ESP-NOW messaging between two units, a Bluetooth keyboard mode, and a straight-through key output for your radio.

Remix of [WristMorse](https://github.com/marsPRE/WristMorse) by marsPRE (DL8MAR), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The firmware is the PlatformIO project in `source/upstream/` (open the folder with `platformio.ini`), the print files are in `print-files/`, and the schematic and build photos of the original project are in `source/upstream/img/`.

WristMorse turns an M5StickC PLUS into a wrist-sized Morse code trainer and CW touch keyer. A small printed add-on plugs onto the 8-pin header on top of the stick. It carries two TTP223 capacitive touch pads (dit and dah), two DTC143E digital transistors and a 3.5 mm jack. The firmware reads the pads, beeps a side tone, decodes what you send on the screen and offers trainer, radio-link and Bluetooth keyboard modes. The transistors close the jack lines to ground while a pad is touched, so a radio sees the add-on as a two-lever paddle.

Everything runs from the M5StickC battery or USB. Nothing in this build connects to mains.

### What you need

- The parts in the Bill of Material.
- The two printed parts (section 2).
- A computer with VS Code and the PlatformIO extension, and a USB-C data cable.
- Soldering iron with a fine tip, flux, fine sandpaper, tweezers, side cutters and a multimeter.
- Optional: a strap or band to wear it on the wrist (not in the Bill of Material).

Use the original M5StickC PLUS (AXP192 power chip). The newer M5StickC PLUS2 uses a different power chip and library, and this firmware does not support it.

### 1. Flash the firmware first

Do this before soldering, so you know the stick works.

1. Download the GitHub repo and open the folder that holds `platformio.ini` in VS Code with PlatformIO.
2. `platformio.ini` sets `upload_port = /dev/ttyUSB1`. Delete that line (PlatformIO then finds the port itself) or change it to your port (for example `COM5` on Windows).
3. Plug in the M5StickC PLUS and click Upload. PlatformIO downloads the ESP32 platform and the two libraries (`M5StickCPlus` and `ESP32 BLE Keyboard`) on the first build.
4. After the upload the screen shows the speed (15 WPM on first start) and the mode name.

Tip: if the build stops inside the BLE Keyboard library with a `String`/`std::string` error, PlatformIO picked an Arduino core 3.x platform. Set `platform = espressif32@^6` in `platformio.ini` and build again.

### 2. Print the parts

| File | Qty | Size | Notes |
|---|---|---|---|
| WristMorse_base.stl | 1 | 22 x 8.5 x 20 mm | Holds the pin header, transistors and jack |
| WristMorse_lid.stl | 1 | 24 x 15 x 22 mm | Carries the two touch pads; has the designer's callsign DL8MAR on top |

PLA at 0.2 mm layers is fine. The parts are tiny: slow the first layer down, and add supports only where the slicer preview shows unsupported overhangs. The designer notes that the lid does not fit perfectly yet. Plan to glue it or hold it with a strip of tape after testing.

### 3. Wiring

The add-on uses six of the eight header pins. Pin 1 is the GND end of the M5StickC header.

| Header pin | M5StickC signal | Goes to |
|---|---|---|
| 1 | GND | Both TTP223 GND pads, both transistor emitters (GND pins), jack sleeve |
| 3 | G26 | Dit TTP223 I/O pad and the dit transistor input (base) |
| 4 | G36/G25 | Dah TTP223 I/O pad and the dah transistor input (base) |
| 7 | 3V3 | Both TTP223 VCC pads |
| 2, 5, 6, 8 | 5V, G0, BAT, 5V in | Not used |

Transistor outputs, as drawn in the upstream schematic (`img/schematic.png` in the GitHub repo):

| Transistor | Output (collector) goes to |
|---|---|
| Dit (Q1) | Jack ring |
| Dah (Q2) | Jack tip |

Many radios expect dit on the tip. If yours sends dahs on the dit lever, either swap the two output wires at the jack or use the radio's paddle-reverse setting.

DTC143E pins (SOT-23, marking 23): 1 = input (base, has a built-in 4.7 k resistor), 2 = GND (emitter), 3 = output (collector). Check the pinout against your part's datasheet before gluing.

The TTP223 modules ship in momentary, active-high mode with the A and B solder jumpers open. Leave both jumpers open: the firmware and the transistors both need a high output only while the pad is touched.

### 4. Assembly

1. Glue one DTC143E onto the back of each TTP223 board, legs facing up, so its pins sit next to the board's I/O and GND pads. A tiny drop of super glue is enough.
2. Glue the 3.5 mm jack into its slot in the printed base.
3. Cut an 8-pin piece from the header strip.
4. Cut lengths of the 0.4 mm enamelled wire for each connection in the wiring table. Sand about 2 mm of enamel off each end, then tin the ends. Unsanded enamel will not take solder.
5. Solder the wires to the header pins (1, 3, 4 and 7) as in the wiring table.
6. Solder the wires to each TTP223 board (VCC, I/O, GND), then bridge each transistor input to the I/O pad and its GND pin to the GND pad with a blob of solder.
7. Glue the pin header into the base so it lines up with the M5StickC header.
8. Solder each transistor output to its jack pin (dit to ring, dah to tip) and the ground wire to the sleeve.
9. Before you fit the lid, use the multimeter: no short between 3V3 and GND, and each transistor output reads open to GND until you power up and touch its pad.
10. Place the lid with the two touch pads facing out. Glue or tape it once everything works.

### 5. First test

1. Plug the add-on onto the M5StickC header and switch the stick on.
2. In Keyer mode, touch the dit pad: you hear short beeps and dots appear. Touch the dah pad: long beeps and dashes.
3. Pauses end a letter; the decoded text appears on the screen.
4. If one pad does nothing, check its wire to G26 (dit) or G25 (dah) and the 3V3 supply to that TTP223.

### 6. Menu and modes

- Press the side button (button B) to open the menu. Press B again to move down, press the large front button (button A) to select.
- **Keyer Mode**: touch paddle with side tone and decoding. Wi-Fi and Bluetooth are switched off to save battery.
- **BLE Keyboard Mode**: pair the stick with a computer or phone as a Bluetooth keyboard; decoded letters are typed as text.
- **TRX Mode**: sends what you key to other WristMorse units nearby over ESP-NOW (no router needed) and shows what they send.
- **Koch Trainer** and **Koch New Lesson**: the Koch method, adding new characters lesson by lesson. The stick plays characters and you key them back.
- **Echo Trainer**: the stick plays a character and you key it back.
- **Settings**: speed from 10 to 25 WPM and the Koch lesson. Choose Exit Menu to save them; they survive a power cycle.

### 7. Connect a radio

1. Use the 3.5 mm stereo (3-pole TRS) cable from the add-on jack to the radio's key or paddle input.
2. Set the radio's key input to paddle (iambic). The radio's own keyer sets the sending speed; the WPM setting on the stick only affects its side tone and decoding.
3. Check the radio manual for the jack pinout. If dits and dahs come out swapped, use the radio's paddle-reverse setting.
4. Test into a dummy load before going on air.

### 8. Troubleshooting

- **Upload fails or no port**: use a USB-C data cable, not a charge-only cable, and delete the `upload_port` line in `platformio.ini`.
- **Screen stays dark**: hold the power button (left side) for 2 seconds; charge the stick over USB.
- **A pad triggers by itself**: keep the enamelled wires short and away from the pads, and give the TTP223 a second after power-up to calibrate without touching it.
- **Pads work but the radio does not key**: check the transistor orientation and the sleeve-to-GND wire, and confirm the radio input is set to paddle.
- **Lid falls off**: known fit issue with the original part; glue or tape it.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-wristmorse-touch-morse-keyer/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=wristmorse-touch-morse-keyer)
- [Bill of Material (PDF)](docs/WristMorse%20Touch%20Morse%20Keyer%20for%20M5StickC%20PLUS%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/WristMorse%20Touch%20Morse%20Keyer%20for%20M5StickC%20PLUS%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 2 STL files: add-on base and lid, unchanged from the original.
- `source/upstream/` - the original WristMorse repository at commit `2cf810c28f1ae5c47b3d31cb72ee6bc6e0e8f832`: PlatformIO firmware (`platformio.ini`, `src/`), STL and KiCad files under `cad/`, schematic and build photos under `img/`, README and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: marsPRE (DL8MAR), WristMorse - https://github.com/marsPRE/WristMorse (commit `2cf810c28f1ae5c47b3d31cb72ee6bc6e0e8f832`).

MIT License - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide (flashing first, wiring from the schematic, assembly, radio connection, modes, troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Firmware and model files are unchanged.
