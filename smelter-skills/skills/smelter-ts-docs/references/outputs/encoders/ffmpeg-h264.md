# FFmpeg H264

Software H.264 video encoder (FFmpeg). The default video encoder for most outputs. Selected via an output's `video.encoder` as `{ type: "ffmpeg_h264", ... }`.

> There is no `preset` field. Set x264 presets (and any other codec option) through `ffmpegOptions`, e.g. `{ type: "ffmpeg_h264", ffmpegOptions: { preset: "ultrafast" } }`.

## Type

```tsx
type FfmpegH264EncoderOptions = {
  type: "ffmpeg_h264";
  encoderName?: string;
  bitrate?:
    | number
    | {
        averageBitrate: number;
        maxBitrate: number;
      };
  keyframeIntervalMs?: number;
  pixelFormat?: "yuv420p" | "yuv422p" | "yuv444p";
  ffmpegOptions?: Record<string, string>;
};
```

## Properties

### encoderName
Name of the FFmpeg encoder to use, e.g. `"libopenh264"`, `"libx264"`, `"h264_videotoolbox"`. Must be an H.264 encoder available in the FFmpeg installed on the system.

- **Type**: `string`
- **Default**: whichever H.264 encoder FFmpeg picks by default in its build.

---

### bitrate
Desired bitrate of the output stream, in bits per second. If only a number is specified it sets `averageBitrate`, and `maxBitrate` becomes 1.25x that value.

- **Type**: `number | { averageBitrate: number; maxBitrate: number }`
- **Default**: Dependent on the encoder used:
  - **libx264**: Constant quality mode with `crf` equal to 23.
  - **libopenh264**, **h264_videotoolbox**: Calculated based on framerate and resolution. E.g. for 30 FPS in 1080p the `averageBitrate` would be 5000 kb/s and `maxBitrate` 6250 kb/s.
  - **Other encoders**: the encoder's own default.

The object form has two fields:
- **averageBitrate** (`number`): Average bitrate in bits per second. The encoder tries to keep the bitrate around this average, but may temporarily increase it up to `maxBitrate`.
- **maxBitrate** (`number`): Max bitrate in bits per second.

---

### keyframeIntervalMs
Maximal interval between 2 consecutive keyframes, in milliseconds.

- **Type**: `number`
- **Default**: `5000`

---

### pixelFormat
Encoder pixel format.

- **Type**: `"yuv420p" | "yuv422p" | "yuv444p"`
- **Default**: `"yuv420p"`
- **Values**: Dependent on the encoder used:
  - **libx264**: `yuv420p`, `yuv422p`, `yuv444p`
  - **libopenh264**: `yuv420p`
  - **h264_videotoolbox**: `yuv420p`

---

### ffmpegOptions
Raw FFmpeg encoder options, passed directly to the codec. Applied **on top of** Smelter's per-encoder defaults (below) and overrides them.

- **Type**: `Record<string, string>`

Common uses: `preset` (libx264: `ultrafast` … `placebo`, default `fast`), `tune`, `threads`, `bf`, `crf`.

## Encoder defaults

Smelter passes a different set of default options depending on which FFmpeg encoder ends up being used (see `encoderName`). `"..."` values are derived from `bitrate` / `keyframeIntervalMs` / resolution / framerate.

- **libx264**: `preset: "fast"`, `g` (GOP from `keyframeIntervalMs`); `crf: "23"` if `bitrate` is unset, otherwise `b`, `maxrate`, `bufsize` (= average bitrate). On WHIP/WHEP/MoQ outputs also `tune: "zerolatency"`, `bf: "0"`.
- **libopenh264**: `qmin: "4"`, `qmax: "51"` (raised so low bitrates don't drop frames), `threads: "0"` (auto), `b`, `maxrate`, `g`. On WHIP/WHEP/MoQ also `bf: "0"`.
- **h264_videotoolbox** (macOS only): `qmin: "4"`, `qmax: "51"`, `b`, `maxrate`, `g`. On WHIP/WHEP/MoQ also `bf: "0"`, `realtime: "1"`.
- **Other encoders**: `g`; `b` and `maxrate` only if `bitrate` is set. On WHIP/WHEP/MoQ also `bf: "0"`.

Threading (libx264): it uses 1.5× the logical core count, capped (e.g. 34 threads at 1080p). On high-core-count machines consider setting `threads` in `ffmpegOptions` — fewer threads mean less CPU contention and memory, and (unless `thread_type: "slice"`) lower latency, since each frame-thread adds roughly one frame of delay.

> ⚠️ **libx264 is GPL.** If the FFmpeg build Smelter uses was compiled with libx264, using it means complying with the GPL in addition to Smelter's own license. Pick `encoderName: "libopenh264"` (or a hardware encoder) to avoid it.

## Low latency streaming

WHIP, WHEP and MoQ outputs enable low-latency settings by default (listed above): B-frames off (`bf: "0"`), plus `tune: "zerolatency"` on libx264 (no lookahead/internal buffering, every frame emitted as soon as encoded, at some compression cost) or `realtime: "1"` on h264_videotoolbox (a hint, not a guarantee).

Other outputs (MP4, HLS, RTMP, RTP) don't — enable them via `ffmpegOptions` if needed. For libx264 you can apply only part of `zerolatency`:
- `bf: "0"` — disable B-frames.
- `"rc-lookahead": "0"` — disable lookahead (otherwise ~30 frames of latency with `preset: "fast"`).
- `thread_type: "slice"` — parallelize within a frame instead of across frames (frame threading delays output ~1 frame per thread).

```tsx
encoder: {
  type: "ffmpeg_h264",
  ffmpegOptions: { preset: "veryfast", bf: "0", "rc-lookahead": "0", thread_type: "slice" },
}
```
