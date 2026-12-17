# MoQ client output

Smelter connects out to a [MoQ (Media over QUIC)](https://moq.dev/) relay and publishes the composed video and audio as a broadcast. MoQ is a low-latency transport built on WebTransport / QUIC.

**Availability:** Node.js, Browser (Client)

Supported codecs: video `H.264`, `VP8`, `VP9`; audio `AAC`, `Opus`.

Connection requirements:
- The relay URL must use the `https://` scheme.
- The relay's TLS certificate must be trusted by the machine running Smelter. For local development against a relay with a self-signed certificate, set `SMELTER_MOQ_DISABLE_TLS_VERIFICATION=true` on the server — it disables certificate verification for **all** MoQ client inputs and outputs. Never enable it in production (opens the connection to man-in-the-middle attacks).

At least one of `video` / `audio` must be defined.

## Usage

```tsx
import Smelter from "@swmansion/smelter-node";
import { View } from "@swmansion/smelter";

const smelter = new Smelter();
await smelter.init();
await smelter.registerOutput("example", <View />, {
  type: "moq_client",
  endpointUrl: "https://relay.example.com",
  broadcastPath: "example",
  video: {
    encoder: { type: "ffmpeg_h264", ffmpegOptions: { preset: "ultrafast" } },
    resolution: { width: 1920, height: 1080 },
  },
  audio: {
    channels: "stereo",
    encoder: { type: "opus" },
  },
});
```

## Type

```tsx
type RegisterMoqClientOutput = {
  type: "moq_client";
  endpointUrl: string;
  broadcastPath: string;
  container?: "cmaf" | "loc" | "legacy";
  video?: VideoOptions;
  audio?: AudioOptions;
};

type VideoOptions = {
  resolution: { width: number; height: number };
  encoder: VideoEncoderOptions;
  // { type: "ffmpeg_h264" } | { type: "ffmpeg_vp8" } | { type: "ffmpeg_vp9" } | { type: "vulkan_h264" }
};

type AudioOptions = {
  channels?: "mono" | "stereo";
  mixingStrategy?: "sum_clip" | "sum_scale";
  encoder: AudioEncoderOptions; // { type: "aac" } | { type: "opus" }
};
```

## Properties

### endpointUrl
URL of the MoQ relay to connect to. Must use `https://`.
- **Type:** `string`

---

### broadcastPath
Path the broadcast is published under on the relay.
- **Type:** `string`

---

### container
How encoded media is framed on the wire.
- **Type:** `"cmaf" | "loc" | "legacy"`
- **Default:** `"cmaf"`
- `cmaf` — fragmented MP4.
- `loc` — Low Overhead Container (draft-ietf-moq-loc).
- `legacy` — microsecond timestamp prefix followed by the raw codec payload.

---

### video
Video track configuration. See [VideoOptions](#videooptions).
- **Type:** `VideoOptions`

---

### audio
Audio track configuration. See [AudioOptions](#audiooptions).
- **Type:** `AudioOptions`

## VideoOptions

- **resolution** — `{ width: number; height: number }`. Output resolution in pixels.
- **encoder** — `VideoEncoderOptions`. Required. See [Video encoder options](#video-encoder-options).

## AudioOptions

- **channels** — `"mono" | "stereo"`. Default `"stereo"`.
- **mixingStrategy** — `"sum_clip" | "sum_scale"`. Default `"sum_clip"`. `sum_clip`: sum then clip to i16 PCM range. `sum_scale`: sum then scale down to fit i16 PCM range.
- **encoder** — `AudioEncoderOptions`. Required. See [Audio encoder options](#audio-encoder-options).

## Video encoder options

`video.encoder` is one of (see the encoder file for the full option list):

- `{ type: "ffmpeg_h264" }` — software H.264. See `outputs/encoders/ffmpeg-h264.md`.
- `{ type: "ffmpeg_vp8" }` — software VP8. See `outputs/encoders/ffmpeg-vp8.md`.
- `{ type: "ffmpeg_vp9" }` — software VP9. See `outputs/encoders/ffmpeg-vp9.md`.
- `{ type: "vulkan_h264" }` — hardware H.264, requires the `gpu-video` build. See `outputs/encoders/vulkan-h264.md`.

With `ffmpeg_h264`, this output applies low-latency encoder settings by default (B-frames off; `tune: "zerolatency"` on libx264, `realtime: "1"` on h264_videotoolbox) — see "Low latency streaming" in `outputs/encoders/ffmpeg-h264.md`. Vulkan H264, VP8 and VP9 use the same settings on every output.

## Audio encoder options

`audio.encoder` is one of:

- `{ type: "aac" }` — see `outputs/encoders/aac.md`.
- `{ type: "opus" }` — see `outputs/encoders/opus.md`. On MoQ, `forwardErrorCorrection` defaults to `false`.
