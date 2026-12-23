# Brickcam

A transparent Windows desktop LEGO-avatar and webcam utility built with Unreal Engine 5.8.2 (C++ and Blueprints)[cite: 3]. Designed to sit over ordinary desktop apps, recordings, and streams with selective interaction, stop-motion temporal pacing, and Live Link facial tracking[cite: 3].

## Highlights
- **Presentation modes:** Circle (Small, Medium, Large) with center-preserving scaling and wheel-tier stepping, plus a FreeStanding minifigure mode (~4.2 cm calibrated height) with separate placement persistence[cite: 3].
- **Desktop overlay & input:** DX11 premultiplied alpha transparency, compositor-gated transitions, pass-through/selective hit-testing, and nonactivating setup/context menus[cite: 3].
- **Facial tracking:** Packaged Live Link ownership (`GR_ARKIT`) supporting Webcam (MetaHuman local solving with heavy smoothing and neutral calibration) and iPhone (Live Link Face)[cite: 3].
- **Rendering & motion:** SMAA High, motion blur off, custom spatial area resolve, adaptive 48/24 FPS framing, 12-sample/sec stop-motion stepping, and authored Jump, HeadPop, and Heart actions[cite: 3].

## Downloads
Grab the packaged `Brickcam_v1.0.zip` archive from the **Releases** tab (extract before running `Brickcam.exe`)[cite: 2, 3].

## Status & Notes
Built for Win64; details above reflect the `2026-09-24` project handoff and may lag behind newer builds[cite: 3].
