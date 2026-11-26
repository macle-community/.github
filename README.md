<div align="center">

# Macle Community

<p align="center">
  <strong>The open-source ecosystem bridging modern web frameworks with carrier-grade Huawei Macle Mini Programs.</strong>
</p>

<p align="center">
  <a href="https://github.com/macle-community"><img src="https://img.shields.io/badge/GitHub-macle--community-181717?style=for-the-badge&logo=github" alt="GitHub Org" /></a>
  <a href="https://www.npmjs.com/org/macle-community"><img src="https://img.shields.io/badge/npm-@macle--community-CB3837?style=for-the-badge&logo=npm" alt="npm org" /></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Engine-v26.6.0--LG0001-007ACC?style=for-the-badge&logo=huawei" alt="Engine 26.6.0" />
  <img src="https://img.shields.io/badge/Runtime-v100.4.2-4CAF50?style=for-the-badge" alt="Runtime v100.4.2" />
</p>

<p align="center">
  <a href="#-about-macle--our-mission">About</a> •
  <a href="#-ecosystem-overview">Ecosystem</a> •
  <a href="#-architecture-pipeline">Architecture</a> •
  <a href="#-core-repositories">Repositories</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-feature-matrix">Feature Matrix</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

</div>

## 🌟 About Macle & Our Mission

**Macle** is Huawei’s high-performance, dual-thread Mini Program runtime engine designed for telecommunications operators and digital financial ecosystems worldwide—powering critical national superapps such as **Ethio Telecom's Telebirr** (serving 40M+ users).

Historically, developing for Macle required proprietary, vendor-locked IDEs, closed toolchains, and proprietary markup languages (`.maml`, `.mass`, `.sjs`).

**Macle Community** was founded to open the ecosystem to modern engineering standards:
- 🚀 **Modern Web Frameworks**: Write once using **React 18**, **Vue 3**, **TypeScript**, and **Tailwind CSS**.
- 🛠️ **Universal Toolchains**: Native compiler plugins for **Taro 4** and **Uni-app** (Vite).
- 💻 **Zero-Dependency Web Simulator**: Develop and debug directly in any browser on Linux, macOS, or Windows without heavy Electron binaries.
- 🤖 **Next-Gen SuperApp Experiences**: Native AI Agent integrations, neural voice assistants, and full MAUI component support.
- ⚙️ **CI/CD Ready**: Headless CLI compilers designed for automated test and deployment pipelines.

---

## 🏗️ Architecture Pipeline

The following diagram illustrates how modern web applications flow through the **Macle Community** toolchain into the native dual-thread Macle engine:

```mermaid
flowchart TD
    subgraph Sources["1. Modern Framework Sources"]
        ReactApp["React 18 / Next-style<br/>(JSX, TSX, Tailwind)"]
        VueApp["Vue 3 / Vite<br/>(SFC, TypeScript)"]
        VanillaApp["Native Macle DSL<br/>(.maml, .mass, .json)"]
    end

    subgraph Adapters["2. Community Compilers & Adapters"]
        TaroPlugin["@macle-community/taro-plugin-macle<br/>(Taro 4 Runner)"]
        UniPlugin["@macle/uni-mp<br/>(Uni-app Vite Plugin)"]
        VSCodeExt["vscode-macle-uni-mp<br/>(VS Code Extension)"]
    end

    subgraph Intermediate["3. Macle Standard Artifacts"]
        DistBundle["Compiled Pages & Assets<br/>(app.json, .maml, .mass, .sjs, ma.*)"]
    end

    subgraph Targets["4. Execution & Packaging"]
        subgraph DevMode["Development & Debugging"]
            Simulator["@macle-community/simulator-web<br/>(Zero-Electron Web Simulator)"]
            DevTools["Dual-Thread DevTools<br/>(Console, Storage, Network, QR)"]
        end
        subgraph ProdMode["Production Release"]
            CompilerCLI["macle-compiler-cli<br/>(Engine Compiler v26.6.0)"]
            PackageZip["app.zip / main.zip / pkg.json<br/>(Production MiniApp Package)"]
        end
    end

    ReactApp --> TaroPlugin
    VueApp --> UniPlugin
    VueApp --> VSCodeExt
    VanillaApp --> Intermediate

    TaroPlugin --> Intermediate
    UniPlugin --> Intermediate

    Intermediate --> Simulator
    Simulator --> DevTools
    Intermediate --> CompilerCLI
    CompilerCLI --> PackageZip
```

