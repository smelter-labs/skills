# HLS output

Streams composed video and audio over HLS. Smelter writes the HLS playlist and segments to disk; serving the files is the user's responsibility.

**Availability:** Node.js, Browser (Client)

## Usage

```tsx
import Smelter from "@swmansion/smelter-node";
import { View } from "@swmansion/smelter";

const smelter = new Smelter();
await smelter.init();
await smelter.registerOutput("example", <View />, {
  type: "hls",
  serverPath: "./output.m3u8",
  video: {
    encoder: { type: "ffmpeg_h264", ffmpegOptions: { preset: "ultrafast" } },
    resolution: { width: 1920, height: 1080 },
  },
  audio: {
    channels: "stereo",
    encoder: { type: "aac" },
  },
});
```

## Type

```tsx
type RegisterHlsOutput = {
  type: "hls";
  serverPath: string;
  maxPlaylistSize?: number;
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
Path to the HLS playlist (`.m3u8`) on the server where Smelter is deployed.
- **Type:** `string`

---

### maxPlaylistSize
Number of segments kept in the playlist; when reached, the oldest segment is removed. If unset, no segments are removed.
- **Type:** `number`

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
Raw FFmpeg muxer options (see FFmpeg's formats docs). For codec-specific options use `ffmpegOptions` inside the video encoder config instead. Keys set here can override Smelter's defaults — including `hls_list_size`, which is otherwise derived from `maxPlaylistSize`.
- **Type:** `Record<string, string>`

---

### startAtMs
When this output starts receiving frames/samples, in ms; `0` is the moment of the `start()` call. The output itself (the playlist) is still created at registration — only the start of data is delayed.
- **Type:** `number`

## VideoOptions

- **resolution** — `{ width: number; height: number }`. Output resolution in pixels.
- **encoder** — `VideoEncoderOptions`. Required. See [Video encoder options](#video-encoder-options).

## AudioOptions

- **channels** — `"mono" | "stereo"`. Default `"stereo"`.
- **mixingStrategy** — `"sum_clip" | "sum_scale"`. Default `"sum_clip"`. `sum_clip`: sum then clip to i16 PCM range. `sum_scale`: sum then scale down to fit i16 PCM range.
- **encoder** — `AudioEncoderOptions`. Required. See [Audio encoder options](#audio-encoder-options).

## Video encoder options

`video.encoder` is one of (see the encoder file for the full option list):

- `{ type: "ffmpeg_h264" }` — software H.264, the default. See `outputs/encoders/ffmpeg-h264.md`.
- `{ type: "vulkan_h264" }` — hardware H.264, requires the `gpu-video` build. See `outputs/encoders/vulkan-h264.md`.

## Audio encoder options

`audio.encoder` is one of:

- `{ type: "aac" }` — see `outputs/encoders/aac.md`.
