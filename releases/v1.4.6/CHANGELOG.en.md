# v1.4.6 Change Declaration

Release date: 2026-12-22

## Fixes and adjustments

- Hide tower output-device, recording, playback, WAV-download, and audio-chart
  controls when the station has no microphone hardware.
- Use automatic topology detection and remove manual module selection and the
  detect-selected-module action.
- Keep the tower real-time camera entry and automatic tower-network detection.
- Preserve recorded duration and camera FPS metadata in test reports.
- Make chassis, tower, and shell serial-number storage a single editable
  template that is overwritten on save.
- Preserve the existing Test Center language switcher. The English package only
  changes the first-open default to English.
- Keep multilingual report selection, local directory storage, history preview,
  download, and cleanup for tower and shell reports.
- Update the getting-started guide, regression report, and relocation-package
  manifests.

## Packages

- Chinese package: `全平台-v1.4.6-中文.zip`
- Formal package: `全平台-v1.4.6.zip`
- English package: `X-Project-Test-Center-v1.4.6-English.zip`

## Verification scope

- Tower unittest: 339 passed, 11 skipped for the confirmed no-microphone
  hardware baseline.
- Tower frontend Playwright: 5/5 passed.
- Tower static requirements: 5/5 passed.
- Serial-number template checks: 2/2 passed.
- Cross-platform browser workflow: 12/12 passed.
- Formal package: 2,352 files passed CRC, UTF-8 filename, and per-file
  SHA-256 verification.

Automated checks used local loopback services, isolated ports, and sample data.
They do not represent on-site robot FAT acceptance.
