# X Project Test Center v1.4.4

**Status:** Current verified full-package catalog

- Base version: `v1.4.3`
- Release date: `2026-12-21`
- Full package: `全平台-v1.4.4.zip`
- Manifest asset: `全平台-v1.4.4.manifest.json`
- Full package size: `740,406,789` bytes
- Full package SHA-256: `4d12c36a0655a7b74fe6418d649857c63ff948c41074470ca0f77c941e546efd`

This entry documents the chassis service capability compatibility fix. The
directory picker is enabled by starting a current service when an older
running process does not advertise `report-directory-picker-v1`.

## Included records

- `CHANGELOG.zh-CN.md` - 中文变更声明
- `CHANGELOG.en.md` - English change declaration
- `manifest.json` - full package file manifest
- `SHA256SUMS.txt` - package and manifest checksums

The manifest records 2,347 files, UTF-8 filename validation, source hashes,
1,220 tower files, 985 shell files, 12 browser workflows, and the verified
v1.4.3 previous-package relationship. The release audit also passed the
chassis service compatibility checks (2/2) and the directory-picker browser
assertion.

Before deployment, verify the package SHA-256, extract it to a writable local
directory, and run `准备环境.cmd` followed by `检查环境.cmd`.
