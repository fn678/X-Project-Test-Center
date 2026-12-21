# v1.4.4 Change Declaration

Release date: 2026-12-21

## Fixes

- Added separate Chinese and English delivery packages; the English package
  opens the Test Center in English by default.
- Kept the existing Chinese / English / Deutsch selector and synchronization
  across the Test Center, manual, and module pages.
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

The Chinese package is `全平台-v1.4.4-中文.zip`, with 740,422,939 bytes and
SHA-256 `9d7f6e4f61b828766f731a7b07b28f45aa22085e2fedccb2c16654cd2731b9bc`.
The English package is `X-Project-Test-Center-v1.4.4-English.zip`, with
740,480,128 bytes and SHA-256
`5383774dc3d1fb7a34d733429a63192cd54bee1714650955189cf96f308ed09d`.

- Chinese package manifest: 2,347 files; UTF-8 filenames and source hashes
  passed.
- The English package adds the English startup entry and README, defaults to
  English, and retains the existing language switcher.
- Tower manifest: 1,220 files.
- Shell manifest: 985 files.
- Browser workflows: 12/12 passed.
- Chassis service compatibility: 2/2 passed.
- Directory-picker browser assertion: passed.
- Language synchronization: 5/5 passed.
- Both package CRC, file-list, and SHA-256 checks passed.
- The v1.4.3 previous-package relationship is recorded and verified.

Automated checks used isolated services or sample data. They do not represent
on-site robot FAT acceptance.
