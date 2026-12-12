# HollyWeb & VidoMan

HollyWeb is a self-contained, single-file web application for organizing, playing, ripping, editing, and analyzing video files locally in the browser using IndexedDB, HTML5 Canvas, Web Audio, and MediaRecorder—with no external runtime dependencies or cloud backend required.

---

![HollyWeb](https://raw.githubusercontent.com/mdbench/HollyWeb/master/demo.png)

---

## Why HollyWeb?

Hollywood is the heart of the film community, and HollyWeb brings local cinema playback, post-production, and technical inspection straight into modern web browsers.

Modern browsers can deliver rich media workflows with a fraction of the footprint and overhead of native app-store bundles. Running locally in the browser also eliminates network attack surfaces and keeps your library and media files on your own machine.

## Key Features

- **Local Movie Library & Organization**
  - Imports video folders directly into IndexedDB (`MovieLibraryDB`) with automatic frame-capture thumbnails and metadata tracking (`lastAccessed`, `lastModified`, `size`, and custom CSV tags).
  - Supports instant search, tag filtering, and sorting by recently watched, alphabetical (A–Z / Z–A), date modified (newest / oldest), or file size.
  - Includes a right-click context menu to rename titles, edit CSV tags, download videos, or delete entries from the library.
  - Persists light and dark themes via `localStorage` (`hollyweb_theme_v1`).
- **Immersive Fullscreen Player**
  - Auto-hiding HUD and cursor during playback with a central play/pause trigger, transport controls (play/pause, stop, ±10s seek), clickable scrub bar, time display, fullscreen toggle, HD/SD quality indicator toggle, and `.vtt` / `.srt` subtitle loading.
- **HollyWeb Ripper**
  - **Soundtrack Ripper:** Preview and slice any start-to-finish range with optional fade-in and fade-out envelopes, encoding the extracted soundtrack as a `.wav` file and saving it to disk (using `showSaveFilePicker` when available, with a standard download fallback).
  - **DVD / Blu-ray Ripper:** Scan mounted disc folders (`VIDEO_TS`, `BDMV/STREAM`) or stream/video files (`.vob`, `.m2ts`, `.mts`, `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.iso`) and rip playable titles into the HollyWeb library (subject to browser access and unencrypted/mounted file availability).
- **HollyWeb Studio & AI Re-Master**
  - Multi-track HTML5 Canvas timeline supporting a primary movie track, video overlay tracks (with scale and X/Y positioning), audio tracks, and web-font title layers (`Segoe UI`, `Arial`, `Georgia`, `Impact`, `Courier New`, and more) with per-track start time, duration, volume, and fade-in/out envelopes.
  - Real-time color grading controls for brightness, contrast, saturation, and presets/LUTs (`Natural`, `AI Cinema Crisp`, `Blockbuster Teal & Gold`, `Classic Noir B&W`, `35mm Warm Film`).
  - **AI Re-Master:** Sends a sampled frame to a configurable AI endpoint (OpenAI, Gemini, Anthropic, OpenRouter, or custom OpenAI-compatible endpoints) using saved `localStorage` credentials (`hollyweb_ai_settings_v1`) to tune grade parameters for your chosen target style, with automatic preset fallback.
  - **Export:** Renders the timeline via `canvas.captureStream(30)` and Web Audio routing into a `.webm` file saved directly to the HollyWeb library, with an option to also save offline to your computer.
- **Analysis with VidoMan**
  - Frame-by-frame visual and PCM audio telemetry across configurable sample counts (6–48 frames): mean luma and IRE level, highlight clip (`>235`) and shadow crush (`<16`) percentages, ITU-T P.910 Spatial Information (SI) and Temporal Information (TI), Laplacian sharpness variance, colorfulness, and shot boundary cut detection.
  - RGB parade/luma histogram and timeline waveform scopes, clickable keyframe strip with shot-cut markers, PCM audio RMS/dBFS/peak/crest factor/ZCR metrics, and copyable or downloadable (`JSON` / `TXT`) reports.

## Due-Outs

- Expand multi-track timeline editing and export format options.
- Refine shot-cut thresholds and telemetry visualization details in VidoMan.

## Want to contribute?
Send me a pull request.
