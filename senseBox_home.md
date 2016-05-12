senseBox Home -- manual
===================

> **warning:**

> - Electrostatic discharges may damage or destroy the electronic components! Before touching the components, please ground yourself by touching a radiator or similar.
> - Circuit boards and other electronic components may contain toxic chemicals. Please wash your hands after the assembly of your senseBox.
> - Please dispose the electronic components eco-friendly, if available at your local collection point for electrical waste.

---
### Contents of your senseBox
Before starting out, you should check wether your box contains all required components. See below for a complete inventory list.

![Content](https://github.com/sensebox/OER_EN/wiki/images_home/01_contents.png)

**A. Main board consisting of 3 circuit boards:**

The three boards are stacked on top of each other:
- **bottom:** Microcontroller `Wattuino Uno R3`, contains the main computing and IO unit.
- **mid:** Ethernet Shield `W5500`, provides the board with an ethernet connection.
- **top:** custom `senseBox Shield`, provides an real time clock (`RV-8523-C3 RTC`), microSD-slot, and connectors for the sensors.

**B. Basic configuration with 4 sensors:**

- `HDC1008` -- thermometer and hygrometer, measuring temperature (°C) and relative air humidity (%)
- `BMP280` -- barometer, measuring air pressure (Pascal)
- `TSL45315` -- luxmeter, measuring intensity of the visible light spectrum (Lux)
- `VEML6070` -- UV-light sensor, measuring intensity of UV-light radiation (μW/cm²)

**C. Connection cables for sensors & USB**

- 1x USB Type B cable: for the connection between the Wattuino and your computer
- 3x short connection cable: for three of the sensors
- 1x long connection cable: for flexible positioning of the `HDC1008`

**D. Powersupply**

---

read on [here](https://github.com/sensebox/OER_EN/wiki/sensebox_home_assembly)!
