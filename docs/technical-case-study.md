# HoloMind — technical case study

## Problem and concept
Build a multimodal educational assistant with voice, text, camera context, institutional information and a physical holographic character. The software can function independently of the display.

## Conversation architecture
The project documentation describes a central conversation service coordinating model streaming, camera context and WebSocket events. A voice/CLI route and an asynchronous web route share model-backend behavior. The selected AI provider is tried first, with configured alternatives and local fallbacks. Speech synthesis can operate by clause to reduce the wait for first audio; no measured latency is asserted here.

## Vision and institutional content
OpenCV and YOLOE support camera analysis and open-vocabulary visual references. Institutional information can be maintained through the application. Camera features require appropriate authorization and privacy practices.

## Physical display
The software uses a controller for three holographic fan units. The physical output uses prerecorded MP4/JPG media, not a live 3D rendering engine. Transport delivery is not proof of synchronized visual playback. The September 2, 2026 source review reported software tests and build success but also outstanding hardware calibration and real-device checks; this is historical documentation, not a new verification of the hardware.

## Character pipeline
The Blender documentation describes ten named animation actions, shared animation curves, transparent 1080 × 1080 WebM renders, and verification of loop closure and mesh intersections. The source project excludes the original rig and renders from version control. This showcase includes the documented catalogue and a compressed animated preview of the original 3D Thinking gesture, derived from project footage. The original rig and complete render library remain private.

## Design
HoloMind-WEB uses Montserrat, cream (#F5EFEC), orange (#FF7208), deep orange (#CC5E15), navy (#2E3A70) and ink (#0C0C0C). Rounded surfaces, mesh gradients and state-dependent orb animations define the interface. The included frontend examples and design references come from the original repository; generated explanatory SVGs use system-font fallbacks.

## Evidence boundary
This document summarizes the private project README, September project status, frontend visual references, operator manual and Blender documentation. It does not reproduce implementation source, internal settings, raw data or the third-party fan manufacturer manual. It does not claim newly run tests or independent verification of the physical installation.
