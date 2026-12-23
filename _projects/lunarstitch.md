---
layout: project
permalink: /projects/lunarstitch/
title: "LunarStitch"
project_name: "LunarStitch"
seo_title: "LunarStitch — Fabrication-Linked 2D/3D Soft-Structure Authoring Studio | Zhengyang Kenny Ma"
description: "LunarStitch is an open-source, browser-native 2D/3D pattern drafting, real-time cloth and leather simulation, 1:1 cutting-table projection, and LLM-assisted soft-structure authoring studio (SIGGRAPH Asia 2026 Posters), by Zhengyang Kenny Ma and Xuetong Wang."
year: "2026"
project_type: "SIGGRAPH Asia 2026 Posters · Open-Source Studio (v2.0 Beta)"
tagline: "Fabrication-linked 2D/3D soft-structure authoring studio with live cloth simulation, 1:1 cutting-table projection, and an optional LLM agent harness."
nav_color: w3-purple
header_color: w3-indigo
image: "/res/lunarstitch/patchwork-trousers-mirror.webp"
image_alt: "LunarStitch v2 Studio showing unified 2D drafting with cross-panel mirror editing and live 3D draped wide-leg trousers"
hero_image: "/res/lunarstitch/patchwork-trousers-mirror.webp"
hero_alt: "LunarStitch v2 Studio showing unified 2D drafting with cross-panel mirror editing and live 3D draped wide-leg trousers"
schema_type: "SoftwareApplication"
application_category: "DesignApplication"
operating_system: "Web Browser, Docker"
code_repo: "https://github.com/zmk5566/LunarStitch"
download_url: "https://github.com/zmk5566/LunarStitch"
keywords: "LunarStitch, Soft-Structure Authoring, Computational Fabrication, Pattern Drafting, Cloth Simulation, AVBD, XPBD, Leathercraft, Cutting-Table Projector, LLM Agent Harness, SIGGRAPH Asia 2026, HCI, Zhengyang Kenny Ma, zmk5566"
tags:
  - HCI
links:
  - label: "GitHub Repository"
    url: "https://github.com/zmk5566/LunarStitch"
  - label: "Watch Demo Video (2:06 HD)"
    url: "#demo-video"
  - label: "ACM DOI (SIGGRAPH Asia 2026)"
    url: "https://doi.org/10.1145/3829333.3847909"
  - label: "Docker Image (GHCR)"
    url: "https://github.com/zmk5566/LunarStitch/pkgs/container/lunarstitch"
---

## Overview

**LunarStitch** is an open-source, fabrication-linked 2D/3D prototyping studio for apparel, pet wear, and structured leathercraft, created by **Zhengyang Kenny Ma** (`zmk5566`) and Xuetong Wang. Building on our **SIGGRAPH Asia 2026 Posters** foundation, **LunarStitch v2** brings declarative `.lunar` pattern authoring, unified 2D Bézier drafting, real-time 3D cloth and leather physics, paperless 1:1 cutting-table projection, and an optional LLM agent harness together inside a single browser-native studio.

<h2 id="demo-video">Demo Video</h2>

<p>A two-minute walkthrough covering interactive 3D draping and pinch-pull feedback, unified 2D drafting with Walk Seam matching, structured leather folding, real-world 1:1 cutting-table projection, and sketch-to-pattern co-design.</p>

<figure style="margin: 0.9rem 0 1.2rem;">
  <video
    controls
    preload="metadata"
    poster="{{ '/res/lunarstitch/demo-video-poster.webp' | relative_url }}"
    style="width: 100%; display: block;"
    aria-label="LunarStitch v2 full demo video (2:06 HD)"
  >
    <source src="{{ '/res/lunarstitch/lunarstitch-v2-demo.mp4' | relative_url }}" type="video/mp4">
    <track kind="captions" src="{{ '/res/lunarstitch/lunarstitch-v2-demo.vtt' | relative_url }}" srclang="en" label="English">
    <a href="{{ '/res/lunarstitch/lunarstitch-v2-demo.mp4' | relative_url }}">Download LunarStitch v2 Demo Video (MP4)</a>
  </video>
  <figcaption style="margin-top: 0.45rem; font-size: 0.92rem; color: var(--muted);">
    LunarStitch v2 Walkthrough (2:06 HD, English captions included) · Also hosted on
    <a href="https://github.com/zmk5566/LunarStitch/blob/main/docs/media/LunarStitch_v2_Demo_EN.mp4" rel="noopener">GitHub</a>.
  </figcaption>
</figure>

## Key Capabilities

