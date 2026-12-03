# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md)
- [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/PathwayScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)
- [docs/go-port/phase-6-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md)
- [go/README.md](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md)
- [go/wails.json](https://github.com/reeper316099/PathwayScope/blob/main/go/wails.json)
- [package-lock.json](https://github.com/reeper316099/PathwayScope/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/PathwayScope/blob/main/package.json)
- [vite.config.js](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js)

</details>



## Purpose and Scope
This page provides precise technical definitions for domain-specific concepts, statistical methods, architecture patterns, and codebase-specific terminology used across PathwayScope. Following the Phase 7 migration from Electron to Go + Wails [CHANGELOG.md:15](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15), terms reflect the current Go desktop backend and shared vanilla JavaScript frontend architecture [docs/ARCHITECTURE.md:1](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L1). Each entry links directly to its implementing modules, functions, or configuration files.

---

## 1. Statistical and Biological Domain Terms

### Over-Representation Analysis (ORA)
A statistical approach used to determine whether predefined sets of genes (such as Reactome pathways) are associated with a subset of interest (such as an experimentally derived gene list) more frequently than expected by chance. In PathwayScope, user gene lists are submitted to Reactome's analysis service, returning statistical evaluations [CHANGELOG.md:59](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L59).
- **Implementation:** [src/core/reactomeAnalysis.js:1-80](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L1-L80), [src/core/stats.js:1-45](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L1-L45), [go/internal/reactome/analysis.go:1-100](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/reactome/analysis.go#L1-L100), [go/internal/stats/stats.go:1-50](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/stats/stats.go#L1-L50)

### False Discovery Rate (FDR)
The estimated proportion of false positive findings among all discoveries declared significant. PathwayScope applies the Benjamini-Hochberg procedure to correct raw hypergeometric p-values for multiple hypothesis testing. Significance badges and sorting rely on the corrected FDR rather than uncorrected p-values [INTERVIEW.md:11](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L11).
- **Implementation:** [src/core/stats.js:30-67](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L30-L67), [go/internal/stats/stats.go:30-75](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/stats/stats.go#L30-L75)

### Hypergeometric Test
An exact statistical test used to calculate the probability of observing at least $k$ successes in a sample of size $n$ drawn from a population of size $N$ containing $K$ successes. In PathwayScope, it evaluates pathway enrichment against the human background genome [INTERVIEW.md:11](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L11).
- **Implementation:** [src/core/stats.js:10-40](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L10-L40), [go/internal/stats/stats.go:10-40](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/stats/stats.go#L10-L40)

### Entity Ratio
The proportion of pathway participants found in the user's submitted gene list relative to the total participants in that pathway. PathwayScope computes this ratio directly on the client side from mapped identifiers rather than relying solely on server-reported ratios [INTERVIEW.md:27](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L27).
- **Implementation:** [src/core/reactomeAnalysis.js:45-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L45-L90), [go/internal/reactome/analysis.go:50-110](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/reactome/analysis.go#L50-L110)

### Reactome Token
A unique alphanumeric session identifier string returned asynchronously by Reactome's analysis service upon successful submission of a gene list. This token is subsequently used to retrieve enrichment results and pathway mapping overlays [INTERVIEW.md:27](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L27).
- **Implementation:** [src/core/reactomeAnalysis.js:20-65](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L20-L65), [go/internal/reactome/analysis.go:20-60](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/reactome/analysis.go#L20-L60)

### Lowest-Level Pathway
Leaf nodes in the Reactome hierarchical pathway tree that contain direct physical entities and reactions rather than parent container categories or sub-pathways [CHANGELOG.md:58](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L58).
- **Implementation:** [src/core/hierarchy.js:15-50](https://github.com/reeper316099/PathwayScope/blob/main/src/core/hierarchy.js#L15-L50), [src/core/reactomeContent.js:30-70](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeContent.js#L30-L70), [go/internal/hierarchy/hierarchy.go:1-60](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/hierarchy/hierarchy.go#L1-L60)

Sources: [CHANGELOG.md:58-59](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L58-L59), [INTERVIEW.md:11-27](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L11-L27), [src/core/reactomeAnalysis.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/reactomeAnalysis.js#L1-L90), [src/core/stats.js:1-85](https://github.com/reeper316099/PathwayScope/blob/main/src/core/stats.js#L1-L85), [src/core/hierarchy.js:15-50](https://github.com/reeper316099/PathwayScope/blob/main/src/core/hierarchy.js#L15-L50), [go/internal/stats/stats.go:1-75](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/stats/stats.go#L1-L75), [go/internal/reactome/analysis.go:1-110](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/reactome/analysis.go#L1-L110)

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

## 2. Library, Ownership, and Storage Terms

### Owner Tag
A metadata string attached to cached API response entries indicating which user action or primary entity (e.g., a specific gene symbol, pathway ID, or analysis session) caused the request. This ensures that shared responses are retained as long as any active owner requires them [README.md:25](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L25).
- **Implementation:** [src/core/library.js:10-45](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L10-L45), [go/internal/library/library.go:1-50](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L1-L50), [go/internal/diskcache/diskcache.go:20-60](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L20-L60)

### Shared / Unsorted Data
Cached assets or hierarchy databases (such as the ~3.9 MB Reactome pathway hierarchy) that are utilized across multiple independent user lookups rather than belonging to a single specific owner item, or items not yet sorted into user folders [CHANGELOG.md:31](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L31).
- **Implementation:** [src/core/library.js:40-80](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L40-L80), [go/internal/library/library.go:30-70](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L30-L70)

### Pin / Keep
A user-controlled persistence flag assigned to a library item. When an item is pinned, its cached data snapshots are frozen, protecting them from automated stale expiration or batch cleanup operations [README.md:28](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L28).
- **Implementation:** [src/core/library.js:50-90](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L50-L90), [go/internal/library/library.go:60-100](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L60-L100), [go/internal/diskcache/diskcache.go:70-110](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L70-L110)

### Free Up Space
A maintenance action available in the desktop Home view that immediately deletes all unpinned library items and purges any underlying cached responses that lack remaining active owners [README.md:29](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L29).
- **Implementation:** [src/core/library.js:95-130](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L95-L130), [src/ui/homeView.js:40-80](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js#L40-L80), [go/internal/library/library.go:110-150](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L110-L150), [go/internal/diskcache/diskcache.go:115-150](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L115-L150)

### AdoptStoredData
A data migration utility function executed during initial startup of the Go desktop app to import existing browser local storage or legacy Electron cache models into the new Go library structure [CHANGELOG.md:15](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15), [docs/go-port/phase-6-report.md:10](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md#L10).
- **Implementation:** [src/core/library.js:140-180](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L140-L180), [go/internal/library/library.go:160-210](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L160-L210)

### Pins.state
A persistent state file stored within the desktop application's data directory that tracks which cache keys and library items are currently pinned by the user [go/README.md:34](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L34).
- **Implementation:** [go/internal/diskcache/diskcache.go:40-85](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L40-L85)

### Library Item / Folder
The core abstraction of the desktop Home view. A library item represents a distinct user lookup card with associated storage size, while folders provide hierarchical organization (up to 8 levels deep) via lightweight reference shortcuts rather than data duplication [README.md:26](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L26), [CHANGELOG.md:32](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L32).
- **Implementation:** [src/core/library.js:1-100](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L1-L100), [src/ui/homeView.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js#L1-L90), [go/internal/library/library.go:1-120](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L1-L120)

### Disk Cache
A persistent, file-based caching mechanism operating in the Go backend. It uses SHA-256 hashes of request URLs and POST bodies as keys, tracks ownership tags and pins, and enforces size caps and TTL rules [INTERVIEW.md:4](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L4), [go/README.md:34](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L34).
- **Implementation:** [go/internal/diskcache/diskcache.go:1-150](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L1-L150), [go/internal/fetch/fetch.go:30-80](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/fetch/fetch.go#L30-L80)

Sources: [README.md:25-29](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L25-L29), [CHANGELOG.md:15-32](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15-L32), [INTERVIEW.md:4](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L4), [go/README.md:34](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L34), [docs/go-port/phase-6-report.md:10](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md#L10), [src/core/library.js:1-180](https://github.com/reeper316099/PathwayScope/blob/main/src/core/library.js#L1-L180), [go/internal/library/library.go:1-210](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L1-L210), [go/internal/diskcache/diskcache.go:1-150](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L1-L150), [src/ui/homeView.js:1-90](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js#L1-L90)

```mermaid
graph TD
  A["UserActionLookup"] --> B["library.go"]
  B --> C["OwnerTag"]
  C --> D["diskcache.go"]
  D --> E["PinnedSnapshot"]
  D --> F["UnpinnedItem"]
  F --> G["FreeUpSpace"]
```
*Diagram 2: Natural Language Space to Code Entity Space — Storage and Ownership Architecture.*
Sources: [go/internal/library/library.go:1-210](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/library/library.go#L1-L210), [go/internal/diskcache/diskcache.go:1-150](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/diskcache/diskcache.go#L1-L150)

---

## 3. Desktop Architecture, Security, and Bridge Terms

### Wails
The desktop application framework used to wrap the vanilla JavaScript frontend with a native Go backend shell, replacing Electron in version 0.3.0 [CHANGELOG.md:15](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15), [go/README.md:1](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L1).
- **Implementation:** [go/main.go:1-80](https://github.com/reeper316099/PathwayScope/blob/main/go/main.go#L1-L80), [go/wails.json:1-16](https://github.com/reeper316099/PathwayScope/blob/main/go/wails.json#L1-L16)

### Bridge / window.api
The secure API exposure mechanism that provides the sandboxed frontend with a frozen JavaScript object (`window.api`) containing narrow backend invocation methods (nine functions total) [CHANGELOG.md:45](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L45), `[go/README.md:31](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L31)`.
- **Implementation:** [go/frontend/bridge.js:1-40](https://github.com/reeper316099/PathwayScope/blob/main/go/frontend/bridge.js#L1-L40), [go/internal/desktop/bridge.go:1-68](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/desktop/bridge.go#L1-L68), [src/core/http.js:15-60](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js#L15-L60)

### CheckBridgeScript
A security validation routine that verifies the integrity and expected hash of the frontend bridge script embedded in the Wails build before initializing execution [go/README.md:31](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L31).
- **Implementation:** [go/internal/desktop/bridge.go:30-68](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/desktop/bridge.go#L30-L68)

### Content Security Policy (CSP)
A strict security header enforced in both the web and desktop builds that disallows inline scripts, `eval()`, external style injections, and unapproved network destinations [CHANGELOG.md:74](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L74), `[vite.config.js:9-22](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L9-L22)`.
- **Implementation:** [go/internal/desktop/csp.go:1-21](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/desktop/csp.go#L1-L21), [vite.config.js:9-37](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L9-L37)

### Allowlist
A security rule set enforced by the Go backend restricting outgoing network requests strictly to permitted HTTPS domains (Reactome, UniProt, NCBI) and valid methods (GET/POST) [CHANGELOG.md:75](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L75).
- **Implementation:** [go/internal/allowlist/allowlist.go:1-47](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/allowlist/allowlist.go#L1-L47), [go/internal/validate/validate.go:1-40](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/validate/validate.go#L1-L40)

### Footprint / RSS
The resident set size (RSS) and memory footprint metrics demonstrating that the Go + Wails desktop build consumes roughly half the memory and is 10x to 20x smaller in binary size compared to the legacy Electron release [CHANGELOG.md:15](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15).
- **Implementation:** [docs/go-port/bench](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/bench), [CHANGELOG.md:15-16](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15-L16)

Sources: [CHANGELOG.md:15-75](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L15-L75), [go/README.md:1-31](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L1-L31), [go/wails.json:1-16](https://github.com/reeper316099/PathwayScope/blob/main/go/wails.json#L1-L16), [go/internal/desktop/bridge.go:1-90](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/desktop/bridge.go#L1-L90), [go/frontend/bridge.js:1-40](https://github.com/reeper316099/PathwayScope/blob/main/go/frontend/bridge.js#L1-L40), [go/internal/allowlist/allowlist.go:1-50](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/allowlist/allowlist.go#L1-L50), [vite.config.js:9-37](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L9-L37)

---

## 4. Testing, Validation, and Packaging Terms

### Hermetic Test
An automated unit or end-to-end test that executes entirely offline using pre-recorded JSON fixture responses, ensuring deterministic results without external network dependencies [INTERVIEW.md:35](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L35).
- **Implementation:** `tests/e2e/web/app.spec.js:1-30`, [tests/fixtures](https://github.com/reeper316099/PathwayScope/blob/main/tests/fixtures), [go/internal/testutil/testutil.go:1-40](https://github.com/reeper316099/PathwayScope/blob/main/go/internal/testutil/testutil.go#L1-L40)

### PW_BLOCK_LIVE
A test environment control flag utilized by Playwright end-to-end test suites to intercept and block accidental live network requests, verifying that hermetic execution paths function correctly [README.md:40](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L40).
- **Implementation:** `tests/e2e/support.js:1-25`, [package.json:32-33](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L32-L33)

### Vectors / Parity Testing
A rigorous verification mechanism where original JavaScript module outputs on thousands of inputs (edge cases and seeded random sets) are recorded in `testdata/vectors` and replayed against Go backend packages to guarantee byte-exact parity [go/README.md:40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L40).
- **Implementation:** [go/testdata/vectors](https://github.com/reeper316099/PathwayScope/blob/main/go/testdata/vectors), `go/tools/gen-vectors.mjs:1-60`

### NSIS / DMG / AppImage
Platform-specific desktop installer and distribution formats built for release: Nullsoft Scriptable Installers (`NSIS`) for Windows, universal disk images (`DMG`) for macOS, and containerized packages (`AppImage` / `.deb`) for Linux [CHANGELOG.md:61](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L61), `[docs/go-port/phase-6-report.md:7](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md#L7)`.
- **Implementation:** [go/scripts/package-macos.sh:1-23](https://github.com/reeper316099/PathwayScope/blob/main/go/scripts/package-macos.sh#L1-L23), [go/scripts/package-linux.sh:1-50](https://github.com/reeper316099/PathwayScope/blob/main/go/scripts/package-linux.sh#L1-L50), [go/wails.json:1-16](https://github.com/reeper316099/PathwayScope/blob/main/go/wails.json#L1-L16)

Sources: [README.md:40](https://github.com/reeper316099/PathwayScope/blob/main/README.md#L40), [CHANGELOG.md:61](https://github.com/reeper316099/PathwayScope/blob/main/CHANGELOG.md#L61), [INTERVIEW.md:35](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md#L35), [go/README.md:40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L40), [docs/go-port/phase-6-report.md:7](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md#L7), `tests/e2e/support.js:1-25`, [package.json:32-33](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L32-L33), `go/tools/gen-vectors.mjs:1-60`

```mermaid
graph TD
  A["gen-vectors.mjs"] --> B["src/core modules"]
  B --> C["testdata/vectors"]
  C --> D["Go Unit Tests"]
  D --> E["ByteExactParityValidation"]
```
*Diagram 3: Natural Language Space to Code Entity Space — Parity Testing Architecture.*
Sources: [go/README.md:40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L40), `go/tools/gen-vectors.mjs:1-60`, [go/testdata/vectors](https://github.com/reeper316099/PathwayScope/blob/main/go/testdata/vectors)
