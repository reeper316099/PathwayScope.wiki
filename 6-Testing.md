# Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml)
- [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)
- [playwright.config.js](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js)
- [src/ui/cards.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/cards.js)
- [vite.config.js](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js)

</details>



## Purpose and Scope

The testing strategy in PathwayScope ensures stability and correctness across both web browser deployments and the Go/Wails desktop application. The test suite combines fast, hermetic unit tests with comprehensive end-to-end (E2E) flows across JavaScript and Go components, supported by recorded API fixtures and automated visual documentation generation.

As a parent page, this section provides a high-level overview of the testing infrastructure, frameworks, and execution modes. Detailed breakdowns of test suites, mock fixtures, runner configurations, and screenshot pipelines are maintained in the respective child pages.

Sources: [package.json:25-45](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L25-L45), [package.json:25-45](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L25-L45), [playwright.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L44), [playwright.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L44), [.github/workflows/ci.yml:13-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L13-L103), [.github/workflows/ci.yml:13-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L13-L103)

---

## 6.1 JS Unit Tests and Fixtures

JavaScript unit testing is powered by Vitest, focusing on individual modules within [src/core](https://github.com/reeper316099/PathwayScope/blob/main/src/core) [vite.config.js:53-57](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L53-L57). These tests execute in a mocked environment without requiring active network connectivity to external bioinformatics services. 

To ensure deterministic execution and robust test coverage, unit tests consume pre-recorded JSON fixtures representing authentic responses from Reactome, UniProt, and NCBI endpoints. For details on suite organization, execution commands, and data layer coverage expectations, see [JS Unit Tests and Fixtures](6.1-JS-Unit-Tests-and-Fixtures).

Title: JS Unit Testing and Fixture Architecture
```mermaid
graph TD
    VitestConfig["vite.config.js"] -->|configures| VitestRunner["Vitest tests/unit/**/*.test.js"]
    VitestRunner -->|imports| CoreModules["src/core/"]
    VitestRunner -->|consumes| JsonFixtures["tests/fixtures/"]
    
    classDef default fill:none,stroke:#000,stroke-width:2px;
```
*Figure 6.1: Vitest runner configuration mapping core modules to static JSON fixtures.*

Sources: [vite.config.js:53-57](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L53-L57), [vite.config.js:53-57](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L53-L57)

---

## 6.2 End-to-End Tests (Web and Go)

End-to-end testing is orchestrated via Playwright, covering browser-based web builds (`web`) and desktop app verification against the Go backend (`go` and `go-webkit`) [playwright.config.js:21-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L21-L44). The test suite validates user interactions, view routing, gene list parsing, and enrichment pipelines.

A key capability of the E2E architecture is hermetic execution via the `PW_BLOCK_LIVE` environment variable, which rewrites host resolution rules for external services to `127.0.0.1` [playwright.config.js:6-11](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L6-L11). Desktop tests execute against the Go test server ([go/cmd/e2eserver](https://github.com/reeper316099/PathwayScope/blob/main/go/cmd/e2eserver)) [.github/workflows/ci.yml:69-74](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L69-L74). For configuration details, helper utilities in [tests/e2e/support](https://github.com/reeper316099/PathwayScope/blob/main/tests/e2e/support), and feature specs, see [End-to-End Tests (Web and Go)](6.2-End-to-End-Tests-Web-and-Go).

Title: Playwright E2E Project Architecture
```mermaid
graph TD
    PlaywrightConfig["playwright.config.js"] -->|defines| ProjectWeb["Project web"]
    PlaywrightConfig -->|defines| ProjectGo["Project go"]
    PlaywrightConfig -->|defines| ProjectGoWebkit["Project go-webkit"]
    ProjectGo -->|requests| E2EServer["go/cmd/e2eserver"]
    ProjectWeb -->|applies| HermeticBlocker["PW_BLOCK_LIVE"]
    
    classDef default fill:none,stroke:#000,stroke-width:2px;
```
*Figure 6.2: Playwright configuration routing test projects to web previews and the Go test server.*

Sources: [playwright.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L44), [playwright.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L44), [.github/workflows/ci.yml:71-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L71-L103), [.github/workflows/ci.yml:71-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L71-L103)

---

## 6.3 Go Test Infrastructure

The Go desktop backend maintains its own test infrastructure under `go/internal/...` and `go/cmd/...` [.github/workflows/ci.yml:48-68](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L48-L68). These tests execute with the Go race detector enabled (`go test -race`) [.github/workflows/ci.yml:67-67](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L67) to ensure thread-safety across concurrent cache operations and HTTP rate limiting.

Go unit testing utilizes local TLS fixtures via `testutil/tlsserver` and `fixturetls`, alongside recorded API payloads used by `cmd/e2eserver` to guarantee byte-exact parity with frontend expectations. For details on Go test suites and test servers, see [Go Test Infrastructure](6.3-Go-Test-Infrastructure).

Sources: [.github/workflows/ci.yml:48-68](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L48-L68), [.github/workflows/ci.yml:48-68](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L48-L68)

---

## 6.4 Screenshot Generation and Visual Docs

To maintain synchronized visual documentation and verify layout integrity across various form factors and color themes, PathwayScope includes automated screenshot generation suites driven by Playwright (`screenshots.spec.js`). 

These tests capture rendered views of the application across web desktop, mobile viewports, and desktop app themes, producing asset outputs stored in [docs/screenshots](https://github.com/reeper316099/PathwayScope/blob/main/docs/screenshots). For details on screenshot specifications and layout validation rules, see [Screenshot Generation and Visual Docs](6.4-Screenshot-Generation-and-Visual-Docs).

Sources: [playwright.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L44), [playwright.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L44)

---
