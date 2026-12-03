# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md)
- [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/PathwayScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)
- [go/wails.json](https://github.com/reeper316099/PathwayScope/blob/main/go/wails.json)
- [package-lock.json](https://github.com/reeper316099/PathwayScope/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/PathwayScope/blob/main/package.json)
- [vite.config.js](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js)

</details>



PathwayScope is an interactive Reactome pathway explorer and enrichment analysis tool that ships as a static web application (suitable for GitHub Pages) and a desktop application powered by Go and Wails, sharing a single vanilla-JavaScript frontend [docs/ARCHITECTURE.md:6-13](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L13), [package.json:2-5](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L2-L5). The application queries public bioinformatics APIs directly in web mode or via a secure Go backend in desktop mode, without requiring external database servers or API keys [docs/ARCHITECTURE.md:14-21](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L14-L21).

For details on the repository file structure, build scripts, and dependencies, see [Getting Started and Project Layout](1.1-Getting-Started-and-Project-Layout). For details on the dual-delivery mechanism between web and desktop targets, see [Dual Delivery: Web vs Desktop](1.2-Dual-Delivery-Web-vs-Desktop). For version history, including the v0.3.0 Electron-to-Go migration, see [Release History and Roadmap](1.3-Release-History-and-Roadmap).

```mermaid
graph TD
    UI["UIViewLayer (src/ui/homeView.js)"] --> Router["HashRouter (src/main.js)"]
    Router --> State["StateManager (src/ui/state.js)"]
    State --> Core["CoreLogic (src/core/http.js)"]
    Core --> DirectFetch["DirectFetch (WebMode)"]
    Core --> IPCBridge["WailsBridge (go/frontend/bridge.js)"]
    IPCBridge --> GoBackend["GoBackend (go/internal/desktop/bridge.go)"]
    GoBackend --> DiskCache["DiskCache (go/internal/diskcache)"]

    sub5["Natural Language: HTTP Request Handling"]
    sub6["Code Entity: src/core/http.js getJson() & go/frontend/bridge.js"]
```
*Figure 1: Architectural mapping of renderer components, core abstraction layer, and the Go/Wails desktop backend separation.*

Sources: [docs/ARCHITECTURE.md:22-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L22-L38), [README.md:48-65](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L48-L65)

## High-Level Architecture and Core Capabilities

The codebase separates domain logic from UI rendering by dividing the source between [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) and [src/ui](https://github.com/reeper316099/PathwayScope/blob/main/src/ui) [docs/ARCHITECTURE.md:44-45](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44-L45). The [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) directory provides framework-agnostic modules for HTTP communication, data parsing, and statistical calculations [docs/ARCHITECTURE.md:44](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44). The [src/ui](https://github.com/reeper316099/PathwayScope/blob/main/src/ui) directory implements interactive views and components using a lightweight hyperscript DOM helper [docs/ARCHITECTURE.md:45](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L45), [docs/ARCHITECTURE.md:75](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L75).

```mermaid
graph LR
    WebTarget["WebTarget (vite.config.js)"] --> DirectAPI["DirectFetch (reactome.org)"]
    DesktopTarget["DesktopTarget (Go + Wails)"] --> ModeDet["ModeDetection (isDesktop)"]
    ModeDet --> GoFetch["GoBackendFetch (go/internal/fetch)"]
    GoFetch --> Valid["Validation (go/internal/desktop/bridge.go)"]
    Valid --> Cache["DiskCache (go/internal/diskcache)"]

    sub7["Natural Language: Delivery Targets"]
    sub8["Code Entity: vite.config.js & go/internal/fetch"]
```
*Figure 2: Dual delivery target resolution from build configurations to runtime network routing.*

Sources: [docs/ARCHITECTURE.md:6-13](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L13), [README.md:48-65](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L48-L65)

Sources: [docs/ARCHITECTURE.md:6-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L38), [README.md:1-4](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L1-L4), [CHANGELOG.md:7-17](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L7-L17)

---

## Child Pages

- [Getting Started and Project Layout](1.1-Getting-Started-and-Project-Layout) — Covers installation requirements, npm development and build scripts (`dev`, `build:web`, `test`, `test:e2e`), Go/Wails build steps (`go run ./tools/prepare`, `wails build`), Node and Go version constraints, and the complete project layout including [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core), [src/ui](https://github.com/reeper316099/PathwayScope/blob/main/src/ui), `go/`, `tests/`, and `docs/` [package.json:21-36](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L21-L36), [docs/ARCHITECTURE.md:40-54](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L40-L54).
- [Dual Delivery: Web vs Desktop](1.2-Dual-Delivery-Web-vs-Desktop) — Explains how a single vanilla-JS frontend targets browser deployments via direct `fetch()` calls with throttling and CORS handling, and desktop environments via `window.api` IPC bridges to the Go backend, runtime mode detection, and desktop-exclusive features like the Home/Library view [docs/ARCHITECTURE.md:6-13](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L13), [docs/ARCHITECTURE.md:59-61](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L59-L61), [README.md:21-32](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L21-L32).
- [Release History and Roadmap](1.3-Release-History-and-Roadmap) — Documents feature evolution tracked in [CHANGELOG.md](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md) (highlighting the v0.3.0 Electron-to-Go migration) and architectural design rationale maintained in [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md) [CHANGELOG.md:1-82](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L1-L82), [INTERVIEW.md:1-42](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L1-L42).

Sources: [CHANGELOG.md:1-82](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L1-L82), [docs/ARCHITECTURE.md:6-61](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L61), [package.json:21-36](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L21-L36)

---
