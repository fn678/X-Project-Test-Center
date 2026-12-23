# v1.4.7 Change Declaration

Release date: 2026-12-23. Compared with accepted release v1.4.6.

- Capture the actual channel count reported by the Thor ALSA endpoint without inventing CH3 or CH4. Tower reports retain the complete WAV, measured duration, capture parameters, signal assessment and localization, channel-level, waveform and spectrogram data.
- Reuse and edit one serial-number template. Generating reports preserves the current serial number.
- Preserve SSH camera previews without health telemetry. Distinguish preview availability from device health, display measured FPS, resolution, frame count, data age and serial numbers, and clear stale measurements.
- Keep ten desktop camera status cards in two rows of five and five desktop power channels on one row. Improve mobile tables, toolbars, focus, text, touch targets and contrast.
- Treat black, white and flat frames as image failures. Disconnects stop audio polling and disable connection-dependent controls. Fix audio-monitor stop/restart races.
- Automatically collect network data for connected targets, clear stale samples, report progress and allow retries. Retain automatic link detection and ten-packet segments.
- Fix historical HTML downloads, Unicode filenames, duplicate export names, report markup, null summaries and concurrent index writes.
- Synchronize English/German tower text, user guides, v1.4.7 launchers and the tower build. Both complete editions retain the existing language selector.

Validation passed: 347 tower Python cases (339 passed, eight skipped because native Bash/GNU timeout is unavailable on Windows), 13 frontend test files, five requirement checks, 37 platform integration tests and 12 browser workflows. Both archives passed CRC, UTF-8 path and per-file SHA-256 verification. Physical hardware acceptance remains separate.
