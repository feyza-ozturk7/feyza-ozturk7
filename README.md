# Hi, I'm Feyza Öztürk 👋

**Electrical & Electronics Engineering Student · Marmara University**

I'm interested in embedded systems, microcontroller firmware in C/C++, power-stage circuit design, and interactive hardware products that combine electronics with everyday experiences.

---

### 🔧 Featured Projects

#### ✨ [AURA – Smart Fragrance & Ambient Lighting Console](https://github.com/feyza-ozturk7/aura-luxury-fragrance-ecosystem)
[![Simulate on Wokwi](https://img.shields.io/badge/Live_Demo-Wokwi-00979D?style=flat-square&logo=arduino&logoColor=white)](https://wokwi.com/projects/482155879410634753)
[![Build & Sim Test](https://img.shields.io/github/actions/workflow/status/feyza-ozturk7/aura-luxury-fragrance-ecosystem/build.yml?branch=main&style=flat-square&label=Build_%26_Sim_Test)](https://github.com/feyza-ozturk7/aura-luxury-fragrance-ecosystem/actions/workflows/build.yml)

Gesture-controlled fragrance and ambient RGB lighting console built around the `ATmega328P` (Arduino Uno):
- **Non-blocking firmware:** 800 ms linear RGB transitions, 4 s integer-smoothstep idle breathing, 10 s mist duty-cycle control, and a 30 min dry-run sleep timer
- **Interfaces & storage:** `APDS-9960` I2C gesture polling, debounced fallback pushbuttons, interactive `9600` baud Serial CLI, and wear-aware EEPROM persistence
- **Hardware & verification:** Low-side `IRLZ44N` MOSFET power schematic + automated 10-assertion `ATmega328P` emulation test suite (`simavr`) in GitHub Actions

#### 🚦 [Traffic Light Controller](https://github.com/feyza-ozturk7/smart-traffic-light-system)
[![Simulate on Wokwi](https://img.shields.io/badge/Live_Demo-Wokwi-00979D?style=flat-square&logo=arduino&logoColor=white)](https://wokwi.com/projects/482222544240750593)
[![Build firmware](https://img.shields.io/github/actions/workflow/status/feyza-ozturk7/smart-traffic-light-system/build.yml?branch=main&style=flat-square&label=Build)](https://github.com/feyza-ozturk7/smart-traffic-light-system/actions/workflows/build.yml)

Arduino traffic light controller with an on-demand pedestrian crossing button — featuring walk/don't-walk LEDs, `millis()`-based button polling, minimum car-green enforcement, blinking walk warning, all-red safety clearance, and documented Ohm's-law resistor sizing.

---

### 🛠️ Tools & Technologies

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Arduino](https://img.shields.io/badge/Arduino_Uno_(ATmega328P)-00979D?style=flat-square&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-FF7F00?style=flat-square&logo=platformio&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi_Simulator-1E88E5?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions_%2B_simavr-2088FF?style=flat-square&logo=githubactions&logoColor=white)
