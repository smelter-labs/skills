# FFmpeg H264

Software H.264 video encoder (FFmpeg). The default video encoder for most outputs. Referenced from an output's `VideoEncoderOptions` via `{ "type": "ffmpeg_h264", ... }`.

> **Note:** There is no `preset` field. To change the x264 preset (default `fast`), pass it through `ffmpeg_options`: `{ "type": "ffmpeg_h264", "ffmpeg_options": { "preset": "ultrafast" } }`.

## Type

```tsx
type FfmpegH264EncoderOptions = {
  type: "ffmpeg_h264";
  encoder_name?: string;
  bitrate?:
    | number
    | {
      average_bitrate: number;
      max_bitrate: number;
    };
  keyframe_interval_ms?: number;
  pixel_format?: "yuv420p" | "yuv422p" | "yuv444p";
  ffmpeg_options?: Record<string, string>;
};
```

## Properties

### encoder_name
Name of the FFmpeg encoder to use, e.g. `"libopenh264"`. Must be an H.264 encoder available in the FFmpeg installed on the system. See "Encoder selection" below for how the choice changes Smelter's defaults.

- **Type**: `string`
- **Default value**: The H.264 encoder that FFmpeg selects by default.

---

### bitrate
Desired bitrate of the output stream, in bits per second. If only a number is specified then it defines the `average_bitrate`, and `max_bitrate` is set to 1.25x this value.

- **Type**: `number | { average_bitrate: number; max_bitrate: number; }`
- **Default value**: Dependent on the encoder used:
  - **libx264**: Constant quality mode with the `crf` equal to 23.
  - **libopenh264**, **h264_videotoolbox**: Calculated based on framerate and resolution. E.g. for 30 FPS in 1080p the `average_bitrate` would be 5000 kb/s and `max_bitrate` 6250 kb/s.
  - **Other encoders**: Default of the encoder.

The object form has two fields:
- **average_bitrate** (`number`): Average bitrate measured in bits per second. The encoder will try to keep the bitrate around the provided average, but may temporarily increase it to the max bitrate.
- **max_bitrate** (`number`): Max bitrate measured in bits per second.

---

### keyframe_interval_ms
Maximal interval between 2 consecutive keyframes, in milliseconds.

- **Type**: `number`
- **Default value**: `5000`

---

### pixel_format
Encoder pixel format.

- **Type**: `"yuv420p" | "yuv422p" | "yuv444p"`
- **Default value**: `yuv420p`
- **Supported values**: Dependent on the encoder used:
  - **libx264**: `yuv420p`, `yuv422p`, `yuv444p`
  - **libopenh264**: `yuv420p`
  - **h264_videotoolbox**: `yuv420p`

---

### ffmpeg_options
Raw FFmpeg encoder options (passed directly to the codec; see the FFmpeg codecs docs). Applied **on top of** Smelter's per-encoder defaults below, overriding them key by key.

- **Type**: `Record<string, string>`

## Encoder selection

By default FFmpeg picks whichever H.264 encoder its build provides; `encoder_name` selects a specific one. Smelter passes different default options depending on which encoder ends up being used (`"..."` = derived from `bitrate`/`keyframe_interval_ms`/resolution/framerate). "Low-latency outputs" means WHIP, WHEP and MoQ.

| Encoder | Default `ffmpeg_options` |
|---|---|
| **libx264** | `preset: "fast"`, `g: "..."` (GOP from `keyframe_interval_ms`). Without `bitrate`: `crf: "23"`. With `bitrate`: `b`, `maxrate`, `bufsize` (= average bitrate). Low-latency outputs also: `tune: "zerolatency"`, `bf: "0"`. |
| **libopenh264** | `qmin: "4"`, `qmax: "51"` (raised so low bitrates don't drop frames), `threads: "0"` (auto), `b`, `maxrate` (from `bitrate` or calculated), `g`. Low-latency outputs also: `bf: "0"`. |
| **h264_videotoolbox** (macOS only) | `qmin: "4"`, `qmax: "51"`, `b`, `maxrate` (from `bitrate` or calculated), `g`. Low-latency outputs also: `bf: "0"`, `realtime: "1"`. |
| **Other encoders** | `g`; with `bitrate`: `b`, `maxrate`. Low-latency outputs also: `bf: "0"`. |

**libx264 threads:** libx264 uses 1.5× as many threads as logical CPU cores, up to a limit (e.g. 34 for 1080p). On high-core-count machines consider setting `"threads"` in `ffmpeg_options` — fewer threads mean less CPU contention and memory, and (unless `"thread_type": "slice"` is set) lower latency, since each frame-parallel thread adds roughly one frame of delay.

> ⚠️ **Caution:** libx264 is licensed under the GPL. If the FFmpeg build in use was compiled with libx264, using Smelter with it means complying with the GPL in addition to Smelter's own license.

## Low latency streaming

WHIP, WHEP and MoQ outputs apply low-latency settings by default: B-frames off (`"bf": "0"`), plus:
- **libx264**: `"tune": "zerolatency"` — also disables frame lookahead and other internal buffering, so each frame is emitted as soon as it's encoded. Costs some compression efficiency.
- **h264_videotoolbox**: `"realtime": "1"` — a hint (not a guarantee) to encode in real time.

Other outputs (MP4, HLS, RTP, RTMP) don't apply these, but you can opt in via `ffmpeg_options`. For a lighter-weight alternative to full `zerolatency` on libx264, set only the parts you need:
- `"bf": "0"` — disable B-frames.
- `"rc-lookahead": "0"` — disable frame lookahead (otherwise ~30 frames of latency with `preset: "fast"`).
- `"thread_type": "slice"` — parallelize within a frame instead of across frames (frame threading delays output by ~1 frame per thread).

```json
{ "type": "ffmpeg_h264", "ffmpeg_options": { "bf": "0", "rc-lookahead": "0", "thread_type": "slice" } }
```
