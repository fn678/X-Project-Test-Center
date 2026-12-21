# X Project Test Center v1.4.4

**Status:** Current verified dual-package catalog

- Base version: `v1.4.3`
- Release date: `2026-12-21`
- Chinese package: `全平台-v1.4.4-中文.zip`
- Chinese manifest: `manifest.json`
- Chinese package size: `740,422,939` bytes
- Chinese package SHA-256: `9d7f6e4f61b828766f731a7b07b28f45aa22085e2fedccb2c16654cd2731b9bc`
- English package: `X-Project-Test-Center-v1.4.4-English.zip`
- English manifest: `manifest.en.json`
- English package size: `740,480,128` bytes
- English package SHA-256: `5383774dc3d1fb7a34d733429a63192cd54bee1714650955189cf96f308ed09d`

The Chinese package keeps the existing Chinese startup behavior. The English
package uses an additional ASCII startup entry that opens the existing Test
Center in English by default. Both packages retain the Chinese / English /
Deutsch selector and the existing synchronization with module pages and the
manual. The release also documents the chassis service capability
compatibility fix: the directory picker is enabled by starting a current
service when an older running process does not advertise
`report-directory-picker-v1`.

## Included records

- `CHANGELOG.zh-CN.md` - 中文变更声明
- `CHANGELOG.en.md` - English change declaration
- `manifest.json` - Chinese package file manifest
- `manifest.en.json` - English package file manifest
- `SHA256SUMS.txt` - package and manifest checksums

Each package manifest records the 2,347 selected source files and source
hashes. The English package adds only its ASCII startup entry and README,
records `language_default=en`, and keeps the existing language switcher.
The release audit also passed the chassis service compatibility checks (2/2),
the directory-picker browser assertion, the ZIP CRC checks, and the language
synchronization workflow (5/5).

Before deployment, verify the package SHA-256, extract it to a writable local
directory, and run `准备环境.cmd` followed by `检查环境.cmd`.
