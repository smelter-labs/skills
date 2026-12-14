# Smelter — fit, interfaces, and capabilities

Design-level summary of Smelter. For full API details use the `smelter-ts-docs` /
`smelter-http-api-docs` skills. Capabilities below reflect Smelter server **v0.6.0** /
TypeScript SDK **v0.4.0**.

## What Smelter is

A real-time video/audio composition engine by Software Mansion. It takes inputs (streams,
files, cameras), composes them into one or more outputs according to a **scene** (a tree of
layout and media components), mixes audio, and encodes and sends the result. Scenes can be
updated at any moment while running. It works live (synchronized to the wall clock) and
offline (files in → files out, as fast as the hardware allows).

## Strengths

- **GPU-only pipeline with H.264.** With hardware H.264 (`vulkan_h264` decoder/encoder),
  decoded frames never leave GPU memory: decode → compose → encode all happen on the GPU.
- **Easy layouts.** Built-in components (`View`, `Tiles`, `Rescaler`, `Text`, `Image`,
  `InputStream`) cover common layouts — grids, side-by-side, picture-in-picture, lower
  thirds, overlays — with little code, and support animated transitions.
- **Custom effects.** For advanced cases, write your own WGSL shaders (chroma key, color
  grading, custom transitions, generative graphics) and use them as components.
- **Works for low latency and high latency alike.** Fits interactive, low-latency setups
  (WebRTC via WHIP/WHEP, RTP) and also supports protocols where latency is expected to be
  large (HLS, MP4 recording).
- **Web content in the scene.** `WebView` renders a live web page (via embedded Chromium)
  into the video — useful when graphics are designed in HTML/CSS.
- **Side channel.** Decoded frames/audio can be exposed over a Unix socket for external
  processing (e.g. ML), with a Python consumer SDK.

## Choosing an interface

| Interface | Where code runs | Where media is processed | Choose when |
|---|---|---|---|
| TS SDK — `@swmansion/smelter-node` | Node.js backend | Smelter server (spawned locally or remote) | JS/TS backend; scenes as React components; live pipelines, recording, offline rendering. The most complete option. |
| TS SDK — `@swmansion/smelter-web-client` | Browser | Remote Smelter server | A browser UI (e.g. producer/operator panel) drives a server-side composition with React. |
| TS SDK — `@swmansion/smelter-web-wasm` | Browser | Browser (WASM in a Web Worker) | Composition entirely on the client: no server cost, browser inputs (camera, screen, `MediaStream`) and outputs (canvas, `MediaStream`, WHIP). Chrome/Chromium-based browsers only; reduced feature set. |
| HTTP API | Any language | Smelter server | Backend not in JS/TS (Python, Go, Elixir, Rust…), or direct control over JSON scene updates without React. |
| Fishjam compositions | Your backend (Node.js / Python SDK, or REST) | Fishjam-managed Smelter | Already using (or choosing) Fishjam; no Smelter infrastructure to run. See `fishjam.md`. |

## Inputs (server runtimes)

| Input | Notes |
|---|---|
| `mp4` | Local/remote file. H.264 video, AAC audio. |
| `rtmp_server` | Accepts RTMP (OBS, FFmpeg, hardware encoders). H.264 + AAC; VP8/VP9/Opus via E-RTMP. |
| `rtp_stream` | RTP over UDP/TCP. H.264, VP8, VP9; Opus or AAC. |
| `hls` | Pulls an HLS playlist. |
| `whip_server` | Accepts WebRTC via WHIP (browsers, OBS, WebRTC SFUs). H.264, VP8, VP9; Opus. |
| `whep_client` | Pulls WebRTC from a WHEP server. H.264, VP8, VP9; Opus. |
| `decklink` | Blackmagic DeckLink capture card (experimental, HTTP API). |
| `v4l2` | Linux video device (experimental). |

Browser (WASM) inputs: `mp4`, `camera`, `screen_capture`, `stream` (any `MediaStream`),
`whep_client`.

No SRT, RTSP, or MPEG-TS-over-UDP input — bridge those with a gateway (see
`pipeline-components.md`).

## Outputs (server runtimes)

| Output | Video encoders | Audio | Typical use |
|---|---|---|---|
| `mp4` | H.264 | AAC | Recording, offline rendering. |
| `hls` | H.264 | AAC | Viewer delivery (you host the segments, put a CDN in front). |
| `rtmp_client` | H.264 (VP8/VP9 via E-RTMP) | AAC, Opus | YouTube, Twitch, other RTMP ingests. |
| `rtp_stream` | H.264, VP8, VP9 | Opus | Low-latency transport to another system. |
| `whip_client` | H.264, VP8, VP9 | Opus | Push to a WebRTC SFU / WHIP ingest. |
| `whep_server` | H.264, VP8, VP9 | Opus | Serve WebRTC directly to viewers (small audiences; use an SFU/CDN to scale). |

Browser (WASM) outputs: `canvas`, `stream` (`MediaStream`), `whip_client`.

**Encoders:** `ffmpeg_h264` (software), `vulkan_h264` (hardware, needs a Vulkan Video
capable GPU and the `gpu-video` build), `ffmpeg_vp8`, `ffmpeg_vp9` (software), `aac`,
`opus`. **Decoders:** H.264 in hardware (`vulkan_h264`) or software; VP8/VP9 in software.

## Deployment facts that affect design

- Runs as a Docker image or binary on Linux. Without a GPU it runs on CPU (rendering
  emulated, software codecs) — fine for development and light loads; use a GPU for
  production and performance-sensitive work.
- Hardware H.264 needs a GPU with Vulkan Video support.
- `WebView` needs the build with web rendering (embedded Chromium) enabled; it is heavier
  than native components.
- Offline processing (faster than real time) is a server mode, separate from live.
