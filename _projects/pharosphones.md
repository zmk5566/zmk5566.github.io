---
layout: project
permalink: /projects/pharosphones/
title: "Pharosphones"
project_name: "Pharosphones"
seo_title: "Pharosphones — Interactive Audience Participation Using Light (NIME 2024) | Zhengyang Kenny Ma"
description: "Pharosphones is an interactive live performance system combining music conduction with real-time computer vision tracking of 200+ audience mobile phone flashlights as a cybernetic performance ecosystem (NIME 2024)."
year: "2024"
project_type: "NIME 2024 · Interactive Performance Ecosystem"
tagline: "Interactive audience participation using mobile phone light, music conduction, and cybernetic feedback loops."
nav_color: w3-indigo
header_color: w3-indigo
image: "/res/pharosphones/live-performance.png"
image_alt: "Live performance of Pharosphones in a 270-degree concert hall with over 200 audience members raising mobile phone lights"
hero_image: "/res/pharosphones/live-performance.png"
hero_alt: "Live performance of Pharosphones in the 270-degree concert hall at Zhejiang Conservatory of Music"
schema_type: "CreativeWork"
keywords: "Pharosphones, Audience Participation, Cybernetics, Performance Ecosystem, Computer Vision, Music Conduction, NIME 2024, Zhengyang Kenny Ma, zmk5566"
tags:
  - HCI
  - NIME
  - MUSIC
links:
  - label: "Google Scholar (NIME 2024)"
    url: "https://scholar.google.com/citations?view_op=view_citation&hl=en&user=gLL_wO4AAAAJ&citation_for_view=gLL_wO4AAAAJ:UeHWp8X0CEIC"
---

## Overview

**Pharosphones** is an interactive live performance system by **Zhengyang Kenny Ma** (`zmk5566`), Iurii Kuzmin, Ruilei Duan, and Raul Masu, presented at **NIME 2024** (Utrecht, Netherlands). Designed for a 270-degree concert hall at the Zhejiang Conservatory of Music with over 200 audience members, Pharosphones uses mobile phones not as network clients but as **light emitters**, coupling live music conduction with a fisheye computer-vision pipeline to build a recursive cybernetic performance ecosystem.

## System & Cybernetic Design

- **Light as Shared Medium**: Audience members toggle and raise their phone flashlights in response to a conductor's improvisational gestures—making each participant's contribution immediately visible to the conductor, the rest of the audience, and the camera simultaneously.
- **Vision-to-Sound Feedback Loop**: A calibrated fisheye camera running on **ROS Kinetic** segments the 270-degree seating area into three spatial zones, extracts real-time light-intensity signals, and streams them over **OSC** to a **Max/MSP** granular synthesizer built from phone-related sounds (vibrations, ringtones, busy signals).
- **Recursive Performance Ecology**: The conductor, audience, and on-stage system designer form interlocking feedback loops ("cybernetics of cybernetics"), challenging conventional stage-audience hierarchies without requiring any prior musical training or app setup.

## System Overview

<figure style="margin: 0.9rem 0 1.2rem;">
  <img src="{{ '/res/pharosphones/system-overview.png' | relative_url }}" alt="Pharosphones cybernetic system overview connecting audiences, fisheye camera light detection, Max/MSP granular synthesis, conductor, and system designer" loading="lazy" style="width: 100%; border: 2px solid var(--line);">
  <figcaption style="margin-top: 0.45rem; font-size: 0.92rem; color: var(--muted);">
    <strong>Pharosphones Cybernetic Circuit</strong> — Three spatial audience zones tracked via fisheye camera feed a Max/MSP granular synthesizer while engaging in continuous feedback with the conductor and on-stage system designer.
  </figcaption>
</figure>

## Publication

- Z. Ma, I. Kuzmin, D. Ruilei, and R. Masu (2024). *Pharosphones: Interactive Audience Participation Using Light*. Proceedings of the International Conference on New Interfaces for Musical Expression (NIME '24), Utrecht, The Netherlands. [Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=gLL_wO4AAAAJ&citation_for_view=gLL_wO4AAAAJ:UeHWp8X0CEIC)
