# v1.4.2 Changelog

Release date: 2026-12-18

## Highlights

- Fixed the shell entry validation used when opening the shell platform independently from the unified portal, preventing valid cross-port navigation from being rejected as HTTP 403.
- The root entry now validates the active local Host and port, and a real entry navigation check runs before an existing shell service is reused.
- When an old service is incompatible, it remains untouched while the current service starts on an available port instead of being incorrectly reused or stopped.
- Hardened four-module startup, shutdown, abnormal-exit cleanup, external-service protection, and port avoidance.
- Updated the migration package to preserve UTF-8 filenames, exclude the local virtual environment, runtime logs, and report caches, and retain the offline runtime and complete delivery manifest.
- Synchronized the trilingual onboarding guide, portal documentation, regression report, and application rollback files.

## Validation

- Shell entry and service reuse: 9 checks passed;
- Full-platform Python integration: 20 checks passed;
- Browser workflows: 12/12 passed with no JavaScript errors;
- Tower baseline: 1,220/1,220 file SHA-256 checks passed;
- Full migration package: UTF-8 filenames, per-file SHA-256 values, archive size, and previous-version rollback data recorded in the manifest.

v1.4.1 is retained as the immediately preceding release. Offline regression used isolated services and sample data and does not replace real-device FAT acceptance.
