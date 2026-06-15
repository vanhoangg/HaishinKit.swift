# Repository Guidelines

## Project Structure & Module Organization

This repository is a Swift Package organized by streaming protocol:

- `HaishinKit/Sources`: shared capture, codec, mixer, screen, stream, and view APIs.
- `RTMPHaishinKit/Sources`, `SRTHaishinKit/Sources`, and `RTCHaishinKit/Sources`: protocol-specific implementations.
- `MoQTHaishinKit/`: experimental MoQT module.
- Each module keeps XCTest coverage in its adjacent `Tests/` directory.
- `Examples/` contains iOS, macOS, tvOS, and visionOS sample apps. Update `Examples/Preference.swift` for local stream endpoints.
- API documentation lives in module-level `Sources/Docs.docc` catalogs; automation is under `fastlane/` and `.github/workflows/`.

Keep changes within the owning module. Shared media behavior belongs in `HaishinKit`; protocol framing and transport code belongs in the corresponding protocol package.

## Build, Test, and Development Commands

- `swift build`: resolve dependencies and compile all SwiftPM targets.
- `swift test`: run the package test suites from the repository root.
- `swift test --filter RTMPURLTests`: run a focused test class while iterating.
- `swiftlint lint --strict`: enforce the repository's `.swiftlint.yml` rules.
- `bundle install && bundle exec fastlane review`: reproduce the pull-request review workflow, including tests and Danger checks.
- `open Examples/Examples.xcodeproj`: build and manually exercise the platform example apps.

Development currently targets Swift 6 and Xcode 26, while the package also declares Swift 5 language mode compatibility.

## Coding Style & Naming Conventions

Use four-space indentation and standard Swift API Design Guidelines. Name types in `UpperCamelCase`, methods and properties in `lowerCamelCase`, and tests with a descriptive `Tests` suffix, such as `RTPPacketTests.swift`. Prefer one primary type per file and match the filename to that type. Preserve strict-concurrency correctness and explicit `any` existential usage. Run SwiftLint before submitting; the configuration enables rules including sorted imports, modifier ordering, closure spacing, and multiline layout checks.

## Testing Guidelines

Tests use XCTest and mirror source-domain folders where practical (`Tests/RTP`, `Tests/Mixer`, `Tests/TS`). Add focused unit tests for bug fixes and protocol parsing changes. Use deterministic fixtures from `HaishinKit/Tests/Asset` rather than external services. No numeric coverage threshold is enforced, but changed behavior should have regression coverage.

## Commit & Pull Request Guidelines

Recent commits use short, imperative summaries such as `Fix compilation error` or `Add ScreenObjectSnapshot feature.` Dependency updates follow `Bump <package> from <old> to <new>`. Keep commits scoped and include issue or PR numbers when applicable. Pull requests should explain behavior changes, list verification commands, link relevant issues, and include screenshots or recordings for example-app UI changes. Ensure the Fastlane review workflow passes before requesting review.