---

## 📦 Core Repositories

| Repository | Status | Description | Primary Stack |
| :--- | :---: | :--- | :--- |
| [**`taro-plugin-macle`**](https://github.com/macle-community/plugin-platform-macle) | [![npm](https://img.shields.io/npm/v/@macle-community/taro-plugin-macle.svg?color=CB3837)](https://www.npmjs.com/package/@macle-community/taro-plugin-macle) | Official community Taro 3/4 platform plugin for Macle with 34+ MAUI native component bindings. | TypeScript, Taro 4, Webpack 5 |
| [**`macle-web-simulator`**](https://github.com/macle-community/macle-web-simulator) | [![npm](https://img.shields.io/npm/v/@macle-community/simulator-web.svg?color=CB3837)](https://www.npmjs.com/package/@macle-community/simulator-web) | Standalone, zero-Electron web simulator & developer workbench with dual-thread DevTools and QR mobile preview. | Node.js, WebSockets, Vanilla JS |
| [**`uni-mp-macle`**](https://github.com/macle-community/uni-mp-macle) | [![npm](https://img.shields.io/npm/v/@macle/uni-mp.svg?color=CB3837)](https://www.npmjs.com/package/@macle/uni-mp) | Uni-app (Vue 3 / Vite) compiler plugin, HBuilderX runner, and VS Code extension with live compatibility reporting. | TypeScript, Vite, Vue 3 |
| [**`telebirr`**](https://github.com/macle-community/telebirr) | ![Showcase](https://img.shields.io/badge/Showcase-Production-success) | Production-grade SuperApp MiniApp showcase built with Taro 4, Tailwind CSS, MAUI components, and interactive AI Agent mode. | React 18, Taro 4, Tailwind CSS |
| [**`opendoc`**](https://github.com/macle-community/opendoc) | ![Docs](https://img.shields.io/badge/Docs-v26.6.0-blue) | Complete bilingual (English & Chinese) offline documentation suite, browser reader, and interactive component playground. | Node.js, Vercel, HTML5 |
| [**`macle-compiler-cli`**](https://github.com/macle-community/macle-compiler-cli) | ![CLI](https://img.shields.io/badge/Tooling-CLI-orange) | Global CLI wrapper and headless CI/CD runner for the official Huawei Macle Engine Compiler (v26.6.0-LG0001). | Node.js, Commander, Terser |
| [**`macle-studio`**](https://github.com/macle-community/macle-studio) | ![LowCode](https://img.shields.io/badge/LowCode-Visual%20Builder-purple) | Visual drag-and-drop zero-code/low-code builder for generating Macle pages, forms, and surveys. | Vue 3, Node.js, Pinia |

---

## ⚡ Quick Start

### 1. Using Taro 4 (React / Vue)

Scaffold a new miniapp or add Macle support to your existing Taro 4 project:

```bash
# 1. Install the platform plugin
npm install --save-dev @macle-community/taro-plugin-macle
```

Add the plugin to your `config/index.js` or `config/index.ts`:

```javascript
module.exports = {
  // ...
  plugins: [
    '@macle-community/taro-plugin-macle'
  ]
}
```

Build and run in the Macle Web Simulator:

```bash
# Compile Taro miniapp
npx taro build --type macle --watch

# Start the web simulator (in another terminal)
npx @macle-community/simulator-web -s ./dist -p 30001 --watch --open
```

---

### 2. Using Uni-app (Vue 3 / Vite)

Install the Uni-app plugin:

```bash
npm install -D @macle/uni-mp
```

Configure `vite.config.ts`:

```typescript
import { defineConfig } from 'vite';
import uni from '@dcloudio/vite-plugin-uni';
import uniMacle from '@macle/uni-mp';

export default defineConfig({
  plugins: [
    uni(),
    uniMacle({
      isAutoOpenReport: true, // Automatically opens compatibility report
    }),
  ],
});
```

Run via the unified CLI:

```bash
# Development with live watch
npx uni-macle

# Production build
npx uni-macle build
```

---

### 3. Compiling for Production & CI/CD Packaging

Compile your project into signed `app.zip` release artifacts ready for carrier deployment:

```bash
# Install the headless compiler CLI
npm install -g @macle-community/compiler-cli

# Package miniapp for release
macle-compiler -s ./dist -t ./compiled -um
```

Generated artifacts:
```
compiled/
├── app.zip          # Packaged binary archive for telecom store submission
├── main.zip         # Main package payload
├── sub0.zip         # Subpackage payloads (if configured)
└── pkg.json         # Package manifest and checksums
```

---

## 📱 Developer Tools & Workbench

The **Macle Web Simulator** (`@macle-community/simulator-web`) eliminates the need for heavyweight desktop emulators:

<div align="center">
  <img src="https://raw.githubusercontent.com/macle-community/macle-web-simulator/main/web/preview.png" alt="Macle Web Simulator Preview" width="850" />
</div>

- **Dual-Thread Engine Simulation**: Emulates the isolated Service Thread (`service.js`) and View Thread (`view.js`) with high-fidelity IPC messaging.
- **Flagship Device Frames**: Real-scale testing for Huawei Mate 60 Pro, Pura 70 Ultra, iPhone 15 Pro, and iPad.
- **Deep DevTools Drawer**:
  - **Console**: Filterable logs with JavaScript REPL across both service and view contexts.
  - **Storage**: Real-time reactive inspector for `ma.getStorage` / `ma.setStorage`.
  - **Network**: Full request, payload, header, and latency inspection for `ma.request`.
- **Instant Mobile QR Testing**: Scan a dynamically generated terminal/browser QR code to preview miniapps immediately on physical devices over local Wi-Fi.

---

## 🎨 34+ MAUI Component Support

Both Taro and Uni-app plugins ship with complete TypeScript types and runtime bindings for Macle's **MAUI** component library:

- **Layout & Structure**: `maui-row`, `maui-col`, `maui-cell`, `maui-cell-group`, `maui-divider`, `maui-sticky`
- **Form & Selection**: `maui-button`, `maui-field`, `maui-checkbox`, `maui-radio`, `maui-switch`, `maui-slider`, `maui-stepper`
- **Feedback & Overlays**: `maui-dialog`, `maui-modal`, `maui-toast`, `maui-overlay`, `maui-popup`, `maui-loading`
- **Navigation**: `maui-tabs`, `maui-tab`, `maui-sidebar`, `maui-steps`, `maui-title-bar`
- **Visuals & State**: `maui-tag`, `maui-progress`, `maui-empty`, `maui-list`

---

## 📊 Feature Comparison

| Capability | Vendor Proprietary IDE | Macle Community Ecosystem |
| :--- | :---: | :---: |
| **Frameworks** | Native MAML/MASS only | **React 18, Vue 3, TypeScript, Vanilla** |
| **CSS Frameworks** | Basic CSS / MASS | **Tailwind CSS, PostCSS, SCSS** |
| **Operating System** | Windows only | **Linux, macOS, Windows, Docker, Cloud VMs** |
| **Headless CI/CD** | ❌ (GUI manual export) | **✅ (`macle-compiler-cli` scriptable)** |
| **Simulator Weight** | ~800 MB (Electron) | **~15 MB (Pure Node.js + Browser)** |
| **Component Library** | Raw XML tags | **Full TypeScript JSX / SFC typed bindings** |
| **AI Agent Integration** | ❌ None | **✅ Native WeChat-style dual-thread AI mode** |
| **Documentation** | Offline internal archive | **Bilingual OpenDoc portal & Vercel live docs** |

---

## 🤝 Contributing

We welcome contributions from developers worldwide! Whether you are fixing a compiler edge-case, adding support for a new MAUI component, or improving documentation:

1. **Fork** the relevant repository from [`macle-community`](https://github.com/macle-community).
2. **Create** your feature branch (`git checkout -b feature/amazing-feature`).
3. **Commit** your changes following conventional commits (`git commit -m 'feat: add support for maui-calendar'`).
4. **Push** to your branch (`git push origin feature/amazing-feature`).
5. **Open** a Pull Request against the `main` branch.

Please make sure tests pass before submitting your PR:
```bash
npm test
```

---

## 📄 License & Acknowledgments

All community toolchains, plugins, and simulators are open-source software licensed under the [MIT License](LICENSE).

- **Huawei Macle & MAUI**: All original engine runtimes, compilers, and trademarks belong to their respective owners.
- **Ethio Telecom Telebirr**: Built to empower mini-program builders in Ethiopia and across the African telecommunications landscape.

---

<div align="center">
  <sub>Built with ❤️ by the <strong>Macle Community</strong> and open-source contributors.</sub><br/>
  <sub>Accelerating the next generation of carrier-grade superapps.</sub>
</div>
