<p align="center"><img src="assets/hero.svg" alt="HoloMind — Tu futuro inicia con nosotros" width="100%"></p>
<p align="center"><strong>AI-powered holographic assistant</strong><br>Powered by UNEV · ITEE · Expotech 2026 · Honduras</p>
<p align="center"><a href="#the-experience">Experience</a> · <a href="#interface-gallery">Interface</a> · <a href="#integrated-manual">Integrated manual</a> · <a href="#character-and-animation">Character</a> · <a href="#architecture">Architecture</a></p>

---

## The experience

HoloMind is an educational multimodal assistant designed around an institutional exhibition experience. It combines AI conversation, speech recognition and synthesis, computer vision, institutional knowledge, and control of a physical holographic fan display.

Rather than presenting AI solely through a chat window, the project connects a conversational interface to a physical character that can respond through prerecorded media clips.

**Third place — Expotech 2026.** The project received UNEV accreditation and funding. HoloMind was developed as a team project; this showcase highlights both the product and my contributions to its engineering.

<p align="center"><img src="assets/interface/landing.png" width="100%" alt="Original HoloMind landing interface with UNEV branding"></p>
<p align="center"><em>Original frontend example from the project repository.</em></p>

## Interface gallery

<table>
<tr><td width="50%"><img src="assets/interface/conversation.png" alt="Original conversation interface"><br><strong>Talk to HoloMind</strong><br>Voice, text, assistant state and camera.</td><td width="50%"><img src="assets/interface/vision.png" alt="Original open vocabulary vision interface"><br><strong>Train vision</strong><br>Visual references and open-vocabulary object terms.</td></tr>
</table>

<details><summary><strong>Explore institutional content and configuration</strong></summary>

<table><tr><td width="50%"><img src="assets/interface/institutional.png" alt="Institutional content design reference"><br><strong>UNEV content</strong> · Manage the information used by the assistant.</td><td width="50%"><img src="assets/interface/settings.png" alt="Settings design reference with empty configuration fields"><br><strong>Configuration</strong> · Model and display settings.</td></tr></table>

These two images are static design references, selected instead of populated configuration screenshots.

</details>

### A conversation in four states

<p align="center"><img src="assets/assistant-states.svg" width="100%" alt="Illustrative animated state cycle from idle to listening, thinking and speaking"></p>

The assistant uses explicit states to coordinate the interface and physical media playback. The display is not a real-time 3D renderer: it plays prepared clips.

## Integrated Manual

The original operator manual is an interactive digital book, with a realistic page curl, pointer interaction, navigation arrows and keyboard controls. Rather than publishing private installation and hardware configuration instructions, this showcase includes selected original pages with the same CSS and PageFlip engine.

**[Open the manual excerpt →](manual/index.html)** (download the showcase and open in a browser; GitHub displays HTML source rather than running it).

<p align="center"><img src="assets/manual-cover.svg" width="100%" alt="Integrated Manual — editorial preview of the original operator manual"></p>
<p align="center"><em>Illustrative cover preview; the interactive excerpt contains the original selected page content and page-turning behavior.</em></p>

The excerpt covers the system overview, main interface, voice/text interaction and presentation mode. The PageFlip library loads from a public CDN, with a readable static fallback if unavailable. No internal commands, credentials or network values are included.

## Character and animation

<table><tr><td width="32%" align="center"><img src="assets/holomind-thinking.webp" width="150" alt="Original HoloMind 3D character performing the Thinking gesture"><br><sub>Think · original 3D character render</sub></td><td><strong>Holo — the character</strong><br><br>The original blue-and-gold character performs a thoughtful gesture and returns to a neutral pose. The preview is a looping, compressed animation derived from the original project footage, not an AI-generated recreation.<br><br>The Blender animation library was designed to give Holo distinct conversational and presentation gestures.</td></tr></table>

<details open><summary><strong>Explore the ten documented character clips</strong></summary>

| Clip | Intended behavior | Loop |
| --- | --- | --- |
| Idle | Breathing and subtle head movement | Yes |
| Idle Funny | Looks around, shimmy and glitch | Yes |
| Wave Hello | Greets the audience | No |
| Talk Loop | Alternating conversational gestures | Yes |
| Think | Thoughtful pose and realization | No |
| Nod Yes | Affirmative head gesture | No |
| Shake No | Negative head gesture | No |
| Present | Open-hand presentation gesture | No |
| Celebrate | Celebratory jump and arm movement | No |
| Confused | Head tilt and shrug | No |

</details>

The animation documentation records ten 1080 × 1080 WebM renders with alpha and a shared animation-curve structure. It also describes loop-closure and collision checks. The original rig and complete render library were stored outside Git. This showcase includes a preview of the Thinking gesture from original project footage; the other nine clips are documented but not reproduced.

## Architecture

<p align="center"><img src="assets/architecture.svg" width="100%" alt="Conceptual architecture from multimodal inputs to conversation orchestration and outputs"></p>

| Layer | Technologies and responsibility |
| --- | --- |
| Application | React, TypeScript, Tauri |
| Orchestration | Python, FastAPI, WebSocket |
| AI | Local Ollama or cloud providers, streaming and fallback |
| Voice | Whisper-family speech recognition, Piper and configurable TTS |
| Vision | OpenCV, YOLOE open-vocabulary recognition |
| Display | Prepared media playback through holographic fan control |

<details><summary><strong>Technical decisions</strong></summary>

- Separate voice/CLI and web routes share the same LLM backend and fallback behavior.
- Camera context is injected into the conversation rather than coupled to a global UI.
- Clause-based speech synthesis can begin while the language model is still streaming.
- A central connection manager coordinates WebSocket events.
- Software tests and physical hardware calibration are distinct forms of validation.

[Read the extended technical case study →](docs/technical-case-study.md)

</details>

## My contribution

**Joshua Isaula — Project lead · Backend and hologram/LLM integration**

Contributed to team coordination, backend development and the communication layer between the AI assistant and holographic display. The interface, character work and exhibition represent a collaborative project rather than individual authorship of every component.

## Repository scope

A public portfolio showcase, not a source-code release. The private application, internal configurations, data, model weights, Blender rig and hardware runbooks are excluded. Exhibition media is not included in this initial version. See [NOTICE](NOTICE.md) for ownership and scope.
