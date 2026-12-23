# X-Project-Test-Center

X 项目全平台测试中心，将塔体、外壳、底盘测试，以及相机/电源板维护工具统一到一个 Windows 入口中。

The X Project Test Center unifies tower, shell, chassis, camera, and power-board testing in one Windows entry point.

## 能力概览 | Features

- 独立打开各模块，并保留当前功能页、可安全保存的表单和后台会话状态；
- 在测试中心统一切换中文、English、Deutsch；
- 生成中文、English、Deutsch 测试报告，支持指定本地目录、历史预览、下载和清理；
- 支持离线部署、换机自检和版本清单校验；
- 通过 GitHub Release 资产分发完整换机包，避免把大型二进制文件写入 Git 历史。

## 版本与发布 | Releases

| 版本 | 日期 | 状态 | 版本记录 |
| --- | --- | --- | --- |
| v1.4.7 | 2026-12-23 | 当前版本 | [版本目录](releases/v1.4.7/) · [下载](https://github.com/fn678/X-Project-Test-Center/releases/tag/v1.4.7) |
| v1.4.6 | 2026-12-22 | 上一版记录，回退校验见 v1.4.7 | [版本目录](releases/v1.4.6/) |
| v1.4.5 | 2026-12-22 | 历史记录 | [版本目录](releases/v1.4.5/) |
| v1.4.4 | 2026-12-21 | 历史记录 | [版本目录](releases/v1.4.4/) |
| v1.4.3 | 2026-12-21 | 历史记录 | [版本目录](releases/v1.4.3/) · [GitHub Release](https://github.com/fn678/X-Project-Test-Center/releases/tag/v1.4.3) |
| v1.4.2 | 2026-12-18 | 历史记录 | [版本目录](releases/v1.4.2/) · [GitHub Release](https://github.com/fn678/X-Project-Test-Center/releases/tag/v1.4.2) |
| v1.4.1 | 2026-12-18 | 历史记录 | [版本目录](releases/v1.4.1/) · [GitHub Release](https://github.com/fn678/X-Project-Test-Center/releases/tag/v1.4.1) |

每个版本目录均包含中文和英文变更声明、发布清单及 SHA-256 校验记录。v1.4.7 提供中文和英文完整包，英文包仅将默认语言设为 English，保留中文 / English / Deutsch 切换。完整 ZIP 通过 GitHub Release 下载；Git 仓库保存可审阅的说明、清单和变更记录。v1.4.4–v1.4.6 的历史目录不代表它们已经上传为 GitHub Release。

Each version directory contains Chinese and English change declarations, release manifests, and SHA-256 checksums. Full ZIP packages are distributed as GitHub Release assets; the Git repository keeps reviewable documentation and release metadata.

## 版本目录 | Version Layout

```text
releases/
  README.md
  v1.4.1/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    manifest.en.json
    SHA256SUMS.txt
  v1.4.2/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    portal-manifest.json
    SHA256SUMS.txt
  v1.4.3/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    SHA256SUMS.txt
  v1.4.4/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    SHA256SUMS.txt
  v1.4.5/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    manifest.en.json
    SHA256SUMS.txt
  v1.4.6/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    manifest.en.json
    SHA256SUMS.txt
  v1.4.7/
    README.md
    CHANGELOG.zh-CN.md
    CHANGELOG.en.md
    manifest.json
    manifest.en.json
    release-verification.json
    SHA256SUMS.txt
```

## 说明 | Notes

完整换机包包含离线运行时和大型镜像，体积超过普通 Git 文件限制。发布资产中的 SHA-256 必须与版本目录中的记录一致；下载后可使用 PowerShell `Get-FileHash -Algorithm SHA256 <文件>` 校验。

The full offline packages contain runtimes and large images that exceed normal Git file limits. Verify every downloaded asset against the SHA-256 value in its version directory before deployment.
