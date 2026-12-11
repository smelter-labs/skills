# RTMP client

An output type that streams video and audio from Smelter over RTMP. Register it before use; see `routes.md` for output management.

Supported codecs:

| Media Type | Supported Codecs |
| :--- | :--- |
| Video | `H.264`, `VP8`*, `VP9`* |
| Audio | `AAC`, `Opus`* |

\* E-RTMP feature. The destination server needs to support E-RTMP.

The connection is configured with a URL of the form `rtmp[s]://<host>[:<port>]/<app>/<stream_key>`. The port defaults to `1935` for RTMP and `443` for RTMPS.

## Usage

```http
POST: /api/output/:output_id/register
Content-Type: application/json

{
  "type": "rtmp_client",
  "url": "rtmp://example.com/app/stream_key",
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
      "inputs": [{ "input_id": "input_1" }]
    }
  }
}
```

## Type

```tsx
type RtmpClientOutput = {
  type: "rtmp_client";
  url: string;
  video?: VideoOptions;
  audio?: AudioOptions;
};
```

## Properties

### url
RTMP endpoint URL.

- **Type**: `string`

---

### video
Video track configuration.

- **Type**: `VideoOptions`

---

### audio
Audio track configuration.

- **Type**: `AudioOptions`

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
  | ({ type: "ffmpeg_vp8"; } & FfmpegVp8EncoderOptions)
  | ({ type: "ffmpeg_vp9"; } & FfmpegVp9EncoderOptions)
  | ({ type: "vulkan_h264"; } & VulkanH264EncoderOptions);
```

Configuration for the video encoder, based on the selected codec. Available `type` values and their option fields:

- `ffmpeg_h264` — see `outputs/encoders/ffmpeg-h264.md`
- `ffmpeg_vp8` — see `outputs/encoders/ffmpeg-vp8.md` (E-RTMP feature; destination must support E-RTMP)
- `ffmpeg_vp9` — see `outputs/encoders/ffmpeg-vp9.md` (E-RTMP feature; destination must support E-RTMP)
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
  | ({ type: "aac"; } & AacEncoderOptions)
  | ({ type: "opus"; } & OpusEncoderOptions);
```

Configuration for the audio encoder. Available `type` values and their option fields:

- `aac` — see `outputs/encoders/aac.md`
- `opus` — see `outputs/encoders/opus.md` (E-RTMP feature; destination must support E-RTMP)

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
