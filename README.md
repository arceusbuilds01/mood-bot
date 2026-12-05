# mood-bot
A small desk mood tracking robot with an OLED display, LEDs, and a nodding head built for Hack Club Fabricate.
## What It Does
- Lets me log or cycle through moods using physical buttons.
- Shows a face or mood label on a small OLED screen and shifts LED colors.
- Moves a single servo for gentle nod or tilt when a mood is selected.

## Planned Hardware and software
- **Microcontroller:** ESP32-C3
- **Display and Lights:** 0.96" I2C OLED + LEDs
- **Motion:** 1 micro servo
- **Enclosure:** Custom PCB
## Status
Work in Progress-setting up the repository, schematic, 3D design, and build journal.

## Bill of Materials

| Item | Part / Description | Qty | Unit Price (USD) | Total (USD) | Source |
| :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | Custom 2-Layer PCB (62.55mm x 58.24mm - 5 pcs) | 1 | $2.00 | $2.00 | [JLCPCB](https://jlcpcb.com) |
| 2 | TENSTAR ESP32-C3 SuperMini Development Board (incl. Male Headers) | 1 | $6.75 | $6.75 | [Daraz Nepal](https://www.daraz.com.np/products/tenstar-esp32-c3-supermini-development-board-esp32-c3-i213880711.html) |
| 3 | 0.96 inch I2C OLED Display Module (SSD1306 128*64 White) | 1 | $4.64 | $4.64 | [Daraz Nepal](https://www.daraz.com.np/products/096-inch-oled-display-screen-module-i2c-ssd1306-12864-white-i129944914.html) |
| 4 | SG90 9g 180-Degree Micro Servo Motor | 1 | $1.92 | $1.92 | [Daraz Nepal](https://www.daraz.com.np/products/towerpro-sg-90-micro-servo-motor-i111549-s717024.html) |
| 5 | WS2812B-B/W 5050 Addressable RGB SMD LED (Worldsemi C114586) | 10 | $0.08 | $0.80 | [LCSC](https://www.lcsc.com/product-detail/C114586.html) |
| 6 | 6x6mm SMD 4-Pin Tactile Push Button Switch (XKB TS-1102SD-A-M-R C3010213) | 10 | $0.055 | $0.55 | [LCSC](https://www.lcsc.com/product-detail/C3010213.html) |
| 7 | 0805 SMD Ceramic Capacitor 100nF 50V X7R (YAGEO C49678) | 50 | $0.004 | $0.20 | [LCSC](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_100nF-104-10-50V_C49678.html) |
| 8 | 2.54mm 40-Pin Single Row Breakable Male Pin Header Strip | 1 | $1.00 | $1.00 | [Daraz Nepal](https://www.daraz.com.np/products/sptrry100pcs-male-header-pins-straight-single-row-40-pin-01-inch-254mm-male-pin-header-connector-pcb-board-pin-connector-electronic-component-raw-materials-i488530528.html) |
| 9 | Female-to-Female DuPont Jumper Wires (10 pcs 2.54mm) | 1 | $0.67 | $0.67 | [Daraz Nepal](https://www.daraz.com.np/products/female-to-female-dupont-jumper-wiresper-10-pcs-i1519473501.html) |
| 10 | 60W Soldering Iron Kit (Iron + Solder Wire + Flux) | 1 | $2.27 | $2.27 | [Daraz Nepal](https://s.daraz.com.np/s.Z2SkW) |
| 11 | USB-A to USB-C Data & Charging Cable | 1 | $0.67 | $0.67 | [Daraz Nepal](https://www.daraz.com.np/products/usb-type-c-data-cable-fast-charging-usb-c-charger-i104060438.html) |
| 12 | Estimated Combined Shipping (JLCPCB Direct Line + Daraz Nepal) | 1 | $5.00 | $5.00 | [JLCPCB](https://jlcpcb.com) |

Full CSV version: [BOM.csv](BOM.csv)

## Hardware & Design Files
* **Gerber Archive:** [Gerber_PCB1_2026-12-04.zip](Gerber_PCB1_2026-12-04.zip)
* **Build Journal:** [JOURNAL.md](JOURNAL.md)
