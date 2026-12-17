# Smelter — fit, interfaces, and capabilities

Design-level summary of Smelter. For full API details use the `smelter-ts-docs` /
`smelter-http-api-docs` skills. Capabilities below reflect Smelter server **v0.7.0** /
TypeScript SDK **v0.5.0**.

## What Smelter is

A real-time video/audio composition engine by Software Mansion. It takes inputs (streams,
files, cameras), composes them into one or more outputs according to a **scene** (a tree of
layout and media components), mixes audio, and encodes and sends the result. Scenes can be
updated at any moment while running. It works live (synchronized to the wall clock) and
offline (files in → files out, as fast as the hardware allows).

## Strengths

- **Layouts that change while live.** Inputs, outputs, and scenes can be added, removed, or
  updated at any moment without restarting the pipeline. This is the main advantage over
  FFmpeg filter graphs, where the inputs and the layout are fixed up front.
- **Little code for common layouts.** Built-in components (`View`, `Tiles`, `Rescaler`,
  `Text`, `Image`, `InputStream`) cover grids, picture-in-picture, lower thirds, and
  overlays, with animated transitions. Scenes are React components or JSON.
- **Mixed sources kept in sync.** WebRTC, RTMP, RTP, HLS, MoQ, and MP4 inputs can be combined
  in one scene; Smelter handles buffering, timestamps, scaling, and audio resampling.
- **One set of inputs, many outputs.** Each input is decoded once and can be used in any
  number of outputs, each with its own layout, resolution, codec, and protocol (e.g. a 16:9
  stream to YouTube, a vertical version, and an MP4 recording).
- **GPU-only pipeline with H.264.** With `vulkan_h264` decoding and encoding, frames stay in
  GPU memory, which makes it much cheaper per stream than CPU pipelines. Published
  benchmark, AWS `g4dn.xlarge` (Nvidia T4), 1080p30, 4 inputs per output: 24 inputs →
  6 outputs on the GPU vs 4 inputs → 1 output with software H.264 (`ultrafast`). For the
  same layout, the plain FFmpeg setups in that benchmark cost 1.2–3.9x as much per output.
- **Custom effects.** WGSL shaders (chroma key, color grading, custom transitions,
  generative graphics) are used like any other component.
- **Existing web graphics can be reused.** `WebView` renders a web page (embedded Chromium)
  into the video. Use it only when the user already has such a page; build new graphics
  from Smelter components.
- **AI analysis of live media.** The side channel gives a Python process decoded frames and
  audio; with `delay_ms` it gets them early enough for results (boxes, captions) to land on
  the matching frame.
- **Same scene model live, offline, and in the browser**, so a live layout can be reused to
  render files or to compose client-side.

## Weaknesses and limits

Check the design against this list. A limit with a workaround doesn't make Smelter a worse
fit: include the workaround in the design and mention it in the doc. A limit without one
can rule Smelter out for that part of the pipeline.

**Media**

- **No passthrough for unmodified streams.** If an output just shows one input unchanged,
  Smelter still decodes and encodes it, which is wasted work. This isn't a drawback when the
  output is composed or modified, because any tool has to re-encode then.
- **Every output is a separate encode.** Sending the same picture to three RTMP
  destinations encodes it three times. (Viewers of one `whep_server` output share one
  encode.)
  - *Workaround:* send one output to a local relay (e.g. MediaMTX, FFmpeg) that forwards it
    to all destinations without re-encoding.
  - Not supported natively today, but the Smelter team is open to the idea.
- **Codecs: H.264, VP8, VP9, AAC, Opus only.** No HEVC or AV1. Hardware acceleration is
  H.264 only, and the GPU-only pipeline (`vulkan_h264`) isn't available on macOS yet (coming
  soon).
  - *Workaround:* transcode before or after Smelter (e.g. with FFmpeg), at the cost of an
    extra encode.
- **8-bit SDR only.** No HDR or 10-bit video.
- **RTMP, HLS, and MoQ inputs are buffered for seconds by default** (about 2 s, 10 s, and
  2 s), which adds to the end-to-end latency. It also means that data from a separate feed
  (e.g. live scores) can show up before the matching moment in the video.
  - *Workaround:* lower the input's `buffer`, at the cost of tolerating less network jitter,
    or use WebRTC for interactive latency. For data-driven overlays, keep the buffer in a
    narrow range and delay the scene updates to match.
