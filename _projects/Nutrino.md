---
layout: page
title: Nutrino
description: Open-source Raspberry Pi Pico W controller that monitors a hydroponic nutrient tank (pH, EC, water temperature and level) and publishes the readings over MQTT, with remote probe calibration.
img: assets/img/Nutrino.jpg
github: https://github.com/Controlled-Hydroponics-Imaging-Platform/nutrino_pico_firmware
importance: 3
category: open-source hardware
permalink: /projects/Nutrino/
toc:
  sidebar: left
---

## Overview

**Nutrino** is the nutrient-reservoir controller of [HORTIS]({{ '/projects/HORTIS/' | relative_url }}). It sits on the hydroponic
nutrient tank and reports its pH, electrical conductivity (EC), water temperature and water level once a second over MQTT, so the rest of
the platform can log the reservoir alongside the plant images and the [Atmino]({{ '/projects/Atmino/' | relative_url }}) climate data.

- **Temperature-compensated readings:** the water temperature probe is used to correct both pH and EC (EC is reported at 25 °C).
- **Remote calibration:** both probes are calibrated by sending a command over MQTT. Calibrations are saved to flash and survive reboots
  and firmware updates.
- **No hard-coded network settings:** Wi-Fi and the MQTT broker are set from a phone or browser through a captive portal.
- **Made to run unattended:** it reconnects after Wi-Fi or broker outages, keeps reporting when one sensor fails, and a hardware watchdog
  reboots it if it ever hangs.

The firmware is written in C++ on the Raspberry Pi Pico SDK, and is built on two of my libraries:
[Pico Captive Connect](https://github.com/mohas95/pico_captive_connect) (Wi-Fi setup, MQTT, reconnection) and
[Pico Common Sensors](https://github.com/mohas95/pico_common_sensors_lib) (sensor drivers and pH/EC calibration), both at v0.2.0.

## Hardware

A custom carrier board holds a Raspberry Pi Pico 2 W (a Pico W also works), a 24 V → 5 V buck converter and connectors for the four
sensors.

| Sensor                       | Measures                | Interface              | Pico pin           |
| ---------------------------- | ----------------------- | ---------------------- | ------------------ |
| DFRobot Gravity pH (v2)      | pH                      | Analog (ADC1)          | GP27               |
| DFRobot Gravity EC           | Electrical conductivity | Analog (ADC2)          | GP28               |
| DS18B20                      | Water temperature       | 1-Wire, 4.7 kΩ pull-up | GP1                |
| DFRobot A02YYUW (ultrasonic) | Water level             | UART1, 9600 baud       | GP4 (TX), GP5 (RX) |

<div class="row mt-3">
  <div class="col-sm-7 mt-3 mt-md-0">
    <a href="https://github.com/Controlled-Hydroponics-Imaging-Platform/nutrino_pico_firmware/blob/main/assets/nutrino_circuit_diagram_v1_1.pdf">
      <img src="{{ '/assets/img/projects/nutrino/circuit.jpg' | relative_url }}" class="img-fluid rounded z-depth-1" alt="Nutrino v1.1 circuit schematic" loading="lazy">
    </a>
  </div>
  <div class="col-sm-5 mt-3 mt-md-0">
    <a href="https://github.com/Controlled-Hydroponics-Imaging-Platform/nutrino_pico_firmware/blob/main/assets/nutrino_pcb_design_v1_1.pdf">
      <img src="{{ '/assets/img/projects/nutrino/pcb.jpg' | relative_url }}" class="img-fluid rounded z-depth-1" alt="Nutrino v1.1 PCB layout, top layer" loading="lazy">
    </a>
  </div>
</div>
<div class="caption">
  Nutrino v1.1: circuit schematic (left) and PCB layout (right). Click either one for the PDF. The 3D CAD model (STEP) is in the
  repository's <code>assets</code> folder.
</div>

## Data and commands

Nutrino talks to an MQTT broker on three topics:

| Topic                | Direction     | Content                               |
| -------------------- | ------------- | ------------------------------------- |
| `nutrino/sensor_out` | Pico → broker | Sensor readings as JSON, every second |
| `nutrino/status_out` | Pico → broker | Calibration progress and results      |
| `nutrino/cmd`        | broker → Pico | Commands: `calph`, `calec`, `cancel`  |

A reading looks like this:

```json
{
  "ph": 6.12,
  "ph_voltage_mv": 1745.2,
  "ec_ms_cm": 1.38,
  "ec_voltage_mv": 226.4,
  "temperature_c": 21.44,
  "distance_mm": 412.0,
  "compensation_temp_c": 21.44,
  "temp_fallback": 0
}
```

`distance_mm` is the distance from the ultrasonic sensor down to the water surface. The raw probe voltages are included so calibration can
be checked. A sensor that fails or is unplugged is reported as `null` and comes back on its own. If the temperature probe fails, pH and EC
keep reporting without compensation and `temp_fallback` becomes `1`.

## Calibration

1. Rinse the probe and put it in a buffer solution, with the temperature probe in the same solution: pH 7 or pH 4 for the pH probe,
   1.413 or 12.88 mS/cm for the EC probe.
2. Send `calph` or `calec` to `nutrino/cmd`, for example `mosquitto_pub -h <broker-ip> -t nutrino/cmd -m calph`. The same commands also
   work from the USB serial console.
3. Watch `nutrino/status_out`. Once the voltage has been stable for about 10 seconds, the calibration point is saved and a result message
   is sent. It gives up after 30 seconds.
4. Repeat with the second buffer.

## Getting started

```bash
git clone https://github.com/Controlled-Hydroponics-Imaging-Platform/nutrino_pico_firmware.git
cd nutrino_pico_firmware
git submodule update --init --recursive
mkdir build && cd build
cmake ..            # Pico 2 W by default; cmake -DPICO_BOARD=pico_w .. for a Pico W
make -j$(nproc)
```

Hold BOOTSEL while plugging in the Pico, and copy `build/nutrino.uf2` onto it. On first boot it opens a Wi-Fi network called `PicoSetup`
(password `pico1234`): join it, enter your Wi-Fi details, then open the device's address in a browser to set the MQTT broker.

Full instructions, the complete list of MQTT messages and calibration details are in the
[repository README](https://github.com/Controlled-Hydroponics-Imaging-Platform/nutrino_pico_firmware). The firmware is released under the
GPL-3.0 license.
