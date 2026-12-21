# v1.4.3 Changelog

Release date: 2026-12-21

## Highlights

- Aligned tower and shell report generation with the chassis report delivery workflow.
- Report generation can create any one, two, or all three of Chinese, English, and German outputs in a single operation.
- The report toolbar accepts an absolute local path or a directory selected through the folder picker, and archives reports by device serial number and report ID.
- Historical reports can be previewed, downloaded, and cleaned up. A protected metadata index restores the history list after a platform restart.
- Updated the onboarding guide and the English/German portal manuals with the language, path, history, and migration workflows.
- Retained the v1.4.2 shell-entry compatibility fix, service-reuse checks, and complete rollback manifest.

## Validation

- v1.4.3 full-package SHA-256: `f3dcb95a70cd9425137c5c33e5a7d5df6fc8703b1618fe8a57fff396d1af4acf`;
- 2,346 files in the package, including 1,220 tower-manifest files and 985 shell-manifest files;
- Browser workflows: 12 checks passed;
- Tower report lifecycle: 7/7 passed;
- Shell report-path workflow: 2/2 passed;
- Archive, per-file manifest, UTF-8 filename, and previous-version rollback checks passed.

Offline regression used isolated services or sample data. It does not replace real-device FAT acceptance for robot connections, power-on, motion, recording, display patterns, or flashing.
