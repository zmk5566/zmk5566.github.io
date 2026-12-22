---
layout: project
permalink: /shallowgroove/
title: "ShallowGroove"
project_name: "ShallowGroove"
seo_title: "ShallowGroove — Everything-is-a-Plugin DAW (Faust + LLM) | Zhengyang Kenny Ma"
description: "ShallowGroove is an open-source, LLM-enabled, Faust-powered Digital Audio Workstation (DAW) for macOS and Windows by Zhengyang Kenny Ma (zmk5566), built around the philosophy that everything is a plugin—including the DAW itself."
year: "2026"
project_type: "Digital Audio Workstation (DAW)"
tagline: "Everything is a Plugin... including a Digital Audio Workstation."
nav_color: w3-indigo
header_color: w3-blue
image: "https://raw.githubusercontent.com/zmk5566/shallowgroove/main/media/arrangement.png"
image_alt: "ShallowGroove DAW Arrangement view with mixer, Faust DSP device chain, and piano roll"
hero_image: "https://raw.githubusercontent.com/zmk5566/shallowgroove/main/media/arrangement.png"
hero_alt: "ShallowGroove DAW playing Korobeiniki in Arrangement view with mixer, device chain, and piano roll"
schema_type: "SoftwareApplication"
application_category: "MultimediaApplication"
operating_system: "macOS, Windows"
code_repo: "https://github.com/zmk5566/shallowgroove"
download_url: "https://github.com/zmk5566/shallowgroove/releases/latest"
keywords: "ShallowGroove, DAW, Digital Audio Workstation, Faust, Audio DSP, WebAssembly, LLM, DeepSeek, MCP, HexBlocks, Zhengyang Kenny Ma, zmk5566"
tags:
  - MUSIC
  - HCI
links:
  - label: "GitHub Repository"
    url: "https://github.com/zmk5566/shallowgroove"
  - label: "Download (macOS / Windows)"
    url: "https://github.com/zmk5566/shallowgroove/releases/latest"
  - label: "Powered by Faust Showcase"
    url: "https://faust.grame.fr/community/powered-by-faust/#shallowgroove"
---

## Overview

**ShallowGroove** is an open-source, LLM-enabled Digital Audio Workstation (DAW) for **macOS** and **Windows**, created by **Zhengyang Kenny Ma** (`zmk5566`). Inspired by the everything-is-a-plugin architecture of DeepSeek Harness, ShallowGroove treats every musical, UI, and audio component—including the DAW itself—as an inspectable, hackable plugin.

## Key Features

- **Compose & Perform**: Record MIDI with metronome and count-in, draw and edit notes and velocity in the piano roll, launch clips or full scenes in Session view, and arrange linked or forked variations on the timeline.
- **Live Faust DSP Sound Design**: Instruments and audio effects are written in [Faust](https://faust.grame.fr/) and compiled in real time. Open any device's DSP panel to edit its source code live while inspecting waveform, spectrum, and spectrogram plots.
- **Optional LLM Assistant & MCP / Headless CLI**: Connect an optional DeepSeek assistant (with your own API key) to edit MIDI, arrange clips, and write Faust patches—or drive arrangements programmatically from Codex / DeepSeek Harness over **MCP** and a **headless CLI** with WAV export.
- **Play with HexBlocks Hardware**: Connect modular [HexBlocks](https://zmk5566.github.io/Hexblocks/) hexagonal knobs, buttons, and sensors via HexBlocks Connect to map physical gestures directly to synths, effects, and mixer automation.

## Download & Source

- **Latest builds (macOS & Windows)**: [GitHub Releases](https://github.com/zmk5566/shallowgroove/releases/latest)
- **Source code & documentation**: [github.com/zmk5566/shallowgroove](https://github.com/zmk5566/shallowgroove)
