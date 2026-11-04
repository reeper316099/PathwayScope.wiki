# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md)
- [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/PathwayScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)

</details>



## Purpose and Scope
This page provides precise technical definitions for domain-specific concepts, statistical methods, architecture patterns, and codebase-specific terminology used across PathwayScope. Each entry links directly to its implementing modules, functions, or configuration files.

---

## 1. Statistical and Biological Domain Terms

### Over-Representation Analysis (ORA)
A statistical approach used to determine whether predefined sets of genes (such as Reactome pathways) are associated with a subset of interest (such as an experimentally derived gene list) more frequently than expected by chance. In PathwayScope, user gene lists are submitted to Reactome's analysis service, returning statistical evaluations [CHANGELOG.md:39](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L39).
- **Implementation:** [src/core/reactomeAnalysis.js:1-80](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L1-L80), [src/core/stats.js:1-45](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L1-L45)

### False Discovery Rate (FDR)
The estimated proportion of false positive findings among all discoveries declared significant. PathwayScope applies the Benjamini-Hochberg procedure to correct raw hypergeometric p-values for multiple hypothesis testing. Significance badges and sorting rely on the corrected FDR rather than uncorrected p-values [INTERVIEW.md:11](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L11).
- **Implementation:** [src/core/stats.js:30-67](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L30-L67)

### Hypergeometric Test
An exact statistical test used to calculate the probability of observing at least $k$ successes in a sample of size $n$ drawn from a population of size $N$ containing $K$ successes. In PathwayScope, it evaluates pathway enrichment against the human background genome [INTERVIEW.md:11](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L11).
- **Implementation:** [src/core/stats.js:10-40](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L10-L40)

### Entity Ratio
The proportion of pathway participants found in the user's submitted gene list relative to the total participants in that pathway. PathwayScope computes this ratio directly on the client side from mapped identifiers rather than relying solely on server-reported ratios [INTERVIEW.md:27](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L27).
- **Implementation:** [src/core/reactomeAnalysis.js:45-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L45-L90)

### Reactome Token
A unique alphanumeric session identifier string returned asynchronously by Reactome's analysis service upon successful submission of a gene list. This token is subsequently used to retrieve enrichment results and pathway mapping overlays [INTERVIEW.md:27](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L27).
- **Implementation:** [src/core/reactomeAnalysis.js:20-65](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L20-L65)

