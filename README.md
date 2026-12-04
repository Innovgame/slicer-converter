<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-mark-dark.svg" />
    <img alt="slicer-converter logo" src="docs/images/logo-mark-light.svg" width="96" height="96" />
  </picture>
</p>

<h1 align="center">slicer-converter</h1>
<h3 align="center">
  Convert resin slicer files for MSLA and DLP printers.<br />
  Preview and export in the browser, or automate conversions from the CLI.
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

<a href="https://innovgame.github.io/slicer-converter/"><img alt="Slicer File Converter showing a GOO layer and its model thumbnail" src="docs/images/app-preview-2.png"></a>

```bash
npm install slicer-converter
```

GitHub Packages uses `@innovgame/slicer-converter`. Prebuilt CLI binaries are available on [GitHub Releases](https://github.com/Innovgame/slicer-converter/releases).

## Table of Contents

1. [Why slicer-converter?](#why-slicer-converter)
2. [Supported formats](#supported-formats)
3. [CLI](#cli)
4. [Browser and Node API](#browser-and-node-api)
5. [Web App](#web-app)
6. [Documentation](#documentation)
7. [License](#license)
8. [Contribute](#contribute)

## Why slicer-converter?

- **One Rust format registry.** The CLI and WebAssembly share the profiles that define which formats they can read and write.
- **Local WebAssembly.** Open files, preview layers, and convert in the browser without a backend or file uploads.
- **Byte-level format detection.** The converter checks file signatures, versions, and ZIP contents. The extension serves as a hint.
- **Streaming layer transcoding.** The converter decodes and encodes layers incrementally. Pass an `AbortSignal` to cancel an API conversion.

Creality CXDLP v1–v3 are import-only. Build the CLI from source on Intel macOS.

slicer-converter is an independent project inspired by [UVtools](https://github.com/sn4k3/UVtools).

## Supported formats

Run `slicer-converter --help` for the full extension list. After initializing WebAssembly, call `getSupportedFormats()` for profiles and capabilities.

| Family                                | Extensions                                    | Import | Export      |
| ------------------------------------- | --------------------------------------------- | ------ | ----------- |
| Chitubox CTB                          | `.ctb`                                        | Yes    | Yes         |
| Chitubox CBDDLP                       | `.cbddlp` `.cbddlp-v1`                        | Yes    | Yes         |
| Anycubic Photon (Chitubox-compatible) | `.photon`                                     | Yes    | Yes         |
| Chitubox PHZ                          | `.phz`                                        | Yes    | Yes         |
| Voxelab FDG                           | `.fdg`                                        | Yes    | Yes         |
| Anycubic PhotonS                      | `.photons`                                    | Yes    | Yes         |
| Chitubox Zip                          | `.zip`                                        | Yes    | Yes         |
| Elegoo GOO                            | `.goo`                                        | Yes    | Yes         |
| Phrozen PRZ                           | `.prz`                                        | Yes    | Yes         |
| Prusa SL1 / SL1S                      | `.sl1` `.sl1s`                                | Yes    | Yes         |
| Anycubic Photon Workshop              | Listed below                                  | Yes    | Yes         |
| Anycubic Zip                          | `.pm4u` `.pm7` `.pm7m` `.pwsz` `.pp1` `.pp1m` | Yes    | Yes         |
| Voxeldance VDT                        | `.vdt`                                        | Yes    | Yes         |
| Creality CXDLPv4                      | `.cxdlpv4`                                    | Yes    | Yes         |
| Creality CXDLP v1 / v2 / v3           | `.cxdlp` `.v1.cxdlp`                          | Yes    | Import-only |

- CTB supports v1–v5, including GKtwo profiles. Encrypted v4 and v5 also support import and export with `.ctb`. Select a profile with `--profile` or a versioned output name such as `model.v4.ctb`.
- GOO uses the v3 profile. PRZ shares the GOO container and RLE codec and keeps its own format identity.
- SL1 and VDT store PNG layers in ZIP archives. SL1 uses INI configuration and VDT uses a JSON manifest.
- Anycubic binary layouts vary by printer profile. Use `--version` to select a layout such as `1`, `515`, `516`, `517`, or `518`.
- The archive contents identify Chitubox Zip. The `.zip` extension is a hint.

**Anycubic Photon Workshop extensions** include `.pw0` `.pws` `.pwx` `.dlp` `.pwmo` `.pwms` `.pwma` `.pwmx` `.pmsq` `.pm3` `.pm3m` `.dl2p` `.pmx2` `.pwmb` `.pm3r` `.pm3n` `.pm4n` `.px6s` `.pm5` `.pm5s` `.m5sp`.

## CLI

Download `SHA256SUMS` and a binary for Windows x64, Linux x64 (glibc or musl), or macOS Apple Silicon. [GitHub Releases](https://github.com/Innovgame/slicer-converter/releases)

Compare the hash from your platform’s command with the matching entry in `SHA256SUMS`.

```bash
# Linux x64 (glibc)
sha256sum ./slicer-converter-linux-x86_64

# macOS Apple Silicon
shasum -a 256 ./slicer-converter-macos-aarch64
```

```powershell
Get-FileHash .\slicer-converter-windows-x86_64.exe -Algorithm SHA256
```

### Quick start

Mark the binary executable on Linux or macOS and use the file name you downloaded. This example uses the Linux glibc binary.

```bash
chmod +x ./slicer-converter-linux-x86_64
./slicer-converter-linux-x86_64 --input model.goo --output model.ctb
```

```powershell
.\slicer-converter-windows-x86_64.exe --input model.goo --output model.ctb
```

The output file name selects the target by default. With `slicer-converter` on your `PATH`, run the first command from the repository root with the [small CTB fixture](examples/sample.ctb).

```bash
slicer-converter --input examples/sample.ctb --output sample.sl1
slicer-converter --input model.goo --output model.ctb --profile ctb-v4
slicer-converter --input model.goo --output model.pwmx --version 1
```

| Flag             | Use                                                 |
| ---------------- | --------------------------------------------------- |
| `--profile <id>` | Select an export profile or alias such as `ctb-v4`. |
| `--version <n>`  | Select an Anycubic layout version.                  |
| `--threads <n>`  | Set the layer transcoding worker count.             |
| `--timing`       | Print per-stage timings to stderr.                  |

### Build from source

```bash
cargo build --manifest-path rust/Cargo.toml -p slicer-converter-cli --release
```

The binary is under `rust/target/release/`. See the [deployment runbook](docs/deployment-runbook.md) for platform builds.

## Browser and Node API

The browser fetches the bundled WASM. Node reads it from disk. Call `initSlicerConverter()` before using the format and preview helpers. Layer previews return a browser `ImageBitmap`.

| Helper                     | Use                                                                    |
| -------------------------- | ---------------------------------------------------------------------- |
| `initSlicerConverter`      | Load the bundled WASM and its format catalog.                          |
| `getSupportedFormats`      | Read profiles and capabilities from the Rust registry.                 |
| `parseBrowserFileHeader`   | Parse raw file bytes with an extension hint.                           |
| `openSlicerDocumentFile`   | Open a `File` for metadata and layer access.                           |
| `decodeSlicerLayerPreview` | Render one layer from an open document.                                |
| `convertSlicerFile`        | Convert a `File` or `Blob` to a Blob or a caller-provided output sink. |
| `convertSlicerFileToBlob`  | Initialize WASM as needed and return a Blob and file name.             |

Pass the URL of a module worker provided by your browser application. [Worker runtime setup](packages/slicer-wasm/README.md#worker-runtime)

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

See the [browser integration reference](docs/browser-integration-reference.md) for preview, progress, and worker examples.

## Web App

Open a slicer file, inspect its layers, and export to another format on desktop or mobile. [Launch the web app](https://innovgame.github.io/slicer-converter/)

<p align="center">
  <img src="docs/images/app-mobile-preview.png" alt="Mobile layer preview with file status and layer controls" width="240" />
  <img src="docs/images/app-mobile-export.png" alt="Mobile export drawer with format, suffix, version, and file name controls" width="240" />
  <img src="docs/images/app-mobile-settings.png" alt="Mobile settings with theme and language controls" width="240" />
</p>

```bash
pnpm install
pnpm build:wasm
pnpm dev
```

Click the version badge in the desktop header or mobile Settings to show or hide the first eight characters of the build commit when available.

## Documentation

- [Documentation index](docs/README.md)
- [Troubleshooting and FAQ](docs/troubleshooting-faq.md)
- [Deployment runbook](docs/deployment-runbook.md)
- [Browser integration reference](docs/browser-integration-reference.md)
- [WASM package and GitHub Packages setup](packages/slicer-wasm/README.md)
- [Adding a format](docs/adding-a-new-format.md)
- [Architecture diagrams](docs/architecture-diagrams.md)
- [Rust quick start](docs/rust-quickstart.md)
- [Changelog](CHANGELOG.md)

## License

- slicer-converter uses the [MIT license](LICENSE).
- Thanks to Tiago Conceição and the contributors who maintain the public format implementations in [UVtools](https://github.com/sn4k3/UVtools).

## Contribute

Issues and pull requests are welcome. Read the [contributing guide](CONTRIBUTING.md), [security policy](SECURITY.md), and [code of conduct](CODE_OF_CONDUCT.md).

Use stable Rust with the `wasm32-unknown-unknown` target, wasm-pack, Node.js 22.13+ (22.x) or 24+, and pnpm 10.33.0.

```bash
pnpm check
pnpm test
pnpm test:full
```

| Path                    | Role                                           |
| ----------------------- | ---------------------------------------------- |
| `rust/crates/core/`     | Format registry, codecs, and layer transcoding |
| `rust/crates/wasm/`     | WebAssembly bindings                           |
| `rust/crates/cli/`      | CLI                                            |
| `packages/slicer-wasm/` | Browser and Node API                           |
| `apps/slicer-app/`      | Vite and React web app                         |

---

slicer-converter © 2026 slicer-converter contributors
