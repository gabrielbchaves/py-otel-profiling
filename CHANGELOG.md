# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-12-16

### Added

- Bundle an agent skill with the package to guide agents using `otel-profiling`.

### Fixed

- Preserve zero-valued entries in profile mapping and attribute tables so their indexes stay aligned.

## [0.2.1] - 2026-12-03

### Fixed

- Keep asyncio eager task factories recognizable to AnyIO when linking samples to active spans.

## [0.2.0] - 2026-11-24

### Added

- Add a separate-process sampling mode to capture profiles without competing for the application's GIL.
- Link profile samples to active OpenTelemetry spans across threads, asyncio tasks, and thread pools.

## [0.1.0] - 2026-11-24

### Added

- Add continuous in-process CPU profiling with OTLP profile export.
- Add wall-clock profiles to include time spent waiting on I/O, locks, and other blocking operations.

[Unreleased]: https://github.com/gabrielbchaves/py-otel-profiling/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/gabrielbchaves/py-otel-profiling/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/gabrielbchaves/py-otel-profiling/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/gabrielbchaves/py-otel-profiling/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/gabrielbchaves/py-otel-profiling/releases/tag/v0.1.0
