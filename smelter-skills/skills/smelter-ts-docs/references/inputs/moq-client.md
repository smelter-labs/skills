# MoQ client input

Smelter connects out to a [MoQ (Media over QUIC)](https://moq.dev/) relay and subscribes to a broadcast. MoQ is a low-latency transport built on WebTransport / QUIC.

**Availability:** Node.js · Browser (Client)

Supported codecs:
- **Video**: `H.264`, `VP8`, `VP9`
- **Audio**: `Opus`, `AAC`

Codecs are auto-detected from the MoQ catalog announced by the publisher — there is nothing to configure per codec except the H.264 decoder choice.

Connection requirements:
- The relay URL must use the `https://` scheme.
- The relay's TLS certificate must be trusted by the machine running Smelter. For local development against a relay with a self-signed certificate, set `SMELTER_MOQ_DISABLE_TLS_VERIFICATION=true` on the server — it disables certificate verification for **all** MoQ client inputs and outputs. Never enable it in production (opens the connection to man-in-the-middle attacks).

## Usage

```tsx
import Smelter from "@swmansion/smelter-node";

const smelter = new Smelter();
await smelter.init();
await smelter.registerInput("example", {
  type: "moq_client",
  endpointUrl: "https://relay.example.com",
  broadcastPath: "example",
});
```

## Type

```tsx
type RegisterMoqClientInput = {
  type: "moq_client";
  endpointUrl: string;
  broadcastPath: string;
  required?: boolean;
  decoderMap?: DecoderMap;
  sideChannel?: SideChannel;
  buffer?: InputBuffer;
};
```

## Properties

### endpointUrl
URL of the MoQ relay to connect to. Must use `https://`.
- **Type**: `string`

---

### broadcastPath
Path of the broadcast to subscribe to on the relay.
- **Type**: `string`

---

### required
If true and the stream is delayed, Smelter postpones output frames until the stream is received.
- **Type**: `boolean`
- **Default**: `false`

---

### decoderMap
Assigns which decoder to use per codec. Only has an effect for H264.
- **Type**: `DecoderMap` (see below)

---

### sideChannel
Enable side channel publishing for this input. The external consumer reads decoded frames/audio from a Unix socket under `SMELTER_SIDE_CHANNEL_SOCKET_DIR`. See `side-channel.md`.
- **Type**: `SideChannel` (see below)

---

### buffer
Input buffer configuration — trades latency for jitter tolerance.
- **Type**: `InputBuffer` (see below)
- **Default**: `{ desiredMs: 2000, minMs: 1000, maxMs: 4000 }`

## DecoderMap

Maps codecs to decoders. No effect for codecs other than H264.

```tsx
type DecoderMap = {
  h264?: "ffmpeg_h264" | "vulkan_h264";
};
```

### h264
H264 decoder selection.
- **Type**: `"ffmpeg_h264" | "vulkan_h264"`
- **Default**: `vulkan_h264` if available, otherwise `ffmpeg_h264`
- **Values**:
  - `"ffmpeg_h264"` — software decoder based on FFmpeg.
  - `"vulkan_h264"` — hardware-accelerated decoder (requires `gpu-video` feature and a GPU supporting Vulkan Video decoding).

## SideChannel

Per-track side channel configuration. Controls how decoded data is exposed for external consumption.

```tsx
type SideChannel = {
  video?: boolean;
  audio?: boolean;
  delayMs?: number;
};
```

### video
Publish decoded RGBA video frames for this input on the side channel.
- **Type**: `boolean`
- **Default**: `false`

### audio
Publish decoded PCM audio batches for this input on the side channel.
- **Type**: `boolean`
- **Default**: `false`

### delayMs
Side channel delay in ms. Frames are buffered this far ahead of when the queue consumes them, so the subscriber receives them early and has roughly this much time to process before the frame is due.
- **Type**: `number`
- **Default**: `0`

## InputBuffer

How much media a live input keeps between the stream's live edge and playback. Larger = more latency, but more tolerance for delivery jitter and network stalls.

```tsx
type InputBuffer = number | {
  desiredMs?: number;
  minMs?: number;
  maxMs?: number;
};
```

A plain number is shorthand for `{ desiredMs: <number> }`. Fields you omit are derived from the ones you set and the protocol defaults.

### desiredMs
Buffer size the input aims to keep, in ms. At startup it buffers at least this much before producing the first chunk.
- **Type**: `number`
- **Default**: `2000`

### minMs
Lower bound of the stable range. Below it, media is slightly "stretched" so the buffer converges back to `desiredMs`.
- **Type**: `number`
- **Default**: `1000`

### maxMs
Upper bound of the stable range. Above it, media is slightly "squashed" so the buffer converges back to `desiredMs`.
- **Type**: `number`
- **Default**: `4000`
