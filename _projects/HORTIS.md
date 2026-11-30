---
layout: page
title: HORTIS
description: Horticultural Observation and Robotics Testbed for Intelligent Systems, an open-source semi-autonomous robotics platform for indoor plant cultivation and multimodal plant-growth datasets.
img: assets/img/HORTIS.gif
importance: 1
category: research
permalink: /projects/HORTIS/
date: 2026-07-28
toc:
  sidebar: left
---

## Project overview

The goal of this project is to build an open-source, semi-autonomous robotics platform for indoor plant cultivation, with the purpose of improving knowledge systems for plant growth and crop cultivation practices. The **Horticultural Observation and Robotics Testbed for Intelligent Systems (HORTIS)** consists of hardware, sensor, and software subsystems that standardize spatiotemporal data acquisition protocols. These protocols build high-resolution pattern recognition datasets for use in several data fusion modeling techniques.

## Research objectives

Aside from the delightful plants our system produces, HORTIS's primary outputs are rich datasets that combine several modalities:

- **2D image sensor data**: direct camera readings (RGB and multispectral)
- **Image processing and computer vision outputs**
- **Ambient environment sensor data**, collected by [Atmino]({{ '/projects/Atmino/' | relative_url }})
- **Reservoir nutrient sensor data**, collected by [Nutrino]({{ '/projects/Nutrino/' | relative_url }})
- **End-effector spatial position**
- **3D structure reconstruction outputs**

These datasets are needed to build deep learning models that can perform classification and sequential prediction tasks during a plant's growth cycle. The platform simulates controlled environment agriculture growing conditions, especially those of commercial indoor production. It is the first step toward a larger set of research objectives for my Ph.D., which aim to answer the following questions:

- Can we predict biomass production, as well as key plant structures of leafy greens and more complex fruiting crops, from a sequence of images, environmental data, and nutrient data collected throughout growth under hydroponic conditions?
- Can we classify and detect the occurrence of plant stress during growth (anomaly detection)?
- Can we apply these models under less ideal conditions, with lower-quality or no image data, and still make similar predictions?

## Documentation

This page will compile all documentation for reproducing the HORTIS system.

## Contributors

**Development team:** Mohamed Debbagh, Axel Refalo

**Acknowledgements:** Alice Aisi Liang, Mark Lefsrud, Shangpeng Sun

**Project collaborators:** Nakiya, Yasmeen Hitti, Brandon Saulnier
