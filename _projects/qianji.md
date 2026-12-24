---
layout: project
permalink: /projects/qianji/
title: "Qianji (千机) · 弦语千机"
project_name: "Qianji (千机) — A Thousand Machines in Distributed Performance"
seo_title: "Qianji (千机) — Resilient Distributed Performance Framework & 弦语千机 | Zhengyang Kenny Ma"
description: "Qianji is a resilient web-based framework for orchestrating hundreds of audience smartphones in live distributed performance, premiered in The Discourse of an Instrument, and a Thousand Machines (弦语千机) with 421 live audience phones (NIME 2026)."
year: "2026"
project_type: "NIME 2026 · Distributed Performance Framework & Live Work"
tagline: "A resilient framework for orchestrating 'a thousand machines'—turning 421 audience smartphones into a luminous and acoustic resonant body."
nav_color: w3-deep-purple
header_color: w3-deep-purple
image: "/res/qianji-guqin-stage-teaser.jpg"
image_alt: "Guqin performer on stage during The Discourse of an Instrument, and a Thousand Machines powered by Qianji"
hero_image: "/res/qianji-guqin-stage-teaser.jpg"
hero_alt: "Guqin performer on stage during The Discourse of an Instrument, and a Thousand Machines (弦语千机)"
schema_type: "CreativeWork"
keywords: "Qianji, 千机, 弦语千机, Distributed Music, Audience Participation, Web Audio, Guqin, NIME 2026, Ruilei Duan, Zhengyang Kenny Ma, zmk5566"
tags:
  - HCI
  - NIME
  - MUSIC
links:
  - label: "Interactive Project Site"
    url: "https://zmk5566.github.io/qianji/"
  - label: "Random Works Memory"
    url: "/works.html"
---

## Overview

**Qianji (千机)** unifies a resilient distributed performance framework and its live concert realization, ***The Discourse of an Instrument, and a Thousand Machines* (弦语千机)**, created by Ruilei Duan and **Zhengyang Kenny Ma** (`zmk5566`, corresponding author) and accepted to **NIME 2026** (London). Turning audience smartphones into a synchronized luminous and acoustic field—with no app installation required—the largest live concert array reached **421 audience phones** behaving together as an extended resonant body for the solo Guqin.

## Architecture & Live Performance

- **Resilient Stateless Orchestration**: Instead of fragile real-time audio streaming, Qianji preloads compact per-seat binary envelopes (`.bin / seat`) derived from video envelopes and the venue seat map, then dispatches lightweight Server-Sent Events (`SSE`) cues and `HTTP /time` clock synchronization from a stateless VPS to hundreds of Web Audio browser clients.
- **Spatialized Audience Array**: Each audience member's phone acts as a spatially addressed node in the concert hall, propagating light and sound ripples across the seating geometry in dialogue with the live Guqin performer on stage.

## Performance & System Visuals

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/qianji-teaser.jpg' | relative_url }}" alt="Audience members holding glowing smartphones running Qianji Web Audio clients in the concert hall" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Audience Smartphone Array</strong> — Concertgoers joining the distributed performance directly through mobile browsers, scaling up to 421 live devices.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/qianji/architecture.png' | relative_url }}" alt="Qianji system architecture diagram showing video envelope, seat map, stateless VPS, SSE cues, and Web Audio clients" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Qianji System Architecture</strong> — Seat-mapped preloading, stateless VPS cue dispatch over SSE, and HTTP time synchronization across Web Audio clients.
    </figcaption>
  </figure>
</div>

## Related Publications & Works

- R. Duan and **Z. Ma\*** (2026). *Qianji: A Resilient Framework for Orchestrating "A Thousand Machines" in Distributed Performance*. Accepted to Proceedings of New Interfaces for Musical Expression (NIME 2026), London.
- R. Duan and **Z. Ma** (2026). *The Discourse of an Instrument, and a Thousand Machines (弦语千机)* — Live Guqin and distributed audience-phone performance (NIME 2026). Also archived in [Random Works Memory](/works.html).
