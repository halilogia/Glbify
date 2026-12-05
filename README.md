# Glbify

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-success?logo=github)](https://halilogia.github.io/Glbify/)
[![Version](https://img.shields.io/badge/version-3.2.0-blue.svg)](package.json)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Three.js](https://img.shields.io/badge/Three.js-r186-black?logo=three.js)](package.json)
[![Vite](https://img.shields.io/badge/Vite-8-purple?logo=vite&logoColor=white)](package.json)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?logo=tailwindcss&logoColor=white)](package.json)
[![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-22c55e)](package.json)

**A browser-based 3D model converter, optimizer, and viewer—with an accompanying CLI (`@glbify/cli`) and Electron desktop shell.** Convert, inspect, preview, and compress `FBX`, `GLB/GLTF`, `OBJ`, `STL`, `PLY`, `3MF`, and `USD/USDZ` assets locally with zero third-party CDN dependencies.

<img src="screenshots/preview.png" alt="Glbify 3D Model Converter & Viewer" width="820" />

---

## ✨ Features

### Format Conversion Matrix

| Input | Output | Notes |
| --- | --- | --- |
| **FBX** | GLB, USDZ, STL, OBJ | Preserves embedded textures & materials |
| **GLB / GLTF** | GLB, USDZ, STL, OBJ | Supports DRACO, KTX2/Basis, and Meshopt |
| **OBJ** | GLB, USDZ, STL, OBJ | Drop `.obj` + `.mtl` + texture files together |
| **STL** | GLB, USDZ, STL, OBJ | Binary & ASCII |
| **PLY** | GLB, USDZ, STL, OBJ | ASCII & binary little-endian |
| **3MF** | GLB, USDZ, STL, OBJ | 3D printing formats |
| **USD / USDZ** | GLB, USDZ, STL, OBJ | Apple AR Quick Look compatible export |

> **Note:** External `.gltf` sidecar files (`.bin`, textures) cannot be resolved by the browser file picker—single-file `.glb` is recommended.

### Compression, Optimization & Editing

- **Geometry Compression**: DRACO (`KHR_draco_mesh_compression`), Meshopt (`EXT_meshopt_compression`), vertex welding, and mesh simplification.
- **Texture Processing**: KTX2 / Basis Universal (`ETC1S` or `UASTC`), PNG/JPEG/WebP conversion with quality & resolution controls (`2K` / `4K` / untextured), OpenGL ↔ DirectX normal map flipping, Sobel normal map generation, and sRGB/linear color space validation.
- **Interactive 3D Viewport**: WebGL2 / WebGPU backend (with automatic WebGL2 fallback), WebXR/AR preview, transform gizmos (translate, rotate, scale) with undo/redo history, unit scaling (`1x`, `100x`, `0.01x`, `0.0254x`), and animation timeline controls.
- **Performance & Safety**: Non-blocking Web Worker parsing for STL/PLY/OBJ, cancellable chunked file reading, configurable file-size guardrails (128 MB – 2 GB), and offline-ready PWA caching.
- **Bilingual UI (EN / TR)**: Persisted language preference plus shareable view-only (`?view=1`) and compression profile URLs.

---

## 🛠️ Tech Stack

- **3D & Optimization**: Three.js `r186`, `glTF-Transform 4`, `draco3dgltf`, `meshoptimizer`, `ktx2-encoder`
- **Web App**: Vite 8, Tailwind CSS 4, `vite-plugin-pwa` / Workbox
- **CLI & Desktop**: `@glbify/cli` (`packages/cli`), Electron (`packages/desktop`)
- **Testing**: Vitest 5, `node:test`, Puppeteer

---

## 🚀 Installation & Quick Start

```bash
git clone https://github.com/halilogia/Glbify.git
cd Glbify
npm install
```

`npm install` automatically runs `scripts/sync-decoders.mjs` (`postinstall`) to copy DRACO encoder/decoder assets into `public/draco/`.

### Available Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server (`http://localhost:5173`) |
| `npm run build` | Sync decoders and build production bundle to `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run icons` | Regenerate PWA icons (`sharp`) |
| `npm test` | Run Vitest unit tests |
| `npm run test:cli` | Run CLI tests (`node --test`) |
| `npm run test:desktop` | Run desktop shell tests (`node --test`) |
| `npm run test:e2e` | Run Puppeteer E2E tests (requires `build` + `preview`) |

### CLI (`@glbify/cli`)

Run headless conversions and optimizations without a browser:

```bash
npm run glbify -- inspect model.glb
npm run glbify -- optimize model.glb model_opt.glb --simplify 0.5 --draco balanced
npm run glbify -- optimize model.glb model_ktx2.glb --ktx2 --uastc
npm run glbify -- convert model.stl model.glb
npm run glbify -- convert model.glb model.obj
```

Options: `--simplify <0-1>`, `--draco <max|balanced|high>`, `--meshopt`, `--ktx2`, `--uastc`, `--no-weld`.

### Desktop App (`@glbify/desktop`)

```bash
npm run build
npm run glbify:desktop
```

---

## 📂 Project Structure

```text
Glbify/
├── index.html              # App shell
├── vite.config.js          # Vite, Tailwind CSS & PWA configuration
├── packages/
│   ├── cli/                # @glbify/cli (inspect / optimize / convert)
│   └── desktop/            # Electron desktop wrapper
├── scripts/                # Decoder sync & icon generation scripts
├── src/
│   ├── main.js             # Application controller (GlbifyApp)
│   ├── config.js           # Limits, DRACO presets, MIME types & asset paths
│   ├── core/               # Viewer, WebGL2/WebGPU renderer, decoders, history, gizmos, animator
│   ├── io/                 # Importers, exporters, glTF post-processing, Web Worker parser, USDZ
│   ├── ui/                 # Dropzone, export panel, side panel, HUD & toasts
│   ├── pwa/                # Service worker registration & install prompt
│   ├── i18n/               # EN/TR localization
│   └── styles/             # Tailwind CSS layers
└── tests/                  # Unit, E2E & fixture models
```

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.