- **One output framerate per instance** (default 30 fps), shared by all outputs.
  - *Workaround:* configure the framerate the design needs; if outputs need different
    framerates, run separate instances.
- **Basic audio.** Per-input volume and mixing to mono or stereo. No EQ, compression, noise
  suppression, echo cancellation, or surround sound.
  - *Workaround:* process audio before it reaches Smelter (browsers already do echo
    cancellation and noise suppression on microphone input).
- **No adaptive bitrate, LL-HLS, or DRM.** The `hls` output is a single rendition.
  - *Workaround:* send one high-quality output to a managed streaming service or packager.

**Extending it**

- **The side channel is read-only and same-machine.** Processed frames can't be returned
  through it. A consumer that is too slow misses some frames, but the composed output is
  not affected.
  - *Intended approach:* the model detects things and updates the scene or shader parameters,
    and Smelter modifies the video. Only a model that generates frames itself has to run
    outside Smelter and send its result in as an input.
- **Pause and seek work only for `mp4` inputs.** Live inputs can't be paused or rewound.
  - *Workaround:* record first, then play the recording as another input.
- **The browser (WASM) runtime is limited:** Chromium-based browsers only, slower than the
  server, few inputs and outputs, and it stops when the user closes the tab.
  - *Workaround:* compose on a server.

## Judging the fit

Ask one question first: **does the video or audio itself have to change** — composed,
modified, or transcoded to another codec, resolution, or bitrate? If the encoded streams
only need to be moved or repackaged, Smelter isn't needed.

If the same result is easy to get on the client, mention that as an alternative, e.g. laying
out call participants with CSS, or drawing a score or captions over the video player. It
saves the server cost, but only works where you control the player: the result isn't part
of the video, so it won't show up in a recording or on YouTube/Twitch.

**Good fit**

- Composed recording or livestream of a call, webinar, or podcast.
- Live overlays and graphics driven by data or an operator.
- Multi-camera or multi-source production with live switching.
- Automated streams that software runs instead of a person, e.g. starting a stream when
  something happens, or an AI agent that switches scenes and controls the graphics.
- Live video modified based on what an AI model detects: the model reads frames or audio
  from the side channel and updates the scene, and Smelter does the actual modification
  (e.g. boxes and labels, blurring a face, zooming in on the speaker, captions).
- Batch rendering of templated videos from several sources.
- Simple compositions too, e.g. a static watermark or two videos side by side. FFmpeg can do
  these, but it costs more per stream when composing on the CPU. Composing on an Nvidia GPU
  (CUDA filters) can match or beat Smelter's performance, but only for what those filters
  support: basic scaling and overlays, no text, rounded corners, transitions, or shaders.
- Several differently composed versions of the same live sources.
- Live transcoding: changing the codec, resolution, or bitrate, or producing several
  variants of one stream.

**Poor fit**

- **Only the protocol or container changes** (e.g. RTMP → HLS without transcoding). Smelter
  always decodes and encodes, which is wasted work here.
  - *Alternative:* FFmpeg, MediaMTX.
- **Trimming, concatenating, or remuxing files**, with no change to the picture. The encoded
  video can be copied as it is.
  - *Alternative:* FFmpeg.
- **A simple layout shown only in your own app** (e.g. a grid of participants in a video
  call). The client already receives the streams and can arrange them with CSS, so composing
  them on a server only adds cost and latency.
  - *Alternative:* client-side layout, with an SFU delivering the streams.
- **A different layout for every viewer.** Works, but it's expensive: one encode per viewer.
  - *Alternative:* client-side layout. Use Smelter when the client can't do it: weak devices,
    limited bandwidth for many streams, or a player you don't control.
- **HEVC/AV1, HDR, or 10-bit output.** Smelter encodes only H.264, VP8, and VP9, in 8-bit SDR.
  - *Alternative:* FFmpeg, GStreamer.
