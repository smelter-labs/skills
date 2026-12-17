# MP4 output

Records composed video and audio to an MP4 file on the machine where Smelter runs.

**Availability:** Node.js, Browser (Client)

## Usage

```tsx
import Smelter from "@swmansion/smelter-node";
import { View } from "@swmansion/smelter";

const smelter = new Smelter();
await smelter.init();
await smelter.registerOutput("example", <View />, {
  type: "mp4",
  serverPath: "./output.mp4",
  video: {
    encoder: { type: "ffmpeg_h264" },
    resolution: { width: 1920, height: 1080 },
  },
  audio: {
    encoder: { type: "aac" },
  },
});
```

## Type

```tsx
type RegisterMp4Output = {
  type: "mp4";
  serverPath: string;
  video?: VideoOptions;
  audio?: AudioOptions;
  ffmpegOptions?: Record<string, string>;
  startAtMs?: number;
};

type VideoOptions = {
  resolution: { width: number; height: number };
  encoder: VideoEncoderOptions; // { type: "ffmpeg_h264" } | { type: "vulkan_h264" }
};

type AudioOptions = {
  channels?: "mono" | "stereo";
  mixingStrategy?: "sum_clip" | "sum_scale";
  encoder: AudioEncoderOptions; // { type: "aac" }
};
```

## Properties

### serverPath
Path to the MP4 file on the server where Smelter is deployed.
- **Type:** `string`

---

### video
Video track configuration. See [VideoOptions](#videooptions).
- **Type:** `VideoOptions`

---

### audio
Audio track configuration. See [AudioOptions](#audiooptions).
- **Type:** `AudioOptions`

---

### ffmpegOptions
Raw FFmpeg muxer options. For codec-specific options use `ffmpegOptions` inside the video encoder config instead.
- **Type:** `Record<string, string>`

---

### startAtMs
When this output starts receiving frames/samples, in ms; `0` is the moment of the `start()` call. The output itself (the file) is still created at registration — only the start of data is delayed.
- **Type:** `number`

## VideoOptions

- **resolution** — `{ width: number; height: number }`. Output resolution in pixels.
- **encoder** — `VideoEncoderOptions`. Required. See [Video encoder options](#video-encoder-options).

## AudioOptions

- **channels** — `"mono" | "stereo"`. Default `"stereo"`. `mono` = single channel, `stereo` = two channels.
- **mixingStrategy** — `"sum_clip" | "sum_scale"`. Default `"sum_clip"`. `sum_clip`: sum input samples, clip if outside i16 PCM range. `sum_scale`: sum input samples, scale down to fit i16 PCM range if exceeded.
- **encoder** — `AudioEncoderOptions`. Required. See [Audio encoder options](#audio-encoder-options).

## Video encoder options

`video.encoder` is one of (see the encoder file for the full option list):

- `{ type: "ffmpeg_h264" }` — software H.264, the default. See `outputs/encoders/ffmpeg-h264.md`.
- `{ type: "vulkan_h264" }` — hardware H.264, requires the `gpu-video` build. See `outputs/encoders/vulkan-h264.md`.

## Audio encoder options

`audio.encoder` is one of:

- `{ type: "aac" }` — see `outputs/encoders/aac.md`.
