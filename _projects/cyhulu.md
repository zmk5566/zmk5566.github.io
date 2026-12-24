---
layout: project
permalink: /projects/cyhulu/
title: "CyHulu (赛葫芦)"
project_name: "CyHulu (赛葫芦)"
seo_title: "CyHulu (赛葫芦) — Reconfigurable Electronic Hulusi & Digital Companion | Zhengyang Kenny Ma"
description: "CyHulu (赛葫芦 / Sai-Hulu) is a reconfigurable electronic Hulusi with three interchangeable stopper configurations, capacitive sensing, breath input, ESP32 Wi-Fi/OSC, and Alan, an embodied digital companion for live performance (SIGGRAPH Asia 2026 Real-Time Live!)."
year: "2026"
project_type: "SIGGRAPH Asia 2026 Real-Time Live!"
tagline: "Reconfigurable Hulusi and an Embodied Digital Companion for Live Performance."
nav_color: w3-teal
header_color: w3-teal
image: "/res/cyhulu/live-fingering.jpg"
image_alt: "Live performance with CyHulu showing real-time capacitive fingering visualization alongside the acoustic Hulusi"
hero_image: "/res/cyhulu/live-fingering.jpg"
hero_alt: "Performer playing CyHulu with real-time capacitive finger-hole and breath feedback overlay"
schema_type: "CreativeWork"
code_repo: "https://github.com/zmk5566/Ruyi-Instrument"
keywords: "CyHulu, Sai-Hulu, 赛葫芦, Hulusi, Digital Musical Instrument, DMI, ESP32, OSC, Jianpu, SIGGRAPH Asia 2026, Zhengyang Kenny Ma, zmk5566"
tags:
  - MUSIC
  - HCI
links:
  - label: "ACM DOI (SIGGRAPH Asia 2026)"
    url: "https://doi.org/10.1145/3829334.3850166"
  - label: "GitHub (Sai-Hulu / Ruyi-Instrument)"
    url: "https://github.com/zmk5566/Ruyi-Instrument"
---

## Overview

**CyHulu (赛葫芦 / Sai-Hulu)** is a reconfigurable electronic Hulusi and embodied digital companion created by Shiqi Lin and **Zhengyang Kenny Ma** (`zmk5566`, corresponding author), presented at **SIGGRAPH Asia 2026 Real-Time Live!** (Kuala Lumpur, Malaysia). CyHulu connects acoustic Hulusi performance with real-time fingering visualization and **Alan**, a 3D embodied digital companion, preserving the instrument's familiar acoustic body and playing technique while supporting live demonstration, practice, and duet performance.

## Key Capabilities

- **Three Interchangeable Stopper Configurations**: Built around a modified acoustic Hulusi with **solid** (pure acoustic), **battery-only**, and **hybrid** (battery + seal + breath pressure) stoppers, paired with 7 capacitive sensing channels and an ESP32 wireless bridge streaming over local Wi-Fi without requiring venue internet access.
- **Live Feedback, Learn Mode & Duet Mode**: Distinguishes live sensor input from score-driven demonstration—offering single-hole fingering correction in live feedback, numbered Jianpu (简谱) playback with animated fingering in Learn mode, and accompaniment alongside the live acoustic player in Duet mode.

## Live Demo & System Overview

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/cyhulu/duet-companion.jpg' | relative_url }}" alt="Performer playing an acoustic CyHulu duet alongside Alan, the 3D embodied digital companion" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Duet with Alan</strong> — Performing an acoustic passage alongside the 3D embodied digital companion in real time.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/cyhulu/hardware-stopper.jpg' | relative_url }}" alt="Close-up of CyHulu reconfigurable acoustic gourd body with interchangeable stopper and breath tube" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Reconfigurable Hardware</strong> — Interchangeable stopper configuration integrating sensing and power into the familiar gourd body.
    </figcaption>
  </figure>
</div>

<figure style="margin: 0.9rem 0 1.2rem;">
  <img src="{{ '/res/cyhulu/sa26-overview.png' | relative_url }}" alt="Conceptual overview of the CyHulu ensemble-support scenario from SIGGRAPH Asia 2026 Real-Time Live!" loading="lazy" style="width: 100%; border: 2px solid var(--line);">
  <figcaption style="margin-top: 0.45rem; font-size: 0.92rem; color: var(--muted);">
    <strong>Ensemble-Support Overview (SIGGRAPH Asia 2026 Real-Time Live!)</strong> — Augmented Hulusi instruments connected through a wireless ensemble support system with synchronized numbered-notation parts.
  </figcaption>
</figure>

## Publication

- S. Lin and **Z. Ma\*** (2026). *CyHulu: Reconfigurable Hulusi and an Embodied Digital Companion for Live Performance*. Proceedings of the SIGGRAPH Asia 2026 Real-Time Live! (SA Real-Time Live! '26), Kuala Lumpur, Malaysia, pp. 1–2. DOI: [10.1145/3829334.3850166](https://doi.org/10.1145/3829334.3850166)
