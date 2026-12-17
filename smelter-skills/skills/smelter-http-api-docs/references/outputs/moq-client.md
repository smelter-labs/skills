# MoQ client

An output type where Smelter connects out to a MoQ (Media over QUIC) relay and **publishes** a broadcast. MoQ is a low-latency transport built on WebTransport / QUIC. Register it before use; see `routes.md` for output management.

Supported codecs:

| Media Type | Supported Codecs |
| :--- | :--- |
| Video | `H.264`, `VP8`, `VP9` |
| Audio | `AAC`, `Opus` |

> **Note:** The relay URL (`endpoint_url`) must use the `https://` scheme.

> ⚠️ **Caution:** The relay's TLS certificate must be trusted by the machine running Smelter. For local development against a relay with a self-signed certificate, set `SMELTER_MOQ_DISABLE_TLS_VERIFICATION=true` (see `deployment.md`). It disables verification for **all** MoQ client inputs and outputs and makes connections vulnerable to man-in-the-middle attacks — never enable it in production.

> ⚠️ **Caution:** At least one of the `video` and `audio` fields has to be defined.

## Usage

```http
POST: /api/output/:output_id/register
Content-Type: application/json

{
  "type": "moq_client",
  "endpoint_url": "https://relay.example.com",
  "broadcast_path": "example",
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
      "inputs": [{ "input_id": "input_1" }]
    }
  }
}
```

## Type

```tsx
type MoqClientOutput = {
  type: "moq_client";
  endpoint_url: string;
  broadcast_path: string;
  container?: "cmaf" | "loc" | "legacy";
  video?: VideoOptions;
  audio?: AudioOptions;
};
```

## Properties

### endpoint_url
The URL of the MoQ relay to connect to. Must use the `https://` scheme.

- **Type**: `string`

---

### broadcast_path
The path the broadcast will be published under on the relay.

- **Type**: `string`

---

### container
Container used to frame encoded media.

- **Type**: `"cmaf" | "loc" | "legacy"`
- **Default value**: `"cmaf"`
- **Supported values**:
  - `cmaf` - Fragmented MP4.
  - `loc` - Low Overhead Container (draft-ietf-moq-loc).
  - `legacy` - Microsecond timestamp prefix followed by the raw codec payload.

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
  | ({ type: "aac"; } & AacEncoderOptions)
  | ({ type: "opus"; } & OpusEncoderOptions);
```

Configuration for the audio encoder. Available `type` values and their option fields:

- `aac` — see `outputs/encoders/aac.md`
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
