# LED Frame Extractor

A toolchain for animating RGBW LED strips driven by a Beckhoff **EL2574** terminal via **TwinCAT 3**.

**[→ Open the tool in your browser](https://mattklev.github.io/LED-Frame-Extractor/HTML/led-frame-extractor.html)**

---

## How it works

1. **Design** — Author an SVG animation using SMIL `<animateTransform>` or `<animate>` elements. The SVG `width` attribute sets the LED count.
2. **Extract** — Open the tool, pick a preset or paste your SVG, set FPS/duration, and click **Capture Frames**. The tool renders the animation frame-by-frame into a hidden canvas, samples a 1px-tall horizontal strip, and collects per-LED RGBW values.
3. **Export** — Click **Export JSON** to download a file like `OrangeStreak_led_frames_30fps_90f_60Leds.json`.
4. **Deploy** — Drop the JSON into the TwinCAT boot project folder and reference it from the PLC with `%TC_BOOTPRJPATH%`.
5. **Play** — The PLC loads the file at startup, allocates a frame buffer, and cycles through frames at the target FPS — no recompile needed to change animations.

## Designing animations with an LLM

The intended workflow is to describe what you want in plain language to an LLM (Claude, ChatGPT, etc.) and have it write the SVG for you. You don't need to know SVG or SMIL syntax — just describe the effect.

**Example prompts:**

> *"Write an SVG animation of a bright white streak that scrolls left to right across a 60-LED strip against a dark blue background. The streak should have soft glowing edges and take about 2 seconds per pass."*

> *"Create an SVG of two colored pulses that launch from opposite ends of a 60-LED strip, collide in the middle with a white flash, then fade out."*

> *"Make a slow-breathing orange glow that pulses between dim and bright every 3 seconds."*

**Tips for good results:**

- Tell the LLM the strip is `width="600" height="60"` (or whatever your LED count is) — the tool will rescale it, but starting at the right width gives the most accurate preview.
- Ask for SMIL animations (`<animateTransform>` or `<animate>`) — these are what the tool's frame extractor uses.
- If the animation loops, ask the LLM to make sure the gradient or pattern is **tileable** (starts and ends at the same color) so wrapping looks seamless.
- For overlay layers, ask for **no background fill** so that black pixels are transparent when composited over a base layer.
- Paste the SVG output directly into the **Custom SVG** textarea, or into a layer's edit modal in Multi Layer mode.

## Features

- **Single-layer mode** — one animation mapped to the full strip or a slice of it
- **Multi-layer compositor** — blend two or more animations with per-layer opacity and independent speed control
- **White extraction** — optionally split luminance into the W channel for RGBW strips
- **Brightness curve** — apply a master brightness multiplier before export
- **Rescale** — resample an animation to a different LED count without re-authoring the SVG
- **Built-in presets** — Streaks, Scrolling, Breathing, Sparkle effects ready to export

## TwinCAT PLC library

The `TwinCAT Project/` folder contains a structured-text (IEC 61131-3) library targeting TwinCAT 3 / XAR. Key function blocks:

| Block | Purpose |
|---|---|
| `EL2574_ExtendedMode` | Hardware driver — segments the strip buffer and pushes frames to the terminal |
| `FB_LedFileLoader` | Async JSON loader — reads and parses the exported file into a heap-allocated frame buffer |
| `FB_LedPlayer` | Frame sequencer — advances playback at target FPS × Speed, supports reverse |
| `FB_LedBrightness` | Post-process brightness scale on R/G/B (W pass-through) |
| `FB_LedAnimation` | Convenience wrapper: loader + player + brightness in one call |
| `FB_LedLayerBlend` | Alpha-composites two layers — B pixels that are fully black act as transparent |

See `MAIN.TcPOU` and the five `PRG_Example_*` programs for working integration patterns.

## Hardware

- Beckhoff **EK1200** EtherCAT coupler
- Beckhoff **EL2574** 4-channel RGBW LED terminal (extended mode, 60 LEDs per channel in the examples)

## Requirements

- **Tool** — any modern browser (no install, no build)
- **PLC** — TwinCAT 3.1, Build 4026 or later; libraries: `Tc3_JsonXml`, `Tc3_DynamicMemory`, `Tc2_System`, `Tc2_Utilities`


# Disclaimer
This guide is a personal project and not a peer-reviewed publication or sponsored document. It is provided “as is,” without any warranties—express or implied—including, but not limited to, accuracy, completeness, reliability, or suitability for any purpose. The author(s) shall not be held liable for any errors, omissions, delays, or damages arising from the use or display of this information.

All opinions expressed are solely those of the author(s) and do not necessarily represent those of any organization, employer, or other entity. Any assumptions or conclusions presented are subject to revision or rethinking at any time.

Use of this information, code, or scripts provided is at your own risk. Readers are encouraged to independently verify facts. This content does not constitute professional advice, and no client or advisory relationship is formed through its use.

