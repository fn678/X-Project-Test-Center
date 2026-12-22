# X Project Test Center v1.4.6

**Status:** Current verified dual-package catalog

- Base version: `v1.4.5`
- Release date: `2026-12-22`
- Chinese package: `全平台-v1.4.6-中文.zip`
- Chinese package size: `740,440,774` bytes
- Chinese package SHA-256: `b727a837e06fbd38646b401fd9e650b64143c2983b237e7975a0a6726b275103`
- Formal package: `全平台-v1.4.6.zip`
- Formal package SHA-256: `b727a837e06fbd38646b401fd9e650b64143c2983b237e7975a0a6726b275103`
- English package: `X-Project-Test-Center-v1.4.6-English.zip`
- English package size: `740,498,067` bytes
- English package SHA-256: `0208bafaf19042dd956b6ef86b4947cee8b771e7657942136c977dd0f871ff3b`

The English package opens the existing Test Center in English by default. Both
packages keep the existing Chinese / English / Deutsch selector and the shared
language synchronization with module pages and manuals.

## Included records

- `CHANGELOG.zh-CN.md` - 中文变更声明
- `CHANGELOG.en.md` - English change declaration
- `manifest.json` - Chinese package file manifest
- `manifest.en.json` - English package file manifest
- `SHA256SUMS.txt` - package and manifest checksums

The v1.4.6 package reflects the current tower hardware baseline. Tower audio
controls are hidden when the station has no microphone, manual topology
selection is removed in favor of automatic detection, the real-time camera
entry remains available, and report duration and camera FPS metadata are
preserved.

The full packages include offline runtimes and large assets. Verify the
published SHA-256 values before extraction and run `准备环境.cmd` followed by
`检查环境.cmd` on a new computer.
