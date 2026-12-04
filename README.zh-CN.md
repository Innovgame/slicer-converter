<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-mark-dark.svg" />
    <img alt="slicer-converter 标志" src="docs/images/logo-mark-light.svg" width="96" height="96" />
  </picture>
</p>

<h1 align="center">slicer-converter</h1>
<h3 align="center">
  转换 MSLA 和 DLP 打印机的树脂切片文件。<br />
  在浏览器预览图层、导出文件，或用命令行自动化转换。
</h3>

<p align="center">
  <a href="README.md">English</a>
  ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/slicer-converter"><img alt="npm" src="https://img.shields.io/npm/v/slicer-converter?color=CB3837&label=npm"></a>
  <a href="https://github.com/Innovgame/slicer-converter/releases"><img alt="version" src="https://img.shields.io/github/v/release/Innovgame/slicer-converter?color=0368FF&label=version"></a>
  <a href="https://github.com/Innovgame/slicer-converter/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Innovgame/slicer-converter/ci.yml?branch=master&label=ci"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/github/license/Innovgame/slicer-converter?color=FF2B6E"></a>
</p>

<a href="https://innovgame.github.io/slicer-converter/"><img alt="切片转换器中的 GOO 图层预览和模型缩略图" src="docs/images/app-preview-2.png"></a>

```bash
npm install slicer-converter
```

