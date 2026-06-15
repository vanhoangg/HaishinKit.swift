# HaishinKit Repository Context

## Overview

HaishinKit.swift is a Swift 6 live-streaming library for Apple platforms. It captures, mixes, encodes, publishes, receives, decodes, displays, and records audio/video. Supported package platforms are iOS 15+, tvOS 15+, Mac Catalyst 15+, macOS 12+, and visionOS 1+.

The repository separates shared media processing from transport protocols:

| Module | Responsibility |
| --- | --- |
| `HaishinKit` | Capture, audio/video codecs, mixing, compositing, playback, views, recording, and shared session/stream contracts |
| `RTMPHaishinKit` | RTMP/RTMPS connection, AMF, chunk/message handling, and RTMP streams |
| `SRTHaishinKit` | SRT transport plus MPEG-TS reading/writing |
| `RTCHaishinKit` | WHIP/WHEP-style HTTP signaling, WebRTC peer connections, SDP, RTP, and data channels |
| `MoQTHaishinKit` | Experimental MoQT control messages and object transport; not integrated with the common session API |
| `Examples` | SwiftUI sample applications for iOS, macOS, tvOS, and visionOS, including ReplayKit and UVC examples |

Source and tests are colocated by module under `<Module>/Sources` and `<Module>/Tests`. Public API documentation is stored in each module's `Sources/Docs.docc`.

## Implementation Details

### Common Session API

`StreamSessionBuilderFactory` is the protocol-selection entry point. Applications register `RTMPSessionFactory`, `SRTSessionFactory`, and `HTTPSessionFactory`, then build a session from a URL. The URL scheme selects the implementation:

- `rtmp` or `rtmps` -> `RTMPSession`
- `srt` -> `SRTSession`
- `http` or `https` -> `HTTPSession` for WHIP/WHEP signaling

`StreamSession` owns connection lifecycle, exposes `readyState` as an `AsyncStream`, and provides a protocol-specific stream through the common `StreamConvertible` interface. Publish and playback behavior is selected with `StreamSessionMode`.

RTMP and SRT sessions retry transport-level connection failures with exponential backoff. Protocol or stream-level failures that cannot be corrected by reconnecting are surfaced to the caller. HTTPSession exchanges SDP through HTTP `POST`, stores the server `Location`, and closes through HTTP `DELETE`.

### Media Pipeline

`MediaMixer` is the primary capture and composition actor. It supports:

- `.single`: standard `AVCaptureSession`
- `.multi`: `AVCaptureMultiCamSession`
- `.manual`: externally supplied buffers, such as ReplayKit

Audio and video capture units feed mixer outputs. In passthrough mode, selected source tracks are forwarded directly. In offscreen mode, `Screen` composites video through a display-link-driven render loop. Outputs implement `MediaMixerOutput`; common consumers are protocol streams, preview views, and `StreamRecorder`.

Protocol streams conform to the package-only `_Stream` protocol, which supplies shared `StreamConvertible` behavior through `IncomingStream` and `OutgoingStream`:

- `OutgoingStream` accepts raw media, encodes it, and exposes asynchronous encoded output.
- `IncomingStream` decodes received media, synchronizes video through `MediaLink`, plays audio through `AudioPlayer`, and forwards decoded frames to views.
- `StreamBitRateStrategy` reacts to network monitor events and can adjust codec settings.

`MTHKView` renders frames with Metal/Core Image. `PiPHKView` supports sample-buffer display and Picture in Picture. Both can observe mixer output or decoded stream output. `StreamRecorder` uses `AVAssetWriter` and can record either pipeline stage.

### Concurrency and State

Core mutable components are actors, including sessions, streams, the mixer, codecs, and logging facades. Media delivery primarily uses `AsyncStream`; delegate callbacks that cross nonisolated framework boundaries re-enter actor or main-actor isolation with `Task`. Preserve strict-concurrency correctness, `Sendable` contracts, and explicit existential `any` syntax.

## Dependencies