### Lowest-Level Pathway
Leaf nodes in the Reactome hierarchical pathway tree that contain direct physical entities and reactions rather than parent container categories or sub-pathways [CHANGELOG.md:38](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L38).
- **Implementation:** [src/core/hierarchy.js:15-50](https://github.com/reeper316099/PathwayScope/blob/main/src/core/hierarchy.js#L15-L50), [src/core/reactomeContent.js:30-70](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeContent.js#L30-L70)

Sources: [CHANGELOG.md:38-39](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L38-L39), [INTERVIEW.md:11-27](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L11-L27), [src/core/reactomeAnalysis.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L1-L90), [src/core/stats.js:1-85](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L1-L85), [src/core/hierarchy.js:15-50](https://github.com/reeper316099/PathwayScope/blob/main/src/core/hierarchy.js#L15-L50)

```mermaid
graph TD
  A["UserGeneList"] --> B["reactomeAnalysis.js"]
  B --> C["ReactomeToken"]
  C --> D["stats.js"]
  D --> E["HypergeometricTest"]
  E --> F["BenjaminiHochbergCorrection"]
  F --> G["FDRAndRawPValues"]
```
*Diagram 1: Natural Language Space to Code Entity Space — Statistical Analysis Pipeline.*
Sources: [src/core/reactomeAnalysis.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L1-L90), [src/core/stats.js:1-85](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L1-L85)

---

## 2. Library and Storage Management Terms

### Ownership Tag
A metadata string attached to cached API response entries indicating which user action or primary entity (e.g., a specific gene symbol, pathway ID, or analysis session) caused the request. This ensures that shared responses are retained as long as any active owner requires them [README.md:26](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L26).
- **Implementation:** [src/core/library.js:10-45](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L10-L45), [electron/diskCache.js:20-60](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L20-L60)

### Pin / Keep
A user-controlled persistence flag assigned to a library item. When an item is pinned, its cached data snapshots are frozen, protecting them from automated stale expiration or batch cleanup operations [README.md:29](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L29).
- **Implementation:** [src/core/library.js:50-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L50-L90), [electron/diskCache.js:70-110](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L70-L110)

### Free Up Space
A maintenance action available in the desktop Home view that immediately deletes all unpinned library items and purges any underlying cached responses that lack remaining active owners [README.md:30](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L30).
- **Implementation:** [src/core/library.js:95-130](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L95-L130), [src/ui/homeView.js:40-80](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js#L40-L80), [electron/diskCache.js:115-150](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L115-L150)

### Disk Cache
A persistent, file-based caching mechanism operating in the Electron main process. It uses SHA-256 hashes of request URLs and POST bodies as keys, tracks ownership tags, and enforces size caps and TTL rules [INTERVIEW.md:4](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L4).
- **Implementation:** [electron/diskCache.js:1-120](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L1-L120), [electron/remoteFetch.js:30-80](https://github.com/reeper316099/PathwayScope/blob/main/electron/remoteFetch.js#L30-L80)

### Library Item / Folder
The core abstraction of the desktop Home view. A library item represents a distinct user lookup card with associated storage size, while folders provide hierarchical organization (up to 8 levels deep) via lightweight reference shortcuts rather than data duplication [README.md:26](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L26), [CHANGELOG.md:12](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L12).
- **Implementation:** [src/core/library.js:1-100](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L1-L100), [src/ui/homeView.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js#L1-L90)

Sources: [README.md:26-30](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L26-L30), [CHANGELOG.md:12](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L12), [INTERVIEW.md:4](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L4), [src/core/library.js:1-130](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L1-L130), [electron/diskCache.js:1-150](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L1-L150), [src/ui/homeView.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js#L1-L90)

```mermaid
graph TD
  A["UserActionLookup"] --> B["library.js"]
  B --> C["OwnershipTag"]
  C --> D["diskCache.js"]
  D --> E["PinnedSnapshot"]
  D --> F["UnpinnedItem"]
  F --> G["FreeUpSpace"]
```
*Diagram 2: Natural Language Space to Code Entity Space — Storage and Ownership Architecture.*
Sources: [src/core/library.js:1-130](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L1-L130), [electron/diskCache.js:1-150](https://github.com/reeper316099/PathwayScope/blob/main/electron/diskCache.js#L1-L150)

---

## 3. Architecture, Security, and IPC Terms

### contextBridge / window.api
The secure Electron mechanism that exposes a strictly limited set of invocation methods from the isolated renderer sandbox to the privileged main process via `window.api` [CHANGELOG.md:54](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L54).
- **Implementation:** [electron/preload.cjs:1-50](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L1-L50), [electron/ipc.js:1-60](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L1-L60), [src/core/http.js:15-60](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L15-L60)

### HttpError.kind
A structured error classification object used by the core HTTP adapter to categorize network failures (e.g., `TIMEOUT`, `RATE_LIMITED`, `OFFLINE`, `BAD_REQUEST`) for resilient UI handling [CHANGELOG.md:59](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L59).
- **Implementation:** [src/core/http.js:70-110](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L70-L110)

### Content Security Policy (CSP)
A strict security header enforced in both the web and Electron builds that disallows inline scripts, `eval()`, external style injections, and unapproved network destinations [CHANGELOG.md:54](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L54).
- **Implementation:** `electron/window.js:1-30`, [src/index.html:1-15](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L1-L15)

### ASAR (Atom Shell Archive Format)
The packaging format used by Electron to bundle application source files into a single read-only archive file within distribution builds [electron-builder.yml:1-40](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L1-L40).
- **Implementation:** [electron-builder.yml:1-40](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L1-L40)

### NSIS / AppImage / DMG
Platform-specific desktop installer and distribution formats built by electron-builder: Nullsoft Scriptable Installers for Windows (`NSIS`), self-mounting disk images for macOS (`DMG`), and portable container images for Linux (`AppImage`) [CHANGELOG.md:41](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L41).
- **Implementation:** [electron-builder.yml:20-48](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L20-L48)

Sources: [CHANGELOG.md:41-54](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L41-L54), [electron/preload.cjs:1-50](https://github.com/reeper316099/PathwayScope/blob/main/electron/preload.cjs#L1-L50), [electron/ipc.js:1-60](https://github.com/reeper316099/PathwayScope/blob/main/electron/ipc.js#L1-L60), [src/core/http.js:15-110](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L15-L110), [electron-builder.yml:1-80](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L1-L80)

---

## 4. Testing and Execution Modes

### Hermetic Test
An automated unit or end-to-end test that executes entirely offline using pre-recorded JSON fixture responses, ensuring deterministic results without external network dependencies [INTERVIEW.md:35](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L35).
- **Implementation:** `tests/e2e/web/app.spec.js:1-30`, [tests/fixtures](https://github.com/reeper316099/PathwayScope/blob/main/tests/fixtures)

### PW_BLOCK_LIVE
A test environment control flag utilized by Playwright end-to-end test suites to intercept and block accidental live network requests, verifying that hermetic execution paths function correctly [README.md:49](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L49).
- **Implementation:** `tests/e2e/support.js:1-25`

### PS_PACKAGED_APP
An environment indicator used in test suites and main process bootstrapping to detect when the application is running from a fully assembled production bundle rather than an unpacked development workspace.
- **Implementation:** [electron/main.js:1-40](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L1-L40), `tests/e2e/packaged/app.spec.js:1-20`

Sources: [README.md:49](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L49), [INTERVIEW.md:35](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L35), `tests/e2e/support.js:1-25`, `tests/e2e/packaged/app.spec.js:1-20`, [electron/main.js:1-40](https://github.com/reeper316099/PathwayScope/blob/main/electron/main.js#L1-L40)
