# RTP output

Streams composed video and audio from Smelter over RTP.

**Availability:** Node.js, Browser (Client)

## Usage

```tsx
import Smelter from "@swmansion/smelter-node";
import { View } from "@swmansion/smelter";

const smelter = new Smelter();
await smelter.init();
await smelter.registerOutput("example", <View />, {
  type: "rtp_stream",
  port: 8001,
  transportProtocol: "tcp_server",
  video: {
    encoder: { type: "ffmpeg_h264" },
    resolution: { width: 1920, height: 1080 },
  },
});
// You can now connect to TCP port 8001 and receive RTP traffic.
```

## Type

```tsx
type RegisterRtpOutput = {
  type: "rtp_stream";
  port: string | number;
  ip?: string;
  transportProtocol?: "udp" | "tcp_server";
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
  encoder: AudioEncoderOptions; // { type: "opus" }
};
```

## Properties

### port
With `transportProtocol: "udp"` — destination UDP port RTP packets are sent to. With `transportProtocol: "tcp_server"` — local TCP port (or range) Smelter listens on for incoming connections.
- **Type:** `string | number`

---

### transportProtocol
Transport used to send RTP packets.
- **Type:** `"udp" | "tcp_server"`
- **Default:** `"udp"`
- `udp` — UDP. `tcp_server` — TCP with Smelter as the server side.

---

### ip
IP address to send RTP packets to. Only valid when `transportProtocol` is `"udp"`.
- **Type:** `string`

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

## Audio encoder options

`audio.encoder` is one of:

- `{ type: "opus" }` — see `outputs/encoders/opus.md`.
