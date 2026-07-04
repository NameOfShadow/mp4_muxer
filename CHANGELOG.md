# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-07-04

Initial release.

### Added
- `Mp4Writer<W>` — single-pass MP4 muxer for AV1 OBU streams.
- Automatic `co64` fallback when any frame offset exceeds 4 GiB.
- Accurate integer timing: media timescale set to `fps_num`, sample duration
  set to `fps_den`, so rationals like `60000/1001` produce a drift-free
  duration table.
- `Mp4Writer::finish` returns the underlying writer so callers can inspect
  the produced bytes or reuse the sink.
- `Mp4Writer::frames_written()` accessor.
- MIT license, README, changelog, and a smoke-test example (`gen_test`).

### Errors
- `Mp4Writer::new` now returns `Result` and rejects a zero FPS with
  `Error::InvalidFps` instead of panicking.
- `Error::Io` wraps `std::io::Error`; `Error` implements `std::error::Error`.

[Unreleased]: https://github.com/NameOfShadow/mp4_muxer/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/NameOfShadow/mp4_muxer/releases/tag/v0.1.0
