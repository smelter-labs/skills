# WHEP server

An output type that provides a WHEP server endpoint, allowing a media stream to be broadcast to multiple clients simultaneously.

Smelter exposes the WHEP endpoint on port 9000 under the `/whep/:output_id` route. A different port can be configured with the `SMELTER_WHIP_WHEP_SERVER_PORT` environment variable. To connect a new output, register it first (see `routes.md`), then establish the WHEP connection. The register response contains the output's route in the `endpoint_route` field, e.g. `/whep/output_1`.

> **Note:** This output complies with the WHEP specification described in draft-ietf-wish-whep-02.

## Usage

```http
POST: /api/output/:output_id/register
Content-Type: application/json

{
  "type": "whep_server",
  "video": {
    "resolution": { "width": 1280, "height": 720 },
    "encoder": { "type": "ffmpeg_h264" },
    "initial": {
      "root": { "type": "view" }
    }
  },
  "audio": {
    "encoder": { "type": "opus" },
    "channels": "stereo",
    "initial": {
      "inputs": [{ "input_id": "input_1", "volume": 1 }]
    }
  }
}
```

## Type

```tsx
type WhepServer = {
  type: "whep_server";
  bearer_token?: string;
  video?: VideoOptions;
  audio?: AudioOptions;
};
```

## Properties

### bearer_token
Authentication token. If not provided, authentication is not required.

- **Type**: `string`

---

### video
Parameters of the video included in the WHEP stream.

- **Type**: `VideoOptions`

---

### audio
Parameters of the audio included in the WHEP stream.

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
- `ffmpeg_vp8` — see `outputs/encoders/ffmpeg-vp8.md`
- `ffmpeg_vp9` — see `outputs/encoders/ffmpeg-vp9.md`
- `vulkan_h264` — see `outputs/encoders/vulkan-h264.md` (requires the `gpu-video` build feature)

> **Note:** With `ffmpeg_h264`, this output uses low-latency encoder settings by default (B-frames off; `tune=zerolatency` on libx264, `realtime=1` on h264_videotoolbox) — see "Low latency streaming" in `outputs/encoders/ffmpeg-h264.md`. `vulkan_h264`, `ffmpeg_vp8` and `ffmpeg_vp9` use the same settings on every output.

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
  | ({ type: "opus"; } & OpusEncoderOptions);
```

Configuration for the audio encoder. Available `type` values and their option fields:

- `opus` — see `outputs/encoders/opus.md`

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
