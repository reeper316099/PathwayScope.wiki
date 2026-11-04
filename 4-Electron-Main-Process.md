# Electron Main Process

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [electron/diskCache.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js)
- [electron/ipc.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js)
- [electron/main.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js)
- [electron/preload.cjs](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs)
- [electron/validate.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/validate.js)
- [src/core/sessionStore.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/sessionStore.js)
- [src/ui/history.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/history.js)

</details>



## Purpose and Scope

The `electron/` directory houses the desktop wrapper for PathwayScope, enabling the React single-page application to run as a native desktop client with local persistence, native menu bindings, and a secure IPC-brokered fetch architecture. The main process initializes the application window, enforces sandboxing and strict Content Security Policies, handles native dialogs (file saving and opening), and manages a robust local disk cache with rate-limited remote requests. 

This page provides a high-level architectural overview of the Electron main process. For deep technical details, refer to the child pages:
- [IPC Bridge and Security Model](4.1-IPC-Bridge-and-Security-Model)
- [Remote Fetch, Rate Limiting and Disk Cache](4.2-Remote-Fetch-Rate-Limiting-and-Disk-Cache)
- [Window State and Native Menus](4.3-Window-State-and-Native-Menus)

---

## 4.1 IPC Bridge and Security Model

The desktop security boundary is established by disabling Node integration and enabling sandbox isolation in the renderer [electron/main.js:88-97](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L88-L97) [electron/preload.cjs:1](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L1). Communication between the renderer and the main process occurs strictly through a pre-defined IPC bridge exposed via `contextBridge.exposeInMainWorld('api', ...)` [electron/preload.cjs:16-59](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L16-L59). 

The main process registers handlers in [electron/ipc.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js) using `registerIpc()` [electron/ipc.js:15-24](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L15-L24). Every incoming request is vetted by a sender verification function `trusted()` ensuring calls originate exclusively from the main frame of the trusted application window [electron/ipc.js:26-34](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L26-L34). Requests are wrapped in a `guarded()` higher-order function that catches errors and translates `RequestError` instances into structured error codes (`{ ok: false, error, code }`) rather than throwing unhandled exceptions across the IPC boundary [electron/ipc.js:36-50](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L36-L50).

