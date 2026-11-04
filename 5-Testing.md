# Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [package-lock.json](https://github.com/reeper316099/PathwayScope/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/PathwayScope/blob/main/package.json)
- [playwright.config.js](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js)

</details>



## Purpose and Scope

The testing strategy in PathwayScope ensures stability and correctness across both browser-based web deployments and desktop Electron environments. The test suite combines fast, hermetic unit tests with comprehensive end-to-end (E2E) flows and automated visual documentation generation. 

As a parent page, this section provides a high-level overview of the testing infrastructure, frameworks, and execution modes. Detailed breakdowns of test suites, mock fixtures, and runner configurations are maintained in the respective child pages.

Sources: [package.json:25-45](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L25-L45), [package.json:25-45](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L25-L45), [playwright.config.js:1-42](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L42), [playwright.config.js:1-42](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L42)

---

## 5.1 Unit Tests and Fixtures

Unit testing in PathwayScope is powered by Vitest, focusing on individual modules within the core data processing layers, utility functions, and parsers. These tests run in a simulated or mocked environment without requiring active network connectivity to external bioinformatics portals.

To ensure deterministic execution and robust test coverage, unit tests rely on pre-recorded JSON fixtures representing authentic responses from the Reactome, UniProt, and NCBI APIs. For details on suite organization, execution commands, and fixture management, see [Unit Tests and Fixtures](5.1-Unit-Tests-and-Fixtures).

```mermaid
graph TD
    A["UnitTestRunner"] -->|executes| B["VitestSuite"]
    B -->|tests| C["CoreModules"]
    B -->|consumes| D["JSONFixtures"]
    
    classDef default fill:none,stroke:#000,stroke-width:2px;
```
*Figure 5.1: Unit testing workflow using Vitest and static API response fixtures.*

Sources: [package.json:35-36](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L35-L36), [package.json:35-36](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L35-L36)

---

## 5.2 End-to-End Tests

End-to-end testing is orchestrated via Playwright, covering three primary project targets: web browser builds, Electron desktop application binaries, and fully packaged production builds [playwright.config.js:21-34](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L21-L34). The test suite validates user interactions, view routing, gene list parsing, and enrichment analysis pipelines across realistic application runtimes.

A key capability of the E2E architecture is hermetic execution via the `PW_BLOCK_LIVE` environment variable, which rewrites host resolution rules for external services like Reactome and UniProt to `127.0.0.1` [playwright.config.js:6-11](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L6-L11). This guarantees that tests can execute offline or in isolated CI environments without flakiness from public API rate-limiting. For configuration details, helper utilities, and feature specs, see [End-to-End Tests](5.2-End-to-End-Tests).

```mermaid
graph TD
    A["PlaywrightConfig<br/>playwright.config.js"] -->|configures| B["WebProject<br/>web"]
    A -->|configures| C["ElectronProject<br/>electron"]
    A -->|configures| D["PackagedProject<br/>packaged"]
    A -->|applies| E["HostBlocker<br/>PW_BLOCK_LIVE"]
    
    classDef default fill:none,stroke:#000,stroke-width:2px;
```
*Figure 5.2: Playwright test architecture mapping project targets and hermetic network routing.*

Sources: [playwright.config.js:1-42](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L42), [playwright.config.js:1-42](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L42)

---

## 5.3 Screenshot Generation and Visual Docs

To maintain synchronized visual documentation and verify layout integrity across various form factors and color themes, PathwayScope includes automated screenshot generation suites. These tests capture rendered views of the application under web desktop, mobile viewports, and native Electron themes.

The resulting assets populate the project's documentation directories, serving as visual verification for pull requests and releases. For details on screenshot specifications and output asset organization, see [Screenshot Generation and Visual Docs](5.3-Screenshot-Generation-and-Visual-Docs).

Sources: [package.json:25-45](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L25-L45), [package.json:25-45](https://github.com/reeper316099/PathwayScope/blob/main/package.json#L25-L45), [playwright.config.js:1-42](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L42), [playwright.config.js:1-42](https://github.com/reeper316099/PathwayScope/blob/main/playwright.config.js#L1-L42)

---
