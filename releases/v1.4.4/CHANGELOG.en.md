# v1.4.4 Change Declaration

Release date: 2026-12-21

## Fixes

- Fixed the chassis report page showing a disabled directory picker when the
  unified portal reused an older chassis service.
- Added a capability check before reusing a chassis service. The service must
  provide `report-directory-picker-v1`.
- An older process that lacks the current capability remains running but is no
  longer reused; the portal starts the current service on an available port.
- Added compatibility regressions for rejecting an old service and accepting a
  current service.
- Kept the native Windows directory picker unchanged. The fix is limited to
  service capability and version compatibility.

## Verification Status

The full package is `全平台-v1.4.4.zip`, with 740,406,789 bytes and SHA-256
`4d12c36a0655a7b74fe6418d649857c63ff948c41074470ca0f77c941e546efd`.

- Full package manifest: 2,347 files; UTF-8 filenames and source hashes passed.
- Tower manifest: 1,220 files.
- Shell manifest: 985 files.
- Browser workflows: 12/12 passed.
- Chassis service compatibility: 2/2 passed.
- Directory-picker browser assertion: passed.
- The v1.4.3 previous-package relationship is recorded and verified.

Automated checks used isolated services or sample data. They do not represent
on-site robot FAT acceptance.
