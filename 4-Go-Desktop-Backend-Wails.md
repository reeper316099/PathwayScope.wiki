# Go Desktop Backend (Wails)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/bench/phase4-launch-benchmark.json](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/bench/phase4-launch-benchmark.json)
- [docs/go-port/phase-4-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-4-report.md)
- [docs/go-port/phase-6-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md)
- [docs/go-port/phase-7-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-7-report.md)
- [docs/go-port/real-window-check-mac.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/real-window-check-mac.md)
- [go/README.md](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md)
- [go/main.go](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go)
- [go/tools/bench-launch.py](https://github.com/reeper316099/PathwayScope/blob/main/go/tools/bench-launch.py)

</details>



## Purpose and Scope

The `go/` directory houses the Go-based desktop backend and Wails shell for PathwayScope, replacing the legacy Electron implementation in the Phase 7 cutover [docs/go-port/phase-7-report.md:1-4](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-7-report.md#L1-L4). The desktop application embeds the vanilla-JS frontend assets, exposing a secure, validated bridge (`window.api`) that routes all file access, remote network requests, and persistence tasks through native Go services [go/README.md:1-3](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L1-L3), [go/main.go:1-3](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L1-L3). The backend implements strict CSP policies, a robust SHA-256 disk cache with owner tracking and pins, host rate limiting, window geometry persistence, and byte-exact ported core logic packages that mirror the web frontend's data layer [go/README.md:9-27](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L9-L27).

This page provides a high-level architectural overview of the Go desktop backend. For deep technical details, refer to the child pages:
- [Wails Shell, Window State and Native Menus](4.1-Wails-Shell-Window-State-and-Native-Menus)
- [Bridge and Security Model](4.2-Bridge-and-Security-Model)
- [Remote Fetch, Rate Limiting and Disk Cache](4.3-Remote-Fetch-Rate-Limiting-and-Disk-Cache)
- [Ported Core Logic Packages](4.4-Ported-Core-Logic-Packages)
- [Go Tooling: prepare, e2eserver, benchmarks](4.5-Go-Tooling-prepare-e2eserver-benchmarks)

---

## 4.1 Wails Shell, Window State and Native Menus

The desktop shell initializes the native window using Wails v2, orchestrating the startup sequence, asset embedding, and single-instance locks [go/main.go:13-97](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L13-L97). The `shell` struct implements system operations such as showing native "Save as" dialogs (`SaveFile`) and opening validated external links (`OpenURL`) [go/main.go:34-47](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L34-L47). Window geometry (dimensions, position, maximized state) is persisted across sessions via `windowstate.go`, including a startup title-bar offset correction that prevents window height drift on macOS [go/main.go:81-121](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L81-L121), [docs/go-port/real-window-check-mac.md:15-18](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/real-window-check-mac.md#L15-L18). Native application menus are defined in `menu.go` and forward user actions back to the renderer via event handlers [go/main.go:89](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L89).

```mermaid
graph TD
  sub1["StartupSequence"]
  sub2["main.go"]
  sub3["windowstate.Load"]
  sub4["menu.go"]
  sub5["wails.Run"]

  sub1 -->|"Read UserData"| sub2
  sub2 -->|"desktop.CheckBridgeScript()"| sub2
  sub2 -->|"Load Geometry"| sub3
  sub3 -->|"Build Native Menu"| sub4
  sub4 -->|"Initialize App"| sub5

  classDef default stroke:#000,fill:none;
```
*Figure 4.1: Wails Shell Startup Flow linking initialization steps in [go/main.go](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go) [go/main.go:62-133](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L62-L133) with `windowstate.Load` [go/main.go:81](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L81) and `buildMenu` [go/main.go:89](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L89).*

For details on the startup sequence, shell struct methods, asset server embedding, single-instance locks, window state persistence, and native menus, see [Wails Shell, Window State and Native Menus](4.1-Wails-Shell-Window-State-and-Native-Menus).

Sources: [go/main.go:1-134](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L1-L134), [docs/go-port/real-window-check-mac.md:1-23](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/real-window-check-mac.md#L1-L23)

---

## 4.2 Bridge and Security Model

The desktop security boundary relies on a frozen IPC bridge exposed to the renderer as `window.api` [go/README.md:31](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L31). The backend defines eight core backend methods (`FetchJson`, `SaveFile`, `OpenExternal`, `GetAppInfo`, `ListCache`, `DeleteCacheEntry`, `RemoveCacheOwner`, `SetCachePinned`) within [go/internal/desktop/bridge.go](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/desktop/bridge.go) [docs/go-port/phase-4-report.md:67-70](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-4-report.md#L67-L70). To prevent runtime mismatches between the embedded frontend and the Go bridge, `desktop.CheckBridgeScript()` inspects the bundled assets at startup and refuses to launch if the script lacks the required bridge signatures [go/main.go:68-72](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L68-L72). Request validation rules enforce strict allowlists for HTTPS protocols, allowed hosts, HTTP methods, and body/owner size constraints [go/README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25).

```mermaid
graph TD
  sub6["RendererBridge"]
  sub7["bridge.js"]
  sub8["bridge.go"]
  sub9["allowlist.DefaultLimits"]

  sub6 -->|"window.api.fetchJson()"| sub7
  sub7 -->|"Wails Runtime Invoke"| sub8
  sub8 -->|"Validate Request"| sub9
  sub9 -->|"Execute Service"| sub8

  classDef default stroke:#000,fill:none;
```
*Figure 4.2: Bridge Invocation and Security Validation linking [go/frontend/bridge.js](https://github.com/reeper316099/PathwayScope/blob/main/go/frontend/bridge.js) to [go/internal/desktop/bridge.go](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/desktop/bridge.go) [docs/go-port/phase-4-report.md:67-70](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-4-report.md#L67-L70) and [go/internal/allowlist](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/allowlist) [go/main.go:76](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L76).*

For details on the eight backend methods, the frozen `window.api` interface, `CheckBridgeScript`, Content-Security-Policy (CSP) enforcement, and allowlist validation rules, see [Bridge and Security Model](4.2-Bridge-and-Security-Model).

Sources: [go/README.md:25-31](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25-L31), [go/main.go:68-78](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L68-L78), [docs/go-port/phase-4-report.md:67-70](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-4-report.md#L67-L70)

---

## 4.3 Remote Fetch, Rate Limiting and Disk Cache

Remote bioinformatics data acquisition is managed by Go backend packages that enforce host-specific rate limits, request timeouts, size caps, and redirect re-validation [go/README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25). The disk cache ([go/internal/diskcache](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache)) hashes request keys using SHA-256 and maintains `.meta` sidecar files containing ownership tags, response sizes, and timestamp metadata [go/README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25). Pinned items are tracked via `pins.state` to prevent automatic eviction during cache cleanup cycles [go/README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25).

```mermaid
graph TD
  sub10["fetch.New"]
  sub11["RateLimiter"]
  sub12["diskcache.New"]
  sub13["SHA-256 Key & Meta"]

  sub10 -->|"Enforce Limits"| sub11
  sub11 -->|"Check Cache"| sub12
  sub12 -->|"Read/Write"| sub13

  classDef default stroke:#000,fill:none;
```
*Figure 4.3: Fetch and Disk Cache Architecture illustrating coordination between [go/internal/fetch](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/fetch) and [go/internal/diskcache](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache) [go/README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25).*

For details on host rate limits, timeouts, SHA-256 key generation, `.meta` sidecars, `pins.state`, pinning, and eviction strategies, see [Remote Fetch, Rate Limiting and Disk Cache](4.3-Remote-Fetch-Rate-Limiting-and-Disk-Cache).

Sources: [go/README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L25)

---

## 4.4 Ported Core Logic Packages

To achieve performance and byte-exact parity with the original JavaScript codebase, core business logic packages have been ported to Go under [go/internal](https://github.com/reeper316099/PathwayScope/blob/main/go/internal) [go/README.md:9-27](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L9-L27). These packages mirror [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core), covering statistics (`stats`), gene list parsing (`genelist`), hierarchical pathway trees (`hierarchy`), session summaries (`summary`), entity descriptions (`describe`), cross-references (`links`), biological networks (`network`), exports (`export`), library data structures (`library`), Reactome/UniProt API clients (`reactome`, `geneinfo`, `api`), JSON querying (`jsonq`), and JS number/sorting compatibility (`jscompat`, `model`) [go/README.md:21-27](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L21-L27). Correctness is proven against thousands of recorded test vectors [go/README.md:38-40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L38-L40).

```mermaid
graph TD
  sub14["PortedPackages"]
  sub15["stats/genelist/hierarchy"]
  sub16["reactome/geneinfo/api"]
  sub17["library/export/network"]

  sub14 -->|"Compute P-Values & FDR"| sub15
  sub14 -->|"Fetch & Query APIs"| sub16
  sub14 -->|"Manage Sessions & Folders"| sub17

  classDef default stroke:#000,fill:none;
```
*Figure 4.4: Core Logic Package Hierarchy under [go/internal](https://github.com/reeper316099/PathwayScope/blob/main/go/internal) [go/README.md:21-27](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L21-L27).*

For details on individual internal packages, data models, and vector-based parity testing against JavaScript outputs, see [Ported Core Logic Packages](4.4-Ported-Core-Logic-Packages).

Sources: [go/README.md:9-40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L9-L40)

---

## 4.5 Go Tooling: prepare, e2eserver, benchmarks

The Go workspace includes specialized developer tooling to build, test, and benchmark the desktop environment without requiring Node.js at build time [go/README.md:30](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L30). The [go/tools/prepare](https://github.com/reeper316099/PathwayScope/blob/main/go/tools/prepare) utility packages and validates frontend assets [go/README.md:30](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L30). For automated testing, `cmd/e2eserver` acts as a headless test server combining the real web page with the Go backend over HTTP using recorded API responses [go/README.md:32](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L32). Additional diagnostics include `cmd/p1check` and benchmarking scripts like `bench-launch.py` [go/README.md:30-35](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L30-L35).

```mermaid
graph TD
  sub18["GoTooling"]
  sub19["tools/prepare"]
  sub20["cmd/e2eserver"]
  sub21["bench-launch.py"]

  sub18 -->|"Bundle Frontend"| sub19
  sub18 -->|"Headless Testing"| sub20
  sub18 -->|"Measure Performance"| sub21

  classDef default stroke:#000,fill:none;
```
*Figure 4.5: Go Tooling Utilities and Benchmark Harnesses [go/README.md:30-35](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L30-L35).*

For details on frontend preparation scripts, the headless `e2eserver`, command-line demo utilities, launch benchmarking, and `go.mod` dependency specifications, see [Go Tooling: prepare, e2eserver, benchmarks](4.5-Go-Tooling-prepare-e2eserver-benchmarks).

Sources: [go/README.md:30-35](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L30-L35)

---