- **Unified 2D Drafting & Live Walk Seam**: Edit every pattern piece together on one drafting sheet with Bézier handles, dart shaping, live edge-length matching (`Walk Seam`), cross-panel `Mirror / Split` symmetry for left and right panels, and collision-free `attach_to` patch pockets.
- **Interactive 3D Cloth & Structured Leather Simulation**: Run live drape simulation with direct 3D pinch-and-pull manipulation and Fit Map strain diagnostics on configurable human or canine studio forms, or solve deterministic equilibrium for folded multi-panel leather bags, gussets, zippers, and brass closures.
- **Paperless 1:1 Cutting-Table Projection & CAD Export**: Calibrate any overhead projector to a physical cutting mat with 4-point homography, nest pattern pieces around leather scars or fabric grain, and project 1:1 cut and stitch guides straight onto material—alongside tiled PDF, layered SVG, and R12 DXF export.
- **Optional LLM Agent Harness & Sketch-to-Pattern**: Connect DeepSeek, OpenAI-compatible, Anthropic-compatible, or local Ollama endpoints with 31 inspectable VFS and pattern tools to turn hand-drawn sketches or SVGs into editable 2D/3D garments with guarded before/after fit previews.

## Studio Visuals

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/lunarstitch/studio-apparel.webp' | relative_url }}" alt="LunarStitch 3D and 2D apparel workspace showing a tailored short-sleeve top with sculpted rosette ornament" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Apparel 3D + 2D Workspace</strong> — Set-in sleeves, configurable mannequin forms, fabric presets, and synchronized 2D pattern panels.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/lunarstitch/studio-leather.webp' | relative_url }}" alt="LunarStitch structured leathercraft workspace showing the folded Lunar Accordion Zip Camera Bag" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Structured Leathercraft</strong> — Multi-panel gusset folding, zipper &amp; brass hardware bindings, dynamic payload coupling, and equilibrium settle.
    </figcaption>
  </figure>
</div>

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/lunarstitch/projector-calibrate.webp' | relative_url }}" alt="LunarStitch cutting-table projector panel paired with live 2D draft sheet" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>1:1 Cutting-Table Control</strong> — Live nesting, mat presets, and real-time sync between drafting edits and projector layout.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/lunarstitch/projector-output.webp' | relative_url }}" alt="LunarStitch calibrated 1:1 projector output showing scar avoidance and color-coded stitch lines" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Projector Output &amp; Scar Avoidance</strong> — 4-point keystone calibration with color-coded seam pairings and interactive hide scar markers.
    </figcaption>
  </figure>
</div>

<div class="media-grid media-grid--split">
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/lunarstitch/draft-shiba-bandana.webp' | relative_url }}" alt="LunarStitch 2D drafting sheet folding a square bandana onto a parametric Shiba Inu studio form" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Pet Wear &amp; Fold-to-3D</strong> — Flat square bandana folded along its diagonal onto a parametric Shiba Inu studio form with Walk Seam checks.
    </figcaption>
  </figure>
  <figure style="margin: 0; flex: 1 1 300px;">
    <img src="{{ '/res/lunarstitch/dsh-sketch-to-shorts.webp' | relative_url }}" alt="LunarStitch Co-Designer LLM agent harness converting a sketch into relaxed shorts with guarded before/after fit preview" loading="lazy" style="width: 100%;">
    <figcaption style="margin-top: 0.35rem; font-size: 0.9rem; color: var(--muted);">
      <strong>Sketch-to-Pattern Co-Designer</strong> — Multimodal sketch intake, iterative natural-language edits, and guarded before/after fit proposals.
    </figcaption>
  </figure>
</div>

## Source Code & Self-Hosting

LunarStitch v2 is open-sourced under the **MIT License** and runs directly in any modern browser or via Docker (no API key is required for the full 2D/3D studio, cloth simulation, or 1:1 projector):

- **GitHub Repository**: [github.com/zmk5566/LunarStitch](https://github.com/zmk5566/LunarStitch)
- **Pre-built Docker Image**: `ghcr.io/zmk5566/lunarstitch:latest` ([GitHub Container Registry](https://github.com/zmk5566/LunarStitch/pkgs/container/lunarstitch))
- **Quick Start**: `docker compose up -d --build` (exposes the Studio at `http://localhost:4178`)

## Publication

- Z. K. Ma and X. Wang. *LunarStitch: A Community-Oriented Prototyping System for Fabrication-Linked Soft-Structure Authoring*. Proceedings of the SIGGRAPH Asia 2026 Posters, 1–2. DOI: [10.1145/3829333.3847909](https://doi.org/10.1145/3829333.3847909)
