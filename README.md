# Tone Dial (Brook Edition)

This is my project for Hack Club Half Life (Week 3). It's inspired by the Tone Dial from Skypiea and Soul King Brook from One Piece, and it's my 2nd custom hand-routed PCB.

| Onshape Enclosure (Assembled) | Base Tray with 4× M2.5 Standoffs |
| :---: | :---: |
| ![Tone Dial 3D Enclosure Assembled](assets/onshape_assembly.png) | ![Tone Dial Base Tray Standoffs](assets/onshape_base_tray_standoffs.png) |

| KiCad PCB 3D View | KiCad Schematic |
| :---: | :---: |
| ![Tone Dial PCB 3D Render](assets/kicad_pcb_3d_render.png) | ![Tone Dial Schematic](assets/kicad_schematic.png) |

## What it is

Basically I wanted to make a desktop synth / MIDI controller / Brook desk toy on one proper 2-layer PCB instead of leaving a bunch of breakout boards wired together with jumpers. Most of the time went into figuring out the KiCad schematic, fixing DRC errors, hand-routing everything, labeling all the pins on the silkscreen, and modeling a 2-part case in Onshape.

The firmware in `firmware/` (`code.py` + `brook.bmp`) is just a bare-bones CircuitPython starter script right now so I have something basic to test the screen, audio, sensor, and keys once I solder the board.

## Parts on the board

- ESP32-S3-DevKitC-1 (N16R8) plugged into two 1x22 female pin sockets (`J_ESP_LEFT1` and `J_ESP_RIGHT1`)
- MAX98357A I2S amp (`J_AMP1`) + JST-PH 2.0mm speaker connector (`J_SPK1`, 30mm 8 ohm 0.5W speaker)
- INMP441 I2S MEMS mic (`J_MIC1`)
- GC9A01 1.28 inch round 240x240 SPI display (`J2`)
- VL53L0X I2C laser distance sensor (`J1`, `GY-530` module) for optical theremin / pitch bend stuff
- 4 mechanical switches (`SW1` to `SW4`, Kailh Red MX on Cherry MX PCB footprints) with `1N4148` diodes (`D1` to `D4`)
- EC11 vertical rotary encoder with push button (`SW_ENC1`)
- 10k 45mm slide potentiometer (`RV_SLIDE1`, Bourns `PTA4543` footprint)
- 3.7V LiPo battery header (`J_BATT1`), SPDT slide power switch (`SW_PWR1`), 5V boost + charger module (`U_PWR1`), `100uF` cap (`C1`), `100k` resistor (`R1`), and two `4.7k` resistors (`R2`, `R3`)

I also put pin labels (`GND`, `+3.3V`, `+5V`, `GPIOxx`, `SDA`, `SCL`, `SPK+`, `SPK-`, etc.) on the front silkscreen next to the headers so I don't have to keep opening the schematic when soldering.

## Pinout

- MAX98357A amp: `BCLK` = IO4, `LRC` = IO5, `DIN` = IO6
- INMP441 mic: `SCK` = IO1, `WS` = IO2, `SD` = IO3
- VL53L0X ToF: `SDA` = IO8, `SCL` = IO12
- GC9A01 LCD: `SCLK` = IO14, `MOSI` = IO13, `DC` = IO15, `CS` = IO16, `RST` = IO42
- Slide pot: `WIP` = IO7 (ADC1)
- EC11 encoder: `A` = IO9, `B` = IO10, `SW` = IO11
- 4 keys (`SW1` to `SW4`): IO17, IO18, IO21, IO47

## 3D Case

I exported the PCB from KiCad as `Tone Dial/Tone Dial.step`, imported it into Onshape, and made a tilted base tray and top faceplate around it with cutouts for the round display, speaker grill, switches, encoder, slider, and USB-C port. Doing this on an old 2012 2nd-gen Core i5 PC with no GPU made Onshape lag and freeze constantly, so I kept the enclosure design simple and focused on getting the PCB fitment right.

The PCB now includes **4× M2.5 non-plated mounting holes** (`H1`–`H4`, 2.7 mm drill), and `Base Tray` includes **4 matching standoffs** (2.2 mm pilot holes for self-tapping M2.5 screws, 5.2 mm OD, 2.2 mm tall — clip THT solder leads flush underneath). The top faceplate attaches via **friction-fit / small dab of adhesive** onto the base tray rim, and `CAD/Tone Dial.step` is now exported as the **full assembled model** (`Base Tray` + `PCB` + `Top` stacked in their real-life positions).

The CAD files in `CAD/` are:
- `Tone Dial.step` (full assembled 3D CAD model exported from Onshape)
- `Tone Dial - Base Tray.stl` (bottom tray with 4× M2.5 PCB mounting standoffs)
- `Tone Dial - Top.stl` (top faceplate)

Onshape link: https://cad.onshape.com/documents/b2faf6ddaed43afc5f23715c/w/a55dc42bd27790c65e64b376/e/ee16a28059401b4fbaad3de5

## Files in this repo

- `Tone Dial/` - KiCad schematic, 2-layer PCB, DRC report, and PCB `.step` file
- `Gerbers/` - Gerber and drill files + `Tone Dial.zip`
- `CAD/` - Onshape `.step` assembly, `.stl` files (`Base Tray` and `Top`), and `.dxf` outlines
- `firmware/` - bare-bones CircuitPython test script (`code.py`) and `brook.bmp`
- `assets/` - screenshots / renders
- `BOM.csv` - parts list
- `JOURNAL.md` - build devlog synced from Half Life

## Testing the bare-bones firmware

1. Plug in the ESP32-S3 with a USB-C data cable and flash CircuitPython 8.x or 9.x.
2. Copy `firmware/code.py` and `firmware/brook.bmp` onto the root of `CIRCUITPY`.
3. Put `adafruit_midi`, `adafruit_vl53l0x`, `adafruit_display_text`, `adafruit_requests`, and `gc9a01` inside `CIRCUITPY/lib/`.
4. (Optional) Add your Wi-Fi and Groq key in `settings.toml` if you want to test the Wi-Fi prompt on encoder click:
   ```toml
   WIFI_SSID = "your_wifi_name"
   WIFI_PASSWORD = "your_wifi_password"
   GROQ_API_KEY = "gsk_your_groq_api_key_here"
   ```
5. Reset the board.
