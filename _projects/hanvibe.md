---
layout: project
permalink: /projects/hanvibe/
title: "Han-Vibe (喊vibe)"
project_name: "Han-Vibe (喊vibe)"
seo_title: "Han-Vibe (喊vibe) — Culturally-Situated Multimodal Interaction for Live Music | Zhengyang Kenny Ma"
description: "Han-Vibe is a terminal-based multimodal system for AI-mediated live electronic music performance drawing on hanmai (喊麦), unifying tactile parameter control, hot-reloadable Faust DSP editing, LLM-mediated typed intent, offline voice triggers, and PulseHub community sharing (ICMI '26)."
year: "2026"
project_type: "ACM ICMI 2026 · Multimodal Live Performance System"
tagline: "Culturally-situated multimodal interaction for AI-mediated live music performance."
nav_color: w3-amber
header_color: w3-orange
image: "/res/hanvibe/architecture.png"
image_alt: "Han-Vibe system architecture showing TuneTouch, LiveForge, VibeLink-Voice, VibeLink-Text, and PulseHub server"
hero_image: "/res/hanvibe/architecture.png"
hero_alt: "Han-Vibe execution paths and multimodal interaction architecture (TuneTouch, LiveForge, VibeLink-Voice, VibeLink-Text, PulseHub)"
schema_type: "CreativeWork"
keywords: "Han-Vibe, 喊vibe, Hanmai, 喊麦, Multimodal Interaction, Live Coding, Vibe Performing, Faust, LLM, ICMI 2026, Zhengyang Kenny Ma, zmk5566"
tags:
  - HCI
  - MUSIC
links:
  - label: "ACM DOI (ICMI '26)"
    url: "https://doi.org/10.1145/3776574.3831136"
---

## Overview

**Han-Vibe (喊vibe, "shout your vibe")** is a terminal-based multimodal system for live electronic music performance created by **Zhengyang Kenny Ma** (`zmk5566`), published at **ACM ICMI 2026** (Napoli, Italy). Drawing on *hanmai* (喊麦)—a Chinese internet music tradition in which an MC's voice modulates a live-streamed performance over a shared backtrack—Han-Vibe introduces **vibe performing**, extending AI-mediated "vibe coding" into bar-quantized live musical practice.

## Four Interaction Paradigms & PulseHub

- **TuneTouch**: Direct keyboard parameter manipulation bypassing the LLM and pending queue for immediate tactile control.
- **LiveForge**: Hot-reloadable [Faust](https://faust.grame.fr/) DSP editing—save any Faust file in your editor and the file watcher compiles and swaps the running synthesis graph in ~20–27 ms without stopping the transport.
- **VibeLink-Text**: Natural-language LLM-mediated control (`set_param`, `set_pattern`, `edit_dsp`) queued asynchronously and committed cleanly at the next bar boundary, preserving rhythmic alignment.
- **VibeLink-Voice**: Offline Vosk keyword-to-scene vocal triggers ("drop", "build", "stop") reconfiguring the *hanmai* MC's shouting gesture as deterministic scene-level control.
- **PulseHub (脉冲社)**: A shared FastAPI + SQLite community resource layer for browsing and loading reusable Faust DSP instruments and performance scenes live, echoing *hanmai*'s tradition of shared backtracks.

## Publication

- Z. Ma (2026). *Han-Vibe: Culturally-Situated Multimodal Interaction for AI-Mediated Live Music Performance*. Proceedings of the 2026 International Conference on Multimodal Interaction (ICMI '26), Napoli, Italy, pp. 258–262. DOI: [10.1145/3776574.3831136](https://doi.org/10.1145/3776574.3831136)