GitHub Packages 的包名为 `@innovgame/slicer-converter`。预编译的命令行程序见 [GitHub Releases](https://github.com/Innovgame/slicer-converter/releases)。

## 目录

1. [为什么用 slicer-converter](#为什么用-slicer-converter)
2. [支持的格式](#支持的格式)
3. [命令行](#命令行)
4. [浏览器与 Node API](#浏览器与-node-api)
5. [浏览器应用](#浏览器应用)
6. [文档](#文档)
7. [许可](#许可)
8. [参与贡献](#参与贡献)

## 为什么用 slicer-converter

- **一套 Rust 格式注册表。** 命令行和 WebAssembly 共用格式配置，按同一套规则导入和导出。
- **WebAssembly 本地运行。** 在浏览器打开文件、预览图层和转换，无需上传文件或部署后端。
- **从文件字节识别格式。** 转换器检查文件签名、版本和 ZIP 内容。扩展名用作提示。
- **按图层流式转码。** 转换器逐层解码和编码。通过 API 传入 `AbortSignal` 即可取消转换。

Creality CXDLP v1–v3 仅支持导入。Intel macOS 需从源码构建命令行程序。

slicer-converter 是受 [UVtools](https://github.com/sn4k3/UVtools) 启发的独立项目。

## 支持的格式

用 `slicer-converter --help` 查看完整的扩展名列表。初始化 WebAssembly 后，可调用 `getSupportedFormats()` 查看各格式配置和支持的操作。

| 家族                             | 扩展名                                        | 导入 | 导出   |
| -------------------------------- | --------------------------------------------- | ---- | ------ |
| Chitubox CTB                     | `.ctb`                                        | 支持 | 支持   |
| Chitubox CBDDLP                  | `.cbddlp` `.cbddlp-v1`                        | 支持 | 支持   |
| Anycubic Photon（兼容 Chitubox） | `.photon`                                     | 支持 | 支持   |
| Chitubox PHZ                     | `.phz`                                        | 支持 | 支持   |
| Voxelab FDG                      | `.fdg`                                        | 支持 | 支持   |
| Anycubic PhotonS                 | `.photons`                                    | 支持 | 支持   |
| Chitubox Zip                     | `.zip`                                        | 支持 | 支持   |
| Elegoo GOO                       | `.goo`                                        | 支持 | 支持   |
| Phrozen PRZ                      | `.prz`                                        | 支持 | 支持   |
| Prusa SL1 / SL1S                 | `.sl1` `.sl1s`                                | 支持 | 支持   |
| Anycubic Photon Workshop         | 见下方列表                                    | 支持 | 支持   |
| Anycubic Zip                     | `.pm4u` `.pm7` `.pm7m` `.pwsz` `.pp1` `.pp1m` | 支持 | 支持   |
| Voxeldance VDT                   | `.vdt`                                        | 支持 | 支持   |
| Creality CXDLPv4                 | `.cxdlpv4`                                    | 支持 | 支持   |
| Creality CXDLP v1 / v2 / v3      | `.cxdlp` `.v1.cxdlp`                          | 支持 | 仅导入 |

- CTB 支持 v1–v5，包含 GKtwo 配置。加密 v4 和 v5 也支持导入和导出，扩展名为 `.ctb`。可用 `--profile` 或带版本的输出文件名（如 `model.v4.ctb`）选择配置。
- GOO 使用 v3 配置。PRZ 共用 GOO 的容器结构和 RLE 编解码，并保留独立的格式标识。
- SL1 和 VDT 都用 ZIP 存放 PNG 图层。SL1 使用 INI 配置，VDT 使用 JSON 清单。
- Anycubic 二进制布局因机型配置而异。用 `--version` 选择布局版本，例如 `1`、`515`、`516`、`517` 或 `518`。
- Chitubox Zip 通过归档内容识别。`.zip` 扩展名用作提示。

**Anycubic Photon Workshop 扩展名**包括 `.pw0` `.pws` `.pwx` `.dlp` `.pwmo` `.pwms` `.pwma` `.pwmx` `.pmsq` `.pm3` `.pm3m` `.dl2p` `.pmx2` `.pwmb` `.pm3r` `.pm3n` `.pm4n` `.px6s` `.pm5` `.pm5s` `.m5sp`。

## 命令行

下载 `SHA256SUMS` 和对应平台的二进制文件。预编译版本支持 Windows x64、Linux x64（glibc 或 musl）和 macOS Apple Silicon。见 [GitHub Releases](https://github.com/Innovgame/slicer-converter/releases)。

将本地计算的哈希值与 `SHA256SUMS` 中对应的条目比较。

```bash
# Linux x64 (glibc)
sha256sum ./slicer-converter-linux-x86_64

# macOS Apple Silicon
shasum -a 256 ./slicer-converter-macos-aarch64
```

```powershell
Get-FileHash .\slicer-converter-windows-x86_64.exe -Algorithm SHA256
```

### 快速开始

在 Linux 或 macOS 上给下载的文件添加执行权限，再用对应的文件名运行。下方使用 Linux glibc 版本。

```bash
chmod +x ./slicer-converter-linux-x86_64
./slicer-converter-linux-x86_64 --input model.goo --output model.ctb
```

```powershell
.\slicer-converter-windows-x86_64.exe --input model.goo --output model.ctb
```

默认由输出文件名选择目标格式。将 `slicer-converter` 加入 `PATH` 后，可在仓库根目录试用[小型 CTB 样本](examples/sample.ctb)。

```bash
slicer-converter --input examples/sample.ctb --output sample.sl1
slicer-converter --input model.goo --output model.ctb --profile ctb-v4
slicer-converter --input model.goo --output model.pwmx --version 1
```

| 参数             | 用途                                        |
| ---------------- | ------------------------------------------- |
| `--profile <id>` | 通过 ID 或别名选择导出配置，例如 `ctb-v4`。 |
| `--version <n>`  | 选择 Anycubic 布局版本。                    |
| `--threads <n>`  | 设置图层转码的工作线程数。                  |
| `--timing`       | 将各阶段耗时写入 stderr。                   |

### 从源码构建

```bash
cargo build --manifest-path rust/Cargo.toml -p slicer-converter-cli --release
```

产物位于 `rust/target/release/`。各平台构建方式见[部署手册](docs/deployment-runbook.md)。

## 浏览器与 Node API

浏览器通过 `fetch` 加载随包的 WASM，Node 从磁盘读取。使用格式和预览函数前，先调用 `initSlicerConverter()`。图层预览返回浏览器的 `ImageBitmap`。

| 函数                       | 用途                                                     |
| -------------------------- | -------------------------------------------------------- |
| `initSlicerConverter`      | 加载随包的 WASM 和格式列表。                             |
| `getSupportedFormats`      | 从 Rust 注册表读取格式配置及各配置支持的操作。           |
| `parseBrowserFileHeader`   | 根据原始字节解析文件头，扩展名用作提示。                 |
| `openSlicerDocumentFile`   | 打开 `File`，供后续读取元数据和图层。                    |
| `decodeSlicerLayerPreview` | 解码已打开文档中的一层预览。                             |
| `convertSlicerFile`        | 转换 `File` 或 `Blob`，输出到 Blob 或调用方提供的 sink。 |
| `convertSlicerFileToBlob`  | 按需初始化 WASM，返回 Blob 和文件名。                    |

浏览器应用需提供模块 Worker 的 URL。见 [Worker 运行时配置](packages/slicer-wasm/README.md#worker-runtime)。

```ts
import { convertSlicerFileToBlob } from "slicer-converter";

async function convertToCtb(file: File, workerUrl: URL, signal: AbortSignal) {
    return convertSlicerFileToBlob({
        file,
        target: "ctb",
        worker: { kind: "auto", count: 1, workerUrl },
        signal
    });
}
```

预览、进度回调和 Worker 示例见[浏览器集成参考](docs/browser-integration-reference.md)。

## 浏览器应用

在电脑或手机上打开切片文件、检查图层并导出为其他格式。[打开浏览器应用](https://innovgame.github.io/slicer-converter/)

<p align="center">
  <img src="docs/images/app-mobile-preview.png" alt="手机端图层预览、文件状态和图层控件" width="240" />
  <img src="docs/images/app-mobile-export.png" alt="手机端导出抽屉，含格式、后缀、版本和文件名" width="240" />
  <img src="docs/images/app-mobile-settings.png" alt="手机端设置中的外观和语言选项" width="240" />
</p>

```bash
pnpm install
pnpm build:wasm
pnpm dev
```

构建包含提交信息时，点击桌面页头或手机设置中的版本徽章，可显示或隐藏构建提交的前 8 位。

## 文档

- [文档索引](docs/README.md)
- [故障排查与常见问题](docs/troubleshooting-faq.md)
- [部署手册](docs/deployment-runbook.md)
- [浏览器集成参考](docs/browser-integration-reference.md)
- [WASM 包及 GitHub Packages 配置](packages/slicer-wasm/README.md)
- [新增格式指南](docs/adding-a-new-format.md)
- [架构图](docs/architecture-diagrams.md)
- [Rust 快速开始](docs/rust-quickstart.md)
- [更新日志](CHANGELOG.md)

## 许可

- slicer-converter 使用 [MIT 许可证](LICENSE)。
- 感谢 Tiago Conceição 和维护公开切片格式实现的贡献者。[UVtools](https://github.com/sn4k3/UVtools)

## 参与贡献

欢迎提交 Issue 和 Pull Request。请阅读[贡献指南](CONTRIBUTING.md)、[安全策略](SECURITY.md)和[行为准则](CODE_OF_CONDUCT.md)。

需要 Rust stable 及 `wasm32-unknown-unknown` 目标、wasm-pack、Node.js 22.13+（22.x）或 24+，以及 pnpm 10.33.0。

```bash
pnpm check
pnpm test
pnpm test:full
```

| 路径                    | 用途                         |
| ----------------------- | ---------------------------- |
| `rust/crates/core/`     | 格式注册表、编解码和图层转码 |
| `rust/crates/wasm/`     | WebAssembly 绑定             |
| `rust/crates/cli/`      | 命令行入口                   |
| `packages/slicer-wasm/` | 浏览器与 Node API            |
| `apps/slicer-app/`      | Vite 与 React 浏览器应用     |

---

slicer-converter © 2026 slicer-converter contributors
