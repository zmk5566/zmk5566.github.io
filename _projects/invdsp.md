---
layout: project
permalink: /projects/invdsp/
title: "InvDSP"
project_name: "InvDSP — From Audio to Editable Code"
seo_title: "InvDSP — Bi-Level Neuro-Symbolic Synthesis of Audio DSP Programs | Zhengyang Kenny Ma"
description: "InvDSP is a training-free bi-level neuro-symbolic framework that reverse-engineers unknown black-box audio effects and polyphonic synthesizers into standalone, real-time, human-editable Faust DSP code (arXiv:2612.38842)."
year: "2026"
project_type: "arXiv Preprint · Live Interactive Demo (24 WASM Plugins)"
tagline: "Bi-level neuro-symbolic synthesis of standalone, real-time, human-editable audio DSP programs from active paired dry/wet recordings."
nav_color: w3-teal
header_color: w3-teal
image: "/res/invdsp/framework.png"
image_alt: "InvDSP training-free bi-level neuro-symbolic audio-to-DSP framework diagram"
hero_image: "/res/invdsp/framework.png"
hero_alt: "InvDSP bi-level neuro-symbolic framework coupling an outer LLM symbolic DSP architect with an inner derivative-free parameter optimizer"
schema_type: "SoftwareApplication"
application_category: "MultimediaApplication"
operating_system: "WebAssembly, macOS, Linux"
code_repo: "https://github.com/zmk5566/InvDSP"
keywords: "InvDSP, Audio-to-DSP, Neuro-Symbolic Synthesis, Faust, Audio Effects, Synthesizer Reverse Engineering, LLM, WebAssembly, arXiv 2612.38842, Zhengyang Kenny Ma, zmk5566"
tags:
  - MUSIC
  - HCI
links:
  - label: "Live Interactive Demo (24 WASM Plugins)"
    url: "/InvDSP/"
  - label: "arXiv:2612.38842"
    url: "https://arxiv.org/abs/2612.38842"
  - label: "Paper PDF (9 pages)"
    url: "/InvDSP/paper.pdf"
  - label: "GitHub Repository"
    url: "https://github.com/zmk5566/InvDSP"
---

## Overview

**InvDSP** (*From Audio to Editable Code: Bi-Level Neuro-Symbolic Synthesis of Audio DSP Programs*) is a training-free bi-level neuro-symbolic framework by **Zhengyang Kenny Ma** (`zmk5566`) that reverse-engineers unknown black-box audio processors from active paired dry/wet recordings into standalone, real-time, human-editable [Faust](https://faust.grame.fr/) DSP source code. Unlike neural proxies or fixed-rack knob optimizers, InvDSP outputs lightweight, inspectable programs running at **RTF 0.047 (21× real-time at 48 kHz)** that compile directly to WebAssembly, desktop, or embedded targets.

## Method & Key Results

- **Bi-Level Neuro-Symbolic Separation**: An outer LLM synthesizes discrete signal graphs and parameter bounds from task-agnostic acoustic probes and local API lookup, while an inner compiled engine (Faust + headless LLVM-JIT) fits continuous parameters via derivative-free search over a phase-tolerant spectral-modulation loss—returning structural residuals and bound-saturation flags for targeted revision.
- **Leakage-Free Stereo Benchmark (InvAFx-12)**: Evaluated across 12 stereo effects across six families (including two pure-JS black boxes with zero Faust ground truth) on four disjoint unseen songs, cutting GPT-6.3-Astra audio-only error by **44.0%** (4.43 → 2.48 ± 0.03 dB MR-STFT, *p* < 0.001) and beating 540-eval fixed-rack CMA-ES (*p* = 0.027) and Coord+ES (*p* = 0.042).
- **Audio-Blind Open Models & Polyphonic Synths (InvSynth-4)**: Audio-blind DeepSeek-Flash (3.20 ± 0.31 dB) outperforms native-audio MLLMs (*p* = 0.005), and the same architecture transfers via probe adaptation to polyphonic symbolic-to-audio synthesizers (**4.77 dB**, 4/4 sweep).

## Benchmark Breakdown & Interactive Demo

<figure style="margin: 0.9rem 0 1.2rem;">
  <img src="{{ '/res/invdsp/results.png' | relative_url }}" alt="InvAFx-12 per-family unoptimized Log-Mel L1 breakdown across six effect families including pure-JS black boxes" loading="lazy" style="width: 100%; max-width: 720px; border: 2px solid var(--line);">
  <figcaption style="margin-top: 0.45rem; font-size: 0.92rem; color: var(--muted);">
    <strong>InvAFx-12 Per-Family Breakdown</strong> — Unoptimized Log-Mel* L1 (dB, lower is better) on 4 disjoint stereo songs across Nonlinear, Spectral/Spatial, Dynamics, Modulation, Time/Reverb, and Pure-JS Black-Box families.
  </figcaption>
</figure>

Try all **112 stereo audio comparisons** and **24 live in-browser Faust WebAssembly plugins** directly on the [InvDSP Interactive Demo Page](/InvDSP/).

## Preprint & Code

- Z. Ma (2026). *From Audio to Editable Code: Bi-Level Neuro-Symbolic Synthesis of Audio DSP Programs*. arXiv preprint [arXiv:2612.38842](https://arxiv.org/abs/2612.38842) · [PDF](/InvDSP/paper.pdf) · [GitHub](https://github.com/zmk5566/InvDSP)