Request validation is handled by pure validation functions in [electron/validate.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/validate.js) [electron/validate.js:1-3](https://github.com/reeper316099/PathwayScope/blob/main/electron/validate.js#L1-L3). Functions such as `validateFetchRequest()`, `validateExternalUrl()`, and `validateSaveRequest()` enforce allowlists for hosts (`FETCH_HOSTS`, `LINK_HOSTS`), protocol checks (`https:` only), body size limits, header whitelists, and path regular expressions [electron/validate.js:1-157](https://github.com/reeper316099/PathwayScope/blob/main/electron/validate.js#L1-L157).

```mermaid
graph TD
  sub5["Renderer Process"]
  sub6["preload.cjs"]
  sub7["ipc.js Handler"]
  sub8["validate.js"]

  sub5 -->|"window.api.fetchJson(url, opts)"| sub6
  sub6 -->|"ipcRenderer.invoke('api:fetchJson')"| sub7
  sub7 -->|"validateFetchRequest(url, opts)"| sub8
  sub8 -->|"Normalized Request"| sub7

  classDef default stroke:#000,fill:none;
```
*Figure 4.1: IPC Request Validation Flow linking renderer invocations through `preload.cjs` [electron/preload.cjs:18-21](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L18-L21) into `ipc.js` [electron/ipc.js:52-55](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L52-L55) and `validate.js` [electron/validate.js:38-120](https://github.com/reeper316099/PathwayScope/blob/main/electron/validate.js#L38-L120).*

For details on the nine exposed API functions, allowlist schemas, Content Security Policies, and sandbox hardening, see [IPC Bridge and Security Model](4.1-IPC-Bridge-and-Security-Model).

Sources: [electron/main.js:74-121](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L74-L121), [electron/preload.cjs:1-59](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L1-L59), [electron/ipc.js:15-123](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L15-L123), [electron/validate.js:1-157](https://github.com/reeper316099/PathwayScope/blob/main/electron/validate.js#L1-L157)

---

## 4.2 Remote Fetch, Rate Limiting and Disk Cache

To ensure responsiveness and minimize redundant network traffic against Reactome and UniProt APIs, the main process implements a persistent disk caching layer and rate limiter [electron/main.js:138-145](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L138-L145). 

The `DiskCache` class in [electron/diskCache.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js) stores HTTP responses as individual JSON files within the user data directory (`pathwayscope-data-cache`) [electron/diskCache.js:12-16](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L12-L16) [electron/main.js:138](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L138). Cache keys are generated via SHA-256 hashes combining the HTTP method, request URL, and request body hash [electron/diskCache.js:6-10](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L6-L10). Each cached entry is accompanied by a `.meta` sidecar file tracking creation timestamps, response byte size, ownership tags (mapping responses to specific genes, pathways, or analysis sessions), and kind classifications [electron/diskCache.js:18-25](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L18-L25), 118-126. Users can pin items to preserve snapshots indefinitely via `pins.state` [electron/diskCache.js:28-48](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L28-L48).

Network requests executed through `performFetch()` are governed by `RateLimiter` to prevent overwhelming upstream bioinformatics endpoints, incorporating throttling, configurable timeouts, and stale-data fallbacks [electron/ipc.js:54](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L54) [electron/main.js:145](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L145).

```mermaid
graph TD
  sub9["api:fetchJson"]
  sub10["performFetch()"]
  sub11["RateLimiter"]
  sub12["DiskCache"]

  sub9 -->|"Validate Request"| sub10
  sub10 -->|"Acquire Slot"| sub11
  sub11 -->|"Check Cache"| sub12
  sub12 -->|"Hit / Stale Fallback"| sub10
  sub12 -->|"Miss"| sub10

  classDef default stroke:#000,fill:none;
```
*Figure 4.2: Remote Fetch and Disk Cache Architecture illustrating coordination between `ipc.js [electron/ipc.js:52-55](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L52-L55), remoteFetch.js`, and `DiskCache` [electron/diskCache.js:12-194](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L12-L194).*

For details on host rate limits, size caps, SHA-256 key generation, ownership models, and eviction logic, see [Remote Fetch, Rate Limiting and Disk Cache](4.2-Remote-Fetch-Rate-Limiting-and-Disk-Cache).

Sources: [electron/diskCache.js:1-194](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L1-L194), [electron/main.js:138-145](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L138-L145)

---

## 4.3 Window State and Native Menus

The desktop shell maintains seamless user experience across restarts through window state persistence and native OS menu bindings. 

Window dimensions, positions, and maximized states are managed by `windowState.js` and stored within the Electron `userData` path [electron/main.js:76](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L76). When `createWindow()` is invoked, saved geometries are restored, and lifecycle listeners automatically persist window bounds upon closing [electron/main.js:75-103](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L75-L103). 

Native menus are constructed via `buildMenu()` in [electron/menu.js](https://github.com/reeper316099/PathwayScope/blob/main/electron/menu.js) [electron/main.js:149-158](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L149-L158). Platform-specific application menus (handling macOS application conventions alongside standard Windows/Linux layouts) trigger actions such as session file dialogs, cache clearing, and external link navigation [electron/main.js:46-58](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L46-L58), 151-156. Menu actions originating outside the renderer are forwarded securely via the `menu:action` IPC channel and received in the renderer through `onMenuAction()` [electron/preload.cjs:53-58](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L53-L58) [electron/main.js:40-43](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L40-L43).

```mermaid
graph TD
  sub13["windowState.js"]
  sub14["createWindow()"]
  sub15["buildMenu()"]
  sub16["onMenuAction"]

  sub13 -->|"Load Width/Height/X/Y"| sub14
  sub15 -->|"Native Menu Action"| sub16
  sub14 -->|"BrowserWindow Instance"| sub16

  classDef default stroke:#000,fill:none;
```
*Figure 4.3: Window State and Native Menu Lifecycle connecting `windowState.js` and `menu.js` to `main.js` [electron/main.js:75-158](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L75-L158).*

For details on window state persistence strategies, native accelerator keys, menu action forwarding, and dialog integrations, see [Window State and Native Menus](4.3-Window-State-and-Native-Menus).

Sources: [electron/main.js:74-159](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L74-L159), [electron/preload.cjs:53-58](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L53-L58)

---
