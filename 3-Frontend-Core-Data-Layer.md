# Frontend Core Data Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)
- [src/core/http.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js)
- [src/main.js](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js)
- [src/ui/dataManager.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js)
- [tests/unit/http.test.js](https://github.com/reeper316099/PathwayScope/blob/main/tests/unit/http.test.js)
- [vite.config.js](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js)

</details>



The [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) directory houses all pure business logic, data fetching routines, external API wrappers, statistical calculators, and storage models for PathwayScope [docs/ARCHITECTURE.md:44-44](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44). Code in this layer has zero DOM dependencies, allowing it to be fully unit-tested independently of the browser or desktop environment [docs/ARCHITECTURE.md:44-44](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44). This page outlines the core abstractions; detailed implementation specifics are delegated to the child pages.

Sources: [docs/ARCHITECTURE.md:44-44](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L44)

---

## 3.1. HTTP Adapter and Caching

The foundational network layer is mediated by [src/core/http.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js), which exposes a unified `getJson()` and `getJsonWithMeta()` interface [src/core/http.js:1-3](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L1-L3), [tests/unit/http.test.js:3-3](https://github.com/reeper316099/PathwayScope/blob/main/tests/unit/http.test.js#L3). Regardless of whether the application runs inside the browser or the Go/Wails desktop environment, all outbound requests pass through this adapter [docs/ARCHITECTURE.md:23-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L23-L38). 

In browser mode, it handles rate-limiting, request throttling, automatic retries for transient HTTP errors or network failures, and in-memory caching via [src/core/cache.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/cache.js) [src/core/http.js:3](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L3), [src/core/http.js:100-182](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L100-L182). In desktop mode, requests are delegated safely through the IPC bridge (`window.api.fetchJson`) to the Go backend [src/core/http.js:39-40](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L39-L40), [src/core/http.js:71-98](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L71-L98). Network failures or protocol violations throw standardized `HttpError` instances categorized by kinds (`'network'`, `'timeout'`, `'http'`, `'blocked'`, `'aborted'`) [src/core/http.js:27-36](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L27-L36).

For details, see [HTTP Adapter and Caching](3.1-HTTP-Adapter-and-Caching).

### Diagram: HTTP Request and Caching Flow
```mermaid
graph TD
    subgraph CodeEntitySpace
        A["getJson()"] --> B["requestKey()"]
        B --> C["cache.js"]
        A --> D["viaBrowser()"]
        A --> E["viaDesktop()"]
        D --> F["HttpError"]
        E --> F
    end
```
Sources: [src/core/http.js:1-182](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L1-L182), [src/core/cache.js:1-1](https://github.com/reeper316099/PathwayScope/blob/main/src/core/cache.js#L1)

---

## 3.2. Reactome, UniProt and NCBI Clients

PathwayScope integrates with three public external data services without requiring an intermediate backend server [docs/ARCHITECTURE.md:14-19](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L14-L19). The integration clients reside in [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core):
- `reactomeContent.js` and `reactomeAnalysis.js` interact with Reactome's Content and Analysis services for pathway content retrieval and Over-Representation Analysis (ORA) token lifecycles [docs/ARCHITECTURE.md:16](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L16).
- `hierarchy.js` manages nested pathway trees [docs/ARCHITECTURE.md:16](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L16).
- `geneInfo.js`, `describe.js`, and `network.js` interface with UniProt and NCBI E-utilities to resolve gene symbols, retrieve protein summaries, fetch ClinVar pathogenic counts, and map interaction networks [docs/ARCHITECTURE.md:17-18](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L17-L18).

For details, see [Reactome, UniProt and NCBI Clients](3.2-Reactome-UniProt-and-NCBI-Clients).

Sources: [docs/ARCHITECTURE.md:14-19](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L14-L19)

---

## 3.3. Gene List Parsing and Statistics

To handle raw user gene submissions, [src/core/geneList.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/geneList.js) provides identifier cleaning, symbol normalization, and alias resolution routines. Once mapped against background genomic sets, [src/core/stats.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js) computes enrichment statistics [docs/ARCHITECTURE.md:68](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L68). 

The statistics module implements hypergeometric p-value calculations for Over-Representation Analysis (ORA) alongside Benjamini-Hochberg False Discovery Rate (FDR) corrections, keeping raw p-values and adjusted FDR values cleanly separated for rigorous evaluation against defined significance thresholds [docs/ARCHITECTURE.md:68](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L68).

For details, see [Gene List Parsing and Statistics](3.3-Gene-List-Parsing-and-Statistics).

Sources: [docs/ARCHITECTURE.md:68-68](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L68)

---

## 3.4. Library Model and Ownership

Desktop persistence and organization logic are managed by [src/core/library.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js). This module bridges cached HTTP query responses with user-facing library items and hierarchical folders (supporting nested levels) [docs/ARCHITECTURE.md:80-84](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L80-L84). 

It calculates storage footprints via `computeUsage()` and `storageBreakdown()`, manages owner strings to link cached data payloads to specific saved analyses or pathways, and implements pin semantics (`pin/keep`) to prevent vital cached query snapshots from undergoing eviction [src/ui/dataManager.js:19-44](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js#L19-L44), [src/ui/dataManager.js:161-211](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js#L161-L211).

For details, see [Library Model and Ownership](3.4-Library-Model-and-Ownership).

### Diagram: Library Storage and Ownership Architecture
```mermaid
graph TD
    subgraph CodeEntitySpace
        L["src/core/library.js"] --> U["computeUsage()"]
        L --> S["storageBreakdown()"]
        L --> O["owner strings & pin semantics"]
        O --> F["Cache Entries / Folders"]
    end
```
Sources: [src/ui/dataManager.js:19-44](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js#L19-L44), [src/ui/dataManager.js:161-211](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js#L161-L211)

---