- **Adaptive bitrate or DRM delivery.** The `hls` output is a single rendition without DRM.
  - *Alternative:* a managed streaming service or packager, with Smelter feeding it if the
    stream is composed.
- **A model that generates the video frames itself** (e.g. face swap, generative video). The
  side channel is read-only, so a model can't return frames through it. This doesn't apply
  to models that only detect things and let Smelter modify the video (see good fit above).
  - *Alternative:* run the model outside Smelter. If its result also needs composing, send
    it in as an input; the extra encode is small next to the cost of such a model.
- **Audio-only processing.** Audio support is limited to per-input volume and mixing.
  - *Alternative:* dedicated audio tools.
- **One person running their own stream by hand from a desktop.** Smelter is controlled from
  code and has no ready-made operator app.
  - *Alternative:* OBS. Smelter makes sense once software has to run the stream (see
    automated streams above).
- **In-browser composition that must work in Safari or Firefox.** The WASM runtime supports
  only Chromium-based browsers.
  - *Alternative:* Smelter on a server.

**Partial fit** is common and fine: one path needs composition and the others don't. Route
only the composed path through Smelter (e.g. the SFU serves the call, Smelter only makes
the recording).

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
| `moq_client` | Subscribes to a broadcast on a MoQ relay. H.264, VP8, VP9; Opus or AAC. |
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
| `whep_server` | H.264, VP8, VP9 | Opus | Serve WebRTC directly to viewers. All viewers share one encode; add an SFU when one machine can't serve them all. |
| `moq_client` | H.264, VP8, VP9 | AAC, Opus | Publish to a MoQ relay, which fans it out to viewers. |

**MoQ is new and based on draft protocols.** Smelter only connects out to a relay (it isn't
one itself) and targets **moq-lite**, the variant used by the open-source
[moq.dev](https://moq.dev) relay. Check that the chosen relay and player support it, expect
breaking changes, and have a WebRTC or HLS fallback if the product can't take that risk.

Browser (WASM) outputs: `canvas`, `stream` (`MediaStream`), `whip_client`.

**Encoders:** `ffmpeg_h264` (software by default; `encoder_name` selects another FFmpeg
encoder, e.g. `h264_videotoolbox` for hardware encoding on macOS), `vulkan_h264` (hardware,
needs a Vulkan Video capable GPU and the `gpu-video` build), `ffmpeg_vp8`, `ffmpeg_vp9`
(software), `aac`, `opus`. **Decoders:** H.264 in hardware (`vulkan_h264`) or software;
VP8/VP9 in software.

## Deployment facts that affect design

- **Run one Smelter instance per room / session / event.** All inputs of an instance share
  one queue, so unrelated inputs can affect each other (e.g. a delayed `required` input
  holds back every output). Use multiple outputs of one instance for different versions of
  the same session, not for unrelated sessions. Starting, stopping, and placing instances
  across machines is the application's job; several instances can share a machine and GPU.
- **Don't expose the Smelter API publicly.** Keep it on a private network, with your backend
  in front of it. With `smelter-web-client` the browser calls the API directly, so put an
  authenticating proxy in between and isolate the instance from the rest of the
  infrastructure.
- **The application owns the state and handles reconnects.** Some inputs and outputs recover
  from a dropped connection on their own (e.g. `rtmp_server` and `whip_server` accept the
  sender again, and the `moq_client` input reconnects to the relay); for others (e.g.
  `whep_client` and the `moq_client` output), the application registers them again. The same
  goes for a restarted instance: it starts empty, so keep the desired inputs, outputs, and
  scene in the application.
- Runs on Linux (Docker image or binary) and macOS (binary, Apple Silicon only). Without a
  GPU it runs on CPU (rendering emulated, software codecs) — fine for development and light
  loads; use a GPU for production and performance-sensitive work.
- `vulkan_h264` needs a GPU with Vulkan Video support, so it isn't available on macOS yet
  (coming soon) — use Linux for production.
- **Prefer Smelter components over `WebView`**, also when the design comes as HTML/CSS:
  recreate it as a scene. `WebView` is for reusing a web page the user already has and
  doesn't want to rebuild. It is much heavier and needs the build with web rendering
  (embedded Chromium).
- Offline processing (faster than real time) is a server mode, separate from live.
