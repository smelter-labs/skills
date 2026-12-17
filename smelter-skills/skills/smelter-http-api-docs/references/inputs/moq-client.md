# MoQ client

An input type where Smelter connects out to a MoQ (Media over QUIC) relay and **subscribes** to a broadcast. MoQ is a low-latency transport built on WebTransport / QUIC.

Supported codecs (auto-detected from the MoQ catalog announced by the publisher):

| Media Type | Supported Codecs |
| :--- | :--- |
| **Video** | `H.264`, `VP8`, `VP9` |
| **Audio** | `Opus`, `AAC` |

> **Note:** The relay URL (`endpoint_url`) must use the `https://` scheme.

> ⚠️ **Caution:** The relay's TLS certificate must be trusted by the machine running Smelter. For local development against a relay with a self-signed certificate, set `SMELTER_MOQ_DISABLE_TLS_VERIFICATION=true` (see `deployment.md`). It disables verification for **all** MoQ client inputs and outputs and makes connections vulnerable to man-in-the-middle attacks — never enable it in production.

## Usage

```http
POST: /api/input/example/register
Content-Type: application/json

{
  "type": "moq_client",
  "endpoint_url": "https://relay.example.com",
  "broadcast_path": "example"
}
```

See `routes.md` for more about managing inputs.

## Type

```tsx
type MoqClientInput = {
  type: "moq_client";
  endpoint_url: string;
  broadcast_path: string;
  required?: bool;
  decoder_map?: DecoderMap;
  side_channel?: SideChannel;
  buffer?: InputBuffer;
}
```

## Properties

### endpoint_url
The URL of the MoQ relay to connect to. Must use the `https://` scheme.
- **Type**: `string`

---

### broadcast_path
The path of the broadcast to subscribe to on the relay.
- **Type**: `string`

---

### required
Determines if the input stream is essential for output frame production. If set to true and the stream is delayed, Smelter will postpone output frames until the stream is received.
- **Type**: `bool`
- **Default**: `false`

---

### decoder_map
Assigns which decoder should be used for media encoded with a specific codec. Currently, more than one decoder is supported only for `H264`.
- **Type**: `DecoderMap`

---

### side_channel
Enable side channel publishing for this input. The external consumer reads decoded frames / audio from a Unix socket created under `SMELTER_SIDE_CHANNEL_SOCKET_DIR`. See `side-channel.md`.
- **Type**: `SideChannel`

---

### buffer
Input buffer configuration (latency vs. jitter tolerance). Accepts a number (= `desired_ms`) or an object.
- **Type**: `InputBuffer`
- **Default**: `{ desired_ms: 2000, min_ms: 1000, max_ms: 4000 }`

## DecoderMap
Maps codecs to the provided decoders. Has no effect for codecs other than `H264`.

```tsx
type DecoderMap = {
  h264?: 'ffmpeg_h264' | 'vulkan_h264';
};
```

### h264
H264 decoder configuration.
- **Type**: `'ffmpeg_h264' | 'vulkan_h264'`
- **Default**: If available `vulkan_h264` will be used, otherwise `ffmpeg_h264`
- **Values**:
  - `"ffmpeg_h264"` - Software decoder based on FFmpeg.
  - `"vulkan_h264"` - Hardware-accelerated decoder. Requires GPU that supports Vulkan Video decoding. Requires the `gpu-video` build feature.

## SideChannel
Per-track side channel configuration. See `side-channel.md` for details on how decoded data is exposed and consumed.

```tsx
type SideChannel = {
  video?: bool;
  audio?: bool;
  delay_ms?: f64;
};
```

### video
Publish decoded RGBA video frames for this input on the side channel.
- **Type**: `bool`
- **Default**: `false`

### audio
Publish decoded PCM audio batches for this input on the side channel.
- **Type**: `bool`
- **Default**: `false`

### delay_ms
Side channel delay in milliseconds. Frames are buffered for this duration ahead of when the queue consumes them, so the side-channel subscriber receives them early and has roughly this much time to process before the frame is due.
- **Type**: `f64`
- **Default**: `0`

## InputBuffer
The buffer a live input keeps between the live edge of the stream and playback. A larger buffer adds latency but tolerates more delivery jitter and network stalls.

A plain number is shorthand for `{ desired_ms: <number> }`. Fields you omit are derived from the ones you set and the protocol defaults.

```tsx
type InputBuffer = f64 | {
  desired_ms?: f64;
  min_ms?: f64;
  max_ms?: f64;
};
```

### desired_ms
Buffer the input aims to keep, in milliseconds. At the start it buffers at least this much media before producing the first chunk.
- **Type**: `f64`
- **Default**: `2000`

### min_ms
Lower bound of the stable range. If the buffer drops below it, media is slightly "stretched" so the buffer converges back to `desired_ms`.
- **Type**: `f64`
- **Default**: `1000`

### max_ms
Upper bound of the stable range. If the buffer grows above it, media is slightly "squashed" so the buffer converges back to `desired_ms`.
- **Type**: `f64`
- **Default**: `4000`
