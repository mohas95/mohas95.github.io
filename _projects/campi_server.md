---
layout: page
title: campi server
description: A camera server for the Raspberry Pi that runs USB webcams and Luxonis OAK depth cameras and serves their images and data over HTTP, with live streaming to OBS, YouTube and Twitch, timelapse and health monitoring plugins.
img: assets/img/rpi_logo.png
github: https://github.com/mohas95/campi_server
importance: 1
category: utility software
permalink: /projects/campi/
toc:
  sidebar: left
---

## Overview

**campi** turns a Raspberry Pi (or any Debian-based Linux machine) and a camera into a network camera for scientific and computer-vision
rigs. It runs standard **USB webcams** and **Luxonis OAK depth cameras**, and serves their images and data over HTTP: live video, lossless
snapshots, raw arrays and synchronised captures. It's built on Flask and OpenCV, and is made to run unattended. Cameras reconnect on
their own after a crash or unplug, stale frames are never served, and the server restores its camera after a reboot.

The current release is **v1.0.1** ([release notes](https://github.com/mohas95/campi_server/releases)).

## Features

**Cameras and pipelines**

- USB (V4L2) webcams, with a choice of codec, resolution and frame rate.
- OAK cameras (DepthAI v3) run **pipelines**, plug-in modules that define what runs on the camera. Three ship with campi: one stream per
  camera module, colour with aligned depth in millimetres, and YOLO object detection on the camera. You can add your own without changing
  the server.
- Pipeline settings are generated in the web page, checked before they're applied, and rolled back if the camera rejects them.

**Images and data**

- Live MJPEG video of any stream, and single frames as lossless PNG (16-bit depth stays 16-bit), JPEG, raw bytes or NumPy arrays, with
  capture timestamps.
- Synchronised captures of several streams and data outputs, with metadata and lens calibration.
- Live streams of matched sets, for example each frame together with its detections.

**Plugins**

campi is extended by plugins, each with its own panel, settings and on/off state. They're managed from a Settings page, and can be loaded
from a folder or installed with pip. Three are built in:

- **publish:** sends a stream as H.264 video to OBS, VLC and browsers, and goes live on YouTube, Twitch, Facebook or Kick, several at once
  from one encode. Sound can be a looping music playlist, a USB microphone, or both.
- **timelapse:** saves chosen streams and data at a set interval, cleaning up old captures by age or size.
- **monitor:** records frame rate, network and Wi-Fi health, the Pi's temperature and throttling, and campi's own resources every
  minute, with charts and daily CSV logs.

## Getting started

On a Raspberry Pi, as the user that should run campi:

```bash
git clone https://github.com/mohas95/campi_server.git && cd campi_server
sudo bash scripts/install.sh      # add --with-streaming for OBS / YouTube / Twitch
```

Then open `http://<pi-address>:5000`. The install script sets up the dependencies, camera permissions and a service that starts campi on
boot. To update later, run `git pull && sudo bash scripts/install.sh`.

The [repository README](https://github.com/mohas95/campi_server) documents the API, and its `docs` folder has guides to
[writing pipelines](https://github.com/mohas95/campi_server/blob/main/docs/PIPELINES.md),
[writing plugins](https://github.com/mohas95/campi_server/blob/main/docs/PLUGINS.md) and
[streaming](https://github.com/mohas95/campi_server/blob/main/docs/STREAMING.md). campi is released under the GPL-3.0 license.

## Roadmap

- Authentication, and restricted access to system actions such as reboot and Wi-Fi settings
- Lighter per-viewer video and more simultaneous viewers
- Live camera controls (exposure, focus, IR projector) without restarting the pipeline
- Hardware H.264 encoding on OAK cameras, to use less of the Pi's CPU when streaming
