# X Project Test Center v1.4.7

发布日期 / Release date: 2026-12-23

上一验收版 / Previous accepted release: v1.4.6

塔体构建 / Tower build: `2.0.1+2026.12.23-portal.1.4.7`

## 完整包 / Full packages

从 [GitHub Release](https://github.com/fn678/X-Project-Test-Center/releases/tag/v1.4.7) 下载完整 ZIP。仓库源码下载仅包含版本文档与清单，运行工具请下载 Release 中的完整包。

| 版本 / Edition | 文件 / File | 大小 / Bytes | 文件数 / Files |
| --- | --- | --- | --- |
| 中文 | `全平台-v1.4.7-中文.zip` | 894174796 | 2382 |
| English | `X-Project-Test-Center-v1.4.7-English.zip` | 894235924 | 2387 |

中文包 SHA-256：

```text
b5300ebe39828d9da3a9a91afd49accff432e4fb1219cd6a404d4c6440fcf0dc
```

English SHA-256:

```text
3cfce0d41fdc5bacc54ba8a1af0ee064dc397ee832226c9a7df345e623034585
```

英文包默认 English，保留既有中文 / English / Deutsch 切换。两个包共享文件内容一致；英文包额外提供四个英文命名的入口及英文说明。

The English edition defaults to English and retains the existing language selector. Both editions share identical application files; the English edition adds four English-named launchers and an English readme.

GitHub 会改写非 ASCII 资产名，因此远端中文版使用 `X-Project-Test-Center-v1.4.7-Chinese.zip`，配套清单和校验记录使用同一 `Chinese` 前缀。本地正式目录保留原中文文件名；两种名称指向相同文件内容，SHA-256 不变，校验和文件列出两套名称。

GitHub's Chinese-edition assets use the ASCII name `X-Project-Test-Center-v1.4.7-Chinese.zip` and matching sidecars. These are identical to the locally named Chinese files; checksums cover both names.

完整解压后，中文依次运行 `准备环境.cmd`、`检查环境.cmd`、`启动全平台.cmd`；英文对应 `Prepare-Environment.cmd`、`Check-Environment.cmd`、`Start-X-Project-Test-Center.cmd`。新电脑需要安装包含 pip、venv、Tcl/Tk 的 64 位 Python 3.10–3.15。首次依赖安装需要网络或兼容的离线 wheel 集。详细步骤见包内新手手册。

## 变更与验证 / Changes and validation

- [中文变更声明](CHANGELOG.zh-CN.md) / [English changes](CHANGELOG.en.md)
- `manifest.json`、`manifest.en.json`：整包及逐文件 SHA-256。
- `release-verification.json`：347 项塔体 Python（339 通过、8 环境跳过）、13 个塔体前端测试文件、5 项约定、37 项平台集成和 12 项浏览器流程；运行版本与源代码身份核验。
- 两个 ZIP 均完成 CRC、UTF-8 文件名、唯一安全路径、逐文件大小及 SHA-256 校验。

离线验证不代表真实机器人现场验收完成。用户日志、密码、报告缓存和本机虚拟环境不随包交付；模块自带运行时与维护原始镜像保留。

## 上一版重新核验 / Previous-release audit

2026-12-23 发现本地两个 v1.4.6 中文 ZIP 与其历史清单不符，其中塔体 HTML 和应用清单两项也不符。历史仓库记录、ZIP 和清单均保留原样，不能继续把其旧校验声明当成本次重新验证结果。

本次可验证的回退基线是本地 `X-Project-Test-Center-v1.4.6-English.zip`：686959081 字节、2355 个文件，整包及每个文件均通过其配套清单。SHA-256：

```text
13021a9a29bc0d84df64f5c2de99d688964a9e88a7d917ee9714ca0cb7557f1e
```

The previous Chinese archives differ from their historical manifests. They were not overwritten. The locally retained v1.4.6 English archive above passed complete verification and provides the rollback baseline, including its existing Chinese language option.
