---
layout: page
title: Atmino
description: Open-source Raspberry Pi Pico W controller that monitors the growing environment (CO₂, temperature, humidity and light) and publishes the readings over MQTT.
img: assets/img/Atmino.jpg
github: https://github.com/Controlled-Hydroponics-Imaging-Platform/atmino_pico_firmware
importance: 2
category: open-source hardware
permalink: /projects/Atmino/
toc:
  sidebar: left
---

## Overview

**Atmino** is the climate sensor node of [HORTIS]({{ '/projects/HORTIS/' | relative_url }}). It measures the air around the plants,
CO₂ concentration, temperature, relative humidity and photosynthetically active radiation (PAR), and publishes the readings once a second
over MQTT. The platform logs them alongside the plant images and the [Nutrino]({{ '/projects/Nutrino/' | relative_url }}) reservoir data.

- **No hard-coded network settings:** Wi-Fi and the MQTT broker are set from a phone or browser through a captive portal.
- **Made to run unattended:** it reconnects after Wi-Fi or broker outages, keeps reporting when one sensor fails, and a hardware watchdog
  reboots it if it ever hangs.
- **Easy to check:** the USB serial console prints the same readings, so the sensors can be tested without an MQTT broker.

The firmware is written in C++ on the Raspberry Pi Pico SDK, and is built on two of my libraries:
[Pico Captive Connect](https://github.com/mohas95/pico_captive_connect) (Wi-Fi setup, MQTT, reconnection) and
[Pico Common Sensors](https://github.com/mohas95/pico_common_sensors_lib) (sensor drivers), both at v0.2.0.

## Hardware

Atmino runs on a Raspberry Pi Pico 2 W (a Pico W also works).

| Sensor          | Measures                   | Interface                   | Pins                   |
| --------------- | -------------------------- | --------------------------- | ---------------------- |
| Sensirion SHT35 | Temperature, humidity      | I2C0, 100 kHz, address 0x44 | SDA GPIO 4, SCL GPIO 5 |
| SenseAir K30    | CO₂                        | I2C1, 100 kHz, address 0x68 | SDA GPIO 6, SCL GPIO 7 |
| PAR sensor      | Photosynthetic light (PAR) | Analog (ADC0)               | GPIO 26                |

The K30 draws current peaks of over 300 mA while it samples, so it needs a power supply that can deliver that.

## Data

Readings are published to `atmino/sensor_out` every second:

```json
{ "co2_ppm": 612.0, "temperature_c": 21.37, "humidity_pct": 48.21, "par": 812.4 }
```

| Key             | Unit                   | Sensor |
| --------------- | ---------------------- | ------ |
| `co2_ppm`       | ppm                    | K30    |
| `temperature_c` | °C                     | SHT35  |
| `humidity_pct`  | % relative humidity    | SHT35  |
| `par`           | mV from the PAR sensor | Analog |

A sensor that fails or is unplugged is reported as `null` and comes back on its own once it responds again.

## Getting started

```bash
git clone https://github.com/Controlled-Hydroponics-Imaging-Platform/atmino_pico_firmware.git
cd atmino_pico_firmware
git submodule update --init --recursive
mkdir build && cd build
cmake ..            # Pico 2 W by default; cmake -DPICO_BOARD=pico_w .. for a Pico W
make -j$(nproc)
```

Hold BOOTSEL while plugging in the Pico, and copy `build/atmino.uf2` onto it. On first boot it opens a Wi-Fi network called `PicoSetup`
(password `pico1234`): join it, enter your Wi-Fi details, then open the device's address in a browser to set the MQTT broker.

Full instructions are in the [repository README](https://github.com/Controlled-Hydroponics-Imaging-Platform/atmino_pico_firmware). The
firmware is released under the GPL-3.0 license.