```mermaid
flowchart LR
    App["Application / Examples"] --> Factory["StreamSessionBuilderFactory"]
    Factory --> RTMP["RTMPHaishinKit"]
    Factory --> SRT["SRTHaishinKit"]
    Factory --> RTC["RTCHaishinKit"]
    App --> Mixer["MediaMixer"]
    Mixer --> Stream["StreamConvertible"]
    Stream --> Transport["Protocol transport"]
    Transport --> Remote["Streaming server or peer"]
    Transport --> Incoming["IncomingStream"]
    Incoming --> View["MTHKView / PiPHKView"]
    Mixer --> Recorder["StreamRecorder"]
    Stream --> Recorder
```

`HaishinKit` depends on Logboard. `SRTHaishinKit` wraps the binary `libsrt` XCFramework, while `RTCHaishinKit` wraps `libdatachannel`. Swift-DocC is a package dependency used for documentation generation. Apple frameworks include AVFoundation, CoreMedia, CoreImage, MetalKit, and platform UI frameworks.

## Visual Flows

```mermaid
sequenceDiagram
    participant App
    participant Mixer as MediaMixer
    participant Stream as Protocol Stream
    participant Session as StreamSession
    participant Server

    App->>Mixer: attach devices and addOutput(stream)
    App->>Session: connect()
    Session->>Server: establish transport and publish
    App->>Mixer: startRunning()
    Mixer->>Stream: raw audio/video buffers
    Stream->>Stream: encode and packetize
    Stream->>Server: send protocol media
```

Playback reverses the media direction: the session receives protocol packets, the stream depacketizes and decodes them, `IncomingStream` synchronizes output, and registered views/audio players render it.

## Development and Validation

- `swift build`: compile SwiftPM products.
- `swift test`: run all root package tests.
- `swift test --filter <TestClass>`: run focused XCTest coverage.
- `swiftlint lint --strict`: apply `.swiftlint.yml`.
- `bundle exec fastlane review`: reproduce CI review automation.
- `open Examples/Examples.xcodeproj`: run manual publish/playback scenarios.

Tests mirror source domains, for example `Tests/Mixer`, `Tests/RTMP`, `Tests/TS`, and `Tests/RTP`. Prefer deterministic unit tests and fixtures under `HaishinKit/Tests/Asset`; use example apps for device capture, network interoperability, Picture in Picture, and visual validation.

## Additional Insights

- Keep shared capture, codec, mixer, and rendering behavior in `HaishinKit`; keep wire-format and transport behavior in its protocol module.
- Track selection uses `UInt8`; `UInt8.max` represents mixed/default output in several pipeline components.
- Capture and rendering lifecycles are separate. `MediaMixer.startRunning()` manages both, while `startCapturing()` is available for explicit capture control.
- Network URLs, credentials, camera/microphone permissions, and `AVAudioSession` setup belong to the integrating application, not the package.
- MoQT currently exposes `MoQTConnection` directly and does not implement `StreamSession` or `StreamConvertible`.
- `MoQTHaishinKit` is packaged as a library target, but it remains separate from the common `StreamSession` and media-mixer pipeline.
- Several framework callback bridges use `nonisolated(unsafe)` continuations. Changes there require focused lifecycle and race-condition review.

## Metadata

- Captured: 2026-06-15
- Scope: entire repository, architecture depth 3
- Method: package manifest, module structure, public API scan, core session/stream/mixer implementations, examples, tests, CI, and lint configuration
- Primary files reviewed: `Package.swift`, `README.md`, `HaishinKit/Sources/{Session,Stream,Mixer,Network,View}`, protocol session/stream implementations, `Examples`, `.github/workflows`, `fastlane/Fastfile`, and `.swiftlint.yml`
- Documentation file changed: `docs/ai/context.md`

## Next Steps

Read this file first for repository orientation. For focused work, inspect the owning module's `Sources/Docs.docc`, adjacent tests, and the matching example view model. Update this context when module boundaries, the common session API, supported transports, package products, or minimum platform requirements change.
