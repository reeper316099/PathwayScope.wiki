# The Electron-to-Go Migration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/PLAN.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md)
- [docs/go-port/bench/js-baseline-startup.json](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/bench/js-baseline-startup.json)
- [docs/go-port/bench/js-startup-bench.mjs](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/bench/js-startup-bench.mjs)
- [docs/go-port/phase-0-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-0-report.md)
- [docs/go-port/phase-6-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md)
- [go/README.md](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md)

</details>



The purpose of this page is to provide a high-level overview of the architectural transition from an Electron/Node desktop stack to a Go and Wails-based native desktop application ([go/README.md:1-3](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L1-L3), [docs/go-port/PLAN.md:1-4](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md#L1-L4)). This migration replaced bundled Chromium and Node runtimes with native OS web views and a high-performance Go backend while preserving the vanilla JavaScript/HTML/CSS frontend [docs/go-port/PLAN.md:9-27](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md#L9-L27).

Sources:
- [go/README.md:1-15](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L1-L15)
- [docs/go-port/PLAN.md:1-43](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md#L1-L43)

---

## 5.1 Migration Plan and Phase Reports

The migration was executed across an eight-phase plan (Phases 0 through 7) tracked in [docs/go-port/PLAN.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md) and detailed in individual per-phase reports ([docs/go-port/phase-0-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-0-report.md) through [docs/go-port/phase-7-report.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-7-report.md)) [go/README.md:3-15](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L3-L15). The plan systematically transitioned pure domain logic, system services, API clients, the Wails shell, frontend asset preparation, and packaging, culminating in the complete removal of Electron and Node runtime dependencies [go/README.md:7-15](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L7-L15).

```mermaid
graph TD
    sub_Phase0["Phase 0: Baseline & Plan"] --> sub_Phase1["Phase 1: Pure Logic (go/internal/stats)"]
    sub_Phase1 --> sub_Phase2["Phase 2: Services (go/internal/diskcache)"]
    sub_Phase2 --> sub_Phase3["Phase 3: API Clients (go/internal/reactome)"]
    sub_Phase3 --> sub_Phase4["Phase 4: Wails Shell (go/main.go)"]
    sub_Phase4 --> sub_Phase5["Phase 5: No-Node Frontend (go/tools/prepare)"]
    sub_Phase5 --> sub_Phase6["Phase 6: Packaging & CI (package-macos.sh)"]
    sub_Phase6 --> sub_Phase7["Phase 7: Cutover & Cleanup"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 5.1: The eight-phase migration trajectory leading from baseline measurements to complete Electron removal.*

For detailed phase breakdowns, risk analyses, and verification strategies, see [Migration Plan and Phase Reports](5.1-Migration-Plan-and-Phase-Reports).

Sources:
- [go/README.md:3-15](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L3-L15)
- [docs/go-port/PLAN.md:29-43](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md#L29-L43)

---

## 5.2 Vector-Based Parity Testing

To guarantee that the Go port reproduces the exact behavior of the original JavaScript data layer, the project relies on vector-based parity testing [go/README.md:38-40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L38-L40). Scripts such as `go/tools/gen-vectors.mjs` execute original JS modules in [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) against thousands of seeded random inputs and hand-crafted edge cases, writing the outputs into [go/testdata/vectors](https://github.com/reeper316099/PathwayScope/blob/main/go/testdata/vectors) [go/README.md:34-40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L34-L40). Go unit tests read these recorded files to verify byte-exact parity for strings, numbers, sorting order, and error formats [go/README.md:38-40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L38-L40).

```mermaid
graph LR
    JS["src/core/*.js"] -->|tools/gen-vectors.mjs| VEC["go/testdata/vectors"]
    VEC -->|testutil/tlsserver| GOTECH["go/internal/..."]
    GOTECH -->|Byte-Exact Assert| GOTEST["go test ./..."]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 5.2: Vector generation and verification workflow ensuring functional parity between JS and Go data layers.*

For a comprehensive explanation of recording tools and replay test suites, see [Vector-Based Parity Testing](5.2-Vector-Based-Parity-Testing).

Sources:
- [go/README.md:34-40](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L34-L40)
- [docs/go-port/PLAN.md:36-38](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/PLAN.md#L36-L38)

---

## 5.3 Benchmarks: Size, Memory and Startup

The migration produced dramatic improvements in binary footprint, installer weight, and system resource consumption by eliminating the ~250 MB Electron framework [docs/go-port/phase-0-report.md:19-20](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-0-report.md#L19-L20). Automated benchmark harnesses—including [docs/go-port/bench/js-startup-bench.mjs](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/bench/js-startup-bench.mjs), `bench-launch.py`, and Go native benchmark suites—measure installer sizes, resident set size (RSS), physical footprint (`footprint_mb`), and application launch latencies against historical baselines [go/README.md:29-30](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L29-L30).

For detailed statistical comparisons, measurement tooling configurations, and final performance numbers across platforms, see [Benchmarks: Size, Memory and Startup](5.3-Benchmarks-Size-Memory-and-Startup).

Sources:
- [go/README.md:29-30](https://github.com/reeper316099/PathwayScope/blob/main/go/README.md#L29-L30)
- [docs/go-port/phase-0-report.md:11-36](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-0-report.md#L11-L36)
- [docs/go-port/phase-6-report.md:13-29](https://github.com/reeper316099/PathwayScope/blob/main/docs/go-port/phase-6-report.md#L13-L29)

---
