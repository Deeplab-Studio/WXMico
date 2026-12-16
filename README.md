# WXMico (ESP32-C3)

[![Sponsor](https://img.shields.io/badge/Sponsor-Deeplab--Studio-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/Deeplab-Studio)

A compact **ESP32-C3 SuperMini** weather/air-quality sensor board over I²C.
Designed as a hardware companion for the [DLS-Weather-Node](https://github.com/Deeplab-Studio/DLS-Weather-Node) firmware.

- **V1:** ESP32-C3 SuperMini + **BME680** module (temperature, humidity, pressure, gas)
- **V2:** ESP32-C3 SuperMini + **AHT20** (temperature & humidity) + **SPA06-003** (barometric pressure) with I²C pull-ups

## PCB
### Front & Back Views
<p align="center">
  <img src="images/img1.png" alt="PCB Front" height="350">
  <img src="images/img3.png" alt="PCB Back" height="350">
</p>

<p align="center">
  <img src="images/img4.png" alt="PCB Top" height="350">
  <img src="images/img2.png" alt="PCB Front (angle)" height="350">
</p>

---
### Schematic (V2)
![Schematic](schematic/SCH_WXMico.png)

---
## ⚙️ Features
### V2
- **MCU:** ESP32-C3 SuperMini
- **Temperature & Humidity:** AHT20 (I²C)
- **Barometric Pressure:** SPA06-003 (Goertek)
- **I²C Bus:** SDA / SCL with 4.7kΩ pull-ups (R1, R2)
- **Decoupling:** 10µF (C1)
- **Power:** 5V USB / 3.3V

### V1
- **MCU:** ESP32-C3 SuperMini
- **Sensor:** BME680 breakout module (temperature, humidity, pressure, gas) on a 6-pin header: VCC, GND, SCL, SDA, SDO, CS — footprint also fits BMP/BME280 modules
- **I²C Bus:** SDA / SCL
- **Power:** 5V USB / 3.3V (VCC / GND pads)

- **Firmware:** [DLS-Weather-Node](https://github.com/Deeplab-Studio/DLS-Weather-Node)

---
### Files
| Version | BOM | Gerber | Pick & Place | Schematic |
| --- | --- | --- | --- | --- |
| V1 | `pcb/Version-1/BOM_Board1_PCB1_2026-12-16.xlsx` | `pcb/Version-1/Gerber_PCB1_2026-12-16.zip` | `pcb/Version-1/PickAndPlace_PCB1_2026-12-16.xlsx` | `schematic/SCH_WXMico_V1_2026-12-16.pdf` |
| V2 | `pcb/Version-2/BOM_Board1_PCB1_2026-12-16.xlsx` | `pcb/Version-2/Gerber_PCB1_2026-12-16.zip` | `pcb/Version-2/PickAndPlace_PCB1_2026-12-16.xlsx` | `schematic/SCH_WXMico_2026-12-16.pdf` |

### V1 Images
<p align="center">
  <img src="images/version-1/img1.png" alt="PCB V1 Front" height="350">
  <img src="images/version-1/img3.png" alt="PCB V1 Back" height="350">
</p>

<p align="center">
  <img src="images/version-1/img4.png" alt="PCB V1 Top" height="350">
  <img src="images/version-1/img2.png" alt="PCB V1 Front (angle)" height="350">
</p>

### Schematic (V1)
![Schematic V1](schematic/SCH_WXMico_V1.png)

---
### Developer By [Uğur ALTINSOY](https://github.com/uguraltinsoy)
---
### Donate

[![Buy Me a Coffee](https://img.buymeacoffee.com/button-api/?text=Buy+me+a+coffee&emoji=☕&slug=kullaniciadın&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/uguraltnsy)

---
### Social
[![Twitter](https://img.shields.io/badge/twitter-%231DA1F2.svg?&style=for-the-badge&logo=twitter&logoColor=white)](https://twitter.com/uguraltnsy)
[![Instagram](https://img.shields.io/badge/instagram-%23E4405F.svg?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ugur.altnsy)
[![Linkedin](https://img.shields.io/badge/linkedin-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/u%C4%9Fur-alt%C4%B1nsoy/)
[![Google Play](https://img.shields.io/badge/Google%20Play-414141?logo=google-play&logoColor=white&style=for-the-badge)](https://play.google.com/store/apps/developer?id=DeepLab&hl=tr)
