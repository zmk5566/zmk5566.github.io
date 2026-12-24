---
layout: project
permalink: /shallowgroove/
title: "ShallowGroove"
project_name: "ShallowGroove"
seo_title: "ShallowGroove — Everything-is-a-Plugin DAW (Faust + LLM) | Zhengyang Kenny Ma"
description: "ShallowGroove is an open-source, LLM-enabled, Faust-powered Digital Audio Workstation (DAW) for macOS and Windows by Zhengyang Kenny Ma (zmk5566), built around the philosophy that everything is a plugin—including the DAW itself."
year: "2026"
project_type: "Digital Audio Workstation (DAW) · Open-Source"
tagline: "Everything is a Plugin... including a Digital Audio Workstation."
nav_color: w3-indigo
header_color: w3-blue
image: "/res/shallowgroove/arrangement.png"
image_alt: "ShallowGroove DAW Arrangement view with mixer, Faust DSP device chain, and piano roll"
hero_image: "/res/shallowgroove/arrangement.png"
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

## Workspace & Hardware Visuals

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/shallowgroove/session.png' | relative_url }}" alt="ShallowGroove Session view with clip launching grid, mixer, and device chain" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Session View &amp; Clip Launching</strong> — Launch individual clips or full scenes live with real-time mixer and device chain controls.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/shallowgroove/inspect.png' | relative_url }}" alt="ShallowGroove live Faust DSP editor with waveform, spectrum, and spectrogram inspection" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Live Faust DSP &amp; Signal Inspection</strong> — Edit Faust source code in place while monitoring real-time waveform, spectrum, and spectrogram plots.
    </figcaption>
  </figure>
</div>

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/shallowgroove/assistant.png' | relative_url }}" alt="ShallowGroove optional LLM assistant authoring MIDI clips and Faust DSP patches" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Optional LLM Assistant &amp; MCP</strong> — Draft MIDI phrases, arrange tracks, or iterate on Faust patches with inspectable tool calls.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/shallowgroove/hexblocks-hardware.jpg' | relative_url }}" alt="Modular HexBlocks hexagonal hardware controllers paired with ShallowGroove" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>HexBlocks Hardware Coupling</strong> — Snap together hexagonal knobs, buttons, and sensors to control synths and mixer parameters via HexBlocks Connect.
    </figcaption>
  </figure>
</div>

## Download & Source

- **Latest builds (macOS & Windows)**: [GitHub Releases](https://github.com/zmk5566/shallowgroove/releases/latest)
- **Source code & documentation**: [github.com/zmk5566/shallowgroove](https://github.com/zmk5566/shallowgroove)
- **Faust community feature**: [Powered by Faust Showcase](https://faust.grame.fr/community/powered-by-faust/#shallowgroove)
