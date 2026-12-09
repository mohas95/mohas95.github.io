---
layout: page
title: campi server
description: A camera server for the Raspberry Pi, built for research and computer-vision rigs. It runs USB webcams and Luxonis OAK depth cameras, serves their images, depth and data over HTTP, streams to OBS, YouTube and Twitch, and is extended with plugins.
img: assets/img/rpi_logo.png
github: https://github.com/mohas95/campi_server
importance: 1
category: utility software
permalink: /projects/campi/
toc:
  sidebar: left
---

## Overview

**campi** turns a Raspberry Pi (or any Debian-based Linux machine) and a USB webcam or Luxonis OAK camera into a reliable, scriptable
camera server. It's made for lab and field rigs that run unattended for weeks: plant and animal experiments, timelapses, or a livestream
of a garden or a hive.

- **A web page** to pick the camera, the format and the pipeline, watch it live and change settings.
- **An HTTP API** that hands your scripts exactly what they need: a PNG, a raw NumPy array, 16-bit depth in millimetres, or a synchronised
  set of frames with their metadata and lens calibration.
- **Reliability.** A crashed or unplugged camera reconnects by itself, stale frames are never served, and after a power cut everything
  comes back on its own.
- **Plugins** for everything else: streaming, timelapses, health monitoring, or whatever you write.

The current release is **v1.0.2** ([release notes](https://github.com/mohas95/campi_server/releases)). campi is open source under the GNU
GPL v3 with a plugin exception (see [License](#license)).

## Features

**Cameras and pipelines**

- USB (V4L2) webcams, with a choice of codec, resolution and frame rate.
- OAK cameras (DepthAI v3) run **pipelines**, plug-in modules that define what runs on the camera. Three ship with campi: one stream per
  camera module, colour with aligned depth in millimetres (`rgbd`), and YOLO object detection on the camera (`yolo coco`). You can add
  your own without changing the server.
- Pipeline settings and profiles in the web page or the API, checked before they're applied, applied live where possible, and rolled back
  if the camera rejects them.

**Images and data**

- Live MJPEG video of any stream, with one shared encode for all viewers.
- Single frames as lossless PNG (16-bit depth stays 16-bit), JPEG, raw bytes or NumPy arrays, with capture timestamps.
- Synchronised captures of several streams and data outputs, with metadata and lens calibration, as `.npz` or `.zip`.
- Live streams of matched sets, for example each frame together with its own detections.

**Built to run unattended**

- Automatic reconnect with backoff when a camera crashes, stalls or is unplugged.
- The last camera is restored after a reboot, waiting for it if it isn't connected yet. A failed change rolls back to the previous
  camera.
- A one-command installer, a systemd service, and buttons to restart campi or the whole Pi from the web page.

## Use it from code

Every capture is one HTTP request away:

```bash
curl -o frame.png http://<pi-address>:5000/streams/default/frame          # lossless snapshot
curl -o cap.npz  "http://<pi-address>:5000/capture?streams=rgb,depth"      # synchronised colour + depth
```

```python
import io, json, numpy as np, requests

r = requests.get("http://<pi-address>:5000/capture?streams=rgb,depth")
z = np.load(io.BytesIO(r.content), allow_pickle=False)
rgb, depth = z["rgb"], z["depth"]              # depth: uint16, millimetres, aligned to rgb
meta = json.loads(str(z["metadata"]))          # timestamps, calibration, camera
```

## Plugins

Plugins add features on top of the camera, each with its own panel, settings, endpoints and on/off switch. They're managed from a
Settings page, where you can activate them, set their order, check what they need and install it from the browser. Three are built in:

- **publish:** sends a stream as H.264 video to OBS, VLC and browsers, and goes live on YouTube, Twitch, Facebook, Kick or any RTMP / SRT
  server, several at once from one encode. Sound can be a looping music playlist, a USB microphone, or both.
- **timelapse:** saves chosen streams, data and calibration at a set interval, cleaning up old captures by age, size and free space.
- **monitor:** records frame rate, network and Wi-Fi health, the Pi's temperature and throttling, and campi's own resources every
  minute, with charts, warnings, daily CSV logs and an optional automatic Wi-Fi restart.

You can write your own in a few lines, keep it in a folder or share it on PyPI, under **any licence you like**: campi's plugin API is
small and versioned, so server updates don't break plugins.

## Getting started

On a Raspberry Pi, as the user that should run campi:

```bash
git clone https://github.com/mohas95/campi_server.git && cd campi_server
sudo bash scripts/install.sh      # add --with-streaming for OBS / YouTube / Twitch
```

Then open `http://<pi-address>:5000`, pick your camera and press **Configure**. The install script sets up the dependencies, camera and
microphone permissions, and a service that starts campi on boot. To update later, run `git pull && sudo bash scripts/install.sh`.

## Documentation

| Guide                                                                                      | What's in it                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| [Install and run](https://github.com/mohas95/campi_server/blob/main/docs/INSTALL.md)       | the installer, manual install, passwordless sudo, configuration files, running as a service |
| [Cameras and pipelines](https://github.com/mohas95/campi_server/blob/main/docs/CAMERAS.md) | supported webcams, the built-in OAK pipelines, pipeline settings, health and reconnect      |
| [HTTP API](https://github.com/mohas95/campi_server/blob/main/docs/API.md)                  | every endpoint, with examples                                                               |
| [Writing a pipeline](https://github.com/mohas95/campi_server/blob/main/docs/PIPELINES.md)  | run your own code on an OAK camera                                                          |
| [Plugins](https://github.com/mohas95/campi_server/blob/main/docs/PLUGINS.md)               | using, writing and sharing plugins; the timelapse and monitor plugins                       |
| [Streaming](https://github.com/mohas95/campi_server/blob/main/docs/STREAMING.md)           | OBS, VLC, browsers, YouTube, Twitch, music and microphone                                   |
| [Change log](https://github.com/mohas95/campi_server/blob/main/CHANGES.md)                 | what changed in each version                                                                |

## Roadmap

- Login and access control (campi currently trusts its network; see the
  [security notes](https://github.com/mohas95/campi_server/blob/main/SECURITY.md))
- Hardware H.264 encoding on OAK cameras, to use much less of the Pi's CPU when streaming
- Lighter per-viewer video and more simultaneous viewers
- Live camera controls (exposure, focus, IR projector) without restarting the pipeline
- Several published streams at once, for example colour and depth

## Contributing

Contributions of every size are welcome: a bug report from your hardware, a docs fix, a new pipeline or a plugin. Testing on other
hardware (Raspberry Pi 4, other OAK models, other webcams) is especially useful right now. The
[contributing guide](https://github.com/mohas95/campi_server/blob/main/CONTRIBUTING.md) explains how to get set up, and ideas are
welcome in the [issues](https://github.com/mohas95/campi_server/issues).

## License

campi is free software under the [GNU GPL v3](https://github.com/mohas95/campi_server/blob/main/LICENSE) (or later), with a
[plugin exception](https://github.com/mohas95/campi_server/blob/main/PLUGIN-EXCEPTION.md):

- **campi itself stays open.** Anyone who distributes a modified campi must share its source under the GPL.
- **Plugins and pipelines can use any licence**, open or closed, free or paid, as long as they work with campi only through its plugin
  and pipeline APIs.
- **The examples in the docs** are under MIT-0, so they can be copied freely as the start of your own plugin.

If you use campi in research, the **"Cite this repository"** button on the
[GitHub page](https://github.com/mohas95/campi_server) gives a ready-made citation.
