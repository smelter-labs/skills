# HLS

An output type that streams video and audio from Smelter over HLS. Register it before use; see `routes.md` for output management.

## Usage

```http
POST: /api/output/:output_id/register
Content-Type: application/json

{
  "type": "hls",
  "path": "./output.m3u8",
  "video": {
    "resolution": { "width": 1280, "height": 720 },
    "encoder": { "type": "ffmpeg_h264" },
    "initial": {
      "root": { "type": "view" }
    }
  },
  "audio": {
    "encoder": { "type": "aac" },
    "channels": "stereo",
    "initial": {
      "inputs": [{ "input_id": "input_1", "volume": 1 }]
    }
  }
}
```

## Type

```tsx
type HlsOutput = {
  type: "hls";
  path: string;
  max_playlist_size?: number;
  video?: VideoOptions;
  audio?: AudioOptions;
  ffmpeg_options?: Map<string, string>;
  start_at_ms?: number;
};
```

## Properties

### path
Path to the output HLS playlist file.

- **Type**: `string`

---

### max_playlist_size
Number of segments kept in the playlist. When the limit is reached the oldest segment is removed. If not specified, no segments will be removed.

- **Type**: `number`

---

### video
Video track configuration.

- **Type**: `VideoOptions`

---

### audio
Audio track configuration.

- **Type**: `AudioOptions`

---

### ffmpeg_options
Raw FFmpeg muxer options (see the FFmpeg formats docs). For codec-specific options see `ffmpeg_options` in the encoder option types. Keys set here may override Smelter's defaults, including `hls_list_size`, which is derived from `max_playlist_size`.

- **Type**: `Map<string, string>`

---

### start_at_ms
Time in milliseconds when this output should start producing data. Value `0` represents the time of the start request — same semantics as `schedule_time_ms` (see `routes.md`). The output itself is always created when the register request is handled (e.g. the playlist is created); only the moment it starts receiving frames/samples is delayed.

- **Type**: `number`

## VideoOptions

```tsx
type VideoOptions = {
  resolution: {
    width: u32;
    height: u32;
  };
  encoder: VideoEncoderOptions;
  initial: { root: Component; };
};
```

### resolution
Output resolution in pixels.

- **Type**: `{ width: u32; height: u32; }`

---

### encoder
Video encoder options.

- **Type**: `VideoEncoderOptions`

---

### initial
Root of a component tree/scene that should be rendered for the output. Use the `update_output` request (see `routes.md`) to update this value after registration.

- **Type**: `{ root: Component; }`

## VideoEncoderOptions

```tsx
type VideoEncoderOptions =
  | ({ type: "ffmpeg_h264"; } & FfmpegH264EncoderOptions)
  | ({ type: "vulkan_h264"; } & VulkanH264EncoderOptions);
```

Configuration for the video encoder, based on the selected codec. Available `type` values and their option fields:

- `ffmpeg_h264` — see `outputs/encoders/ffmpeg-h264.md`
- `vulkan_h264` — see `outputs/encoders/vulkan-h264.md` (requires the `gpu-video` build feature)

## AudioOptions

```tsx
type AudioOptions = {
  mixing_strategy?: "sum_clip" | "sum_scale";
  encoder: AudioEncoderOptions;
  channels?: "mono" | "stereo";
  initial: { inputs: InputAudio[]; };
};
```

### mixing_strategy
Specifies how audio should be mixed.

- **Type**: `"sum_clip" | "sum_scale"`
- **Default value**: `"sum_clip"`
- **Supported values**:
  - `sum_clip` - First, the input samples are summed. If the result exceeds the i16 PCM range, it is clipped.
  - `sum_scale` - First, the input samples are summed. If the result exceeds the i16 PCM range, the summed samples are scaled down by a factor to fit within the range.

---

### encoder
Audio encoder options.

- **Type**: `AudioEncoderOptions`

---

### channels
Channels configuration.

- **Type**: `"mono" | "stereo"`
- **Default value**: `"stereo"`
- **Supported values**:
  - `mono` - Mono audio (single channel).
  - `stereo` - Stereo audio (two channels).

---

### initial
Initial audio mixer configuration for output.

- **Type**: `{ inputs: InputAudio[]; }`

## AudioEncoderOptions

```tsx
type AudioEncoderOptions =
  | ({ type: "aac"; } & AacEncoderOptions);
```

Configuration for the audio encoder. Available `type` values and their option fields:

- `aac` — see `outputs/encoders/aac.md`

## InputAudio

```tsx
type InputAudio = {
  input_id: string;
  volume?: f32;
};
```

### input_id
ID of an input. It identifies a stream registered using a register-input request (see `routes.md`).

- **Type**: `string`

---

### volume
Input volume in range `[0, 2]`.

- **Type**: `f32`
- **Default value**: `1.0`
- **Supported values**: `[0, 2]`
