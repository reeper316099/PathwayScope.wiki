# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/PathwayScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)

</details>



PathwayScope is an interactive Reactome pathway explorer and enrichment analysis tool that ships as a static website (GitHub Pages), a desktop application (Electron for Windows, macOS, and Linux), and source code runnable via Node.js [README.md:1-3](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L1-L3), [CHANGELOG.md:32-35](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L32-L35). Built with vanilla JavaScript ES modules and bundled via Vite, the application interacts with public bioinformatics APIs without requiring an external backend server, database, or API key [docs/ARCHITECTURE.md:14-21](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L14-L21). 

For details on the repository file structure and build commands, see [Getting Started and Project Layout](1.1-Getting-Started-and-Project-Layout). For details on the dual-delivery mechanism, see [Dual Delivery: Web vs Desktop](1.2-Dual-Delivery-Web-vs-Desktop). For version evolution and design motivations, see [Release History and Roadmap](1.3-Release-History-and-Roadmap).

```mermaid
graph TD
    UI["UI View Layer (src/ui/homeView.js, src/ui/geneExplorer.js)"] --> Router["Hash Router (src/main.js)"]
    Router --> State["State Manager (src/ui/state.js)"]
    State --> Core["Core Logic (src/core/http.js, src/core/reactomeContent.js)"]
    Core --> DirectFetch["Direct Fetch (Web Mode)"]
    Core --> IPCBridge["IPC Bridge (electron/preload.cjs)"]
    IPCBridge --> MainProc["Main Process (electron/ipc.js)"]
    MainProc --> DiskCache["Disk Cache (electron/diskCache.js)"]

    sub5["Natural Language: HTTP Request Handling"]
    sub6["Code Entity: src/core/http.js getJson() & electron/preload.cjs"]
```
*Figure 1: Architectural mapping of the renderer components, core abstraction layer, and Electron process separation.*

Sources: [docs/ARCHITECTURE.md:14-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L14-L38), [README.md:1-3](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L1-L3)

## High-Level Architecture and Core Capabilities

The codebase separates pure domain logic from UI rendering by dividing the source into [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) and [src/ui](https://github.com/reeper316099/PathwayScope/blob/main/src/ui) [docs/ARCHITECTURE.md:44-45](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44-L45). The [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) directory contains framework-agnostic modules for HTTP requests, data parsing, and statistical calculations [docs/ARCHITECTURE.md:44](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44). The [src/ui](https://github.com/reeper316099/PathwayScope/blob/main/src/ui) directory implements views and DOM widgets using a custom element creation utility [docs/ARCHITECTURE.md:45](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L45), [docs/ARCHITECTURE.md:75](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L75).

```mermaid
graph LR
    WebTarget["Web Target (vite.config.js --mode web)"] --> DirectAPI["Direct Fetch to reactome.org"]
    DesktopTarget["Desktop Target (vite.config.js --mode electron)"] --> IsElect["Mode Detection isElectron()"]
    IsElect --> MainProcess["Main Process fetch (electron/remoteFetch.js)"]
    MainProcess --> Valid["Validation (electron/validate.js)"]
    Valid --> Cache["Disk Cache (electron/diskCache.js)"]

    sub7["Natural Language: Delivery Targets"]
    sub8["Code Entity: vite.config.js & electron/remoteFetch.js"]
```
*Figure 2: Dual delivery target resolution from build configurations to runtime network routing.*

Sources: [docs/ARCHITECTURE.md:6-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L38), [CHANGELOG.md:52-56](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L52-L56)

Sources: [docs/ARCHITECTURE.md:6-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L38), [README.md:1-3](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L1-L3)

---

## Child Pages

- [Getting Started and Project Layout](1.1-Getting-Started-and-Project-Layout) — Covers installation steps, npm scripts (`dev`, `dev:electron`, `build:web`, `build:electron`, `dist`, `test`), Node version requirements, and the complete [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core), [src/ui](https://github.com/reeper316099/PathwayScope/blob/main/src/ui), `electron`, `tests`, `scripts`, and `build` directory layout [docs/ARCHITECTURE.md:40-54](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L40-L54).
- [Dual Delivery: Web vs Desktop](1.2-Dual-Delivery-Web-vs-Desktop) — Explains how a single codebase targets browser environments via direct `fetch()` and Electron via IPC-brokered requests, runtime mode detection via `isElectron()`, and desktop-exclusive features like the Home/Library view [docs/ARCHITECTURE.md:6-13](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L6-L13), [docs/ARCHITECTURE.md:59-61](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L59-L61).
- [Release History and Roadmap](1.3-Release-History-and-Roadmap) — Documents feature evolution tracked in [CHANGELOG.md](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md) and design rationale maintained across product updates [CHANGELOG.md:1-73](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L1-L73).

---
