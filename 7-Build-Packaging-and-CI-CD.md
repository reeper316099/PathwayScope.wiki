# Build, Packaging and CI/CD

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

This page provides a high-level overview of the build pipelines, Go/Wails desktop packaging configurations, and GitHub Actions continuous integration and delivery workflows used in PathwayScope. PathwayScope utilizes Vite for bundling the web application [vite.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L1-L44) and Wails with Go for packaging the desktop application [docs/ARCHITECTURE.md:11-12](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L11-L12).

As a parent page, this section summarizes the overall architecture of the build and release process. For detailed technical information, see the child pages:
- [Web Build Tooling and Code Quality](7.1-Web-Build-Tooling-and-Code-Quality)
- [Desktop Packaging, Icons and Platform Assets](7.2-Desktop-Packaging-Icons-and-Platform-Assets)
- [CI, Pages Deploy and Release Workflows](7.3-CI-Pages-Deploy-and-Release-Workflows)

Sources: [vite.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L1-L44), [docs/ARCHITECTURE.md:5-13](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L5-L13), [.github/workflows/ci.yml:1-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L1-L103)

---

## 7.1 Web Build Tooling and Code Quality

PathwayScope utilizes Vite for fast bundling and production output generation, supporting both direct browser deployments and embedding within the Go desktop application via `go run ./tools/prepare` [vite.config.js:1-44](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L1-L44), [docs/ARCHITECTURE.md:11-12](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L11-L12). Code quality, linting, and formatting rules are strictly enforced using ESLint and Prettier configurations [.github/workflows/ci.yml:23-26](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L23-L26).

```mermaid
graph TD
    subgraph "Vite Build & Quality"
        VC["vite.config.js"] -->|Builds ES2022| DIST["dist/"]
        CI[".github/workflows/ci.yml"] -->|Runs npm run lint & prettier| SRC["src/"]
    end
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.1: Vite build tooling and code quality validation structure.*

For detailed information on configuration modes, CSP injection plugins, base paths, and quality checks, see [Web Build Tooling and Code Quality](7.1-Web-Build-Tooling-and-Code-Quality).

Sources: [vite.config.js:1-58](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L1-L58), [.github/workflows/ci.yml:23-26](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L23-L26)

---

## 7.2 Desktop Packaging, Icons and Platform Assets

Desktop binaries and multi-platform installers are generated using the Wails framework (`wails.json`) combined with platform-specific packaging scripts [.github/workflows/release.yml:57-116](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L57-L116). The build process targets macOS (universal binaries), Windows (NSIS installers and portable zips), and Linux (AppImages and debian packages) with supporting platform icons, desktop files, and property lists [.github/workflows/release.yml:89-116](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L89-L116).

```mermaid
graph TD
    subgraph "Wails Desktop Packaging Pipeline"
        WJ["wails.json"] -->|Configures| WB["wails build"]
        WB -->|Targets macOS| PMAC["scripts/package-macos.sh"]
        WB -->|Targets Linux| PLIN["scripts/package-linux.sh"]
        WB -->|Targets Windows| WIN["NSIS Installer & Portable ZIP"]
    end
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.2: Desktop packaging and release asset generation pipeline.*

For detailed information on Wails configuration, native asset structures, app identity, ad-hoc signing, and packaging scripts, see [Desktop Packaging, Icons and Platform Assets](7.2-Desktop-Packaging-Icons-and-Platform-Assets).

Sources: [.github/workflows/release.yml:57-116](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L57-L116), [docs/ARCHITECTURE.md:11-13](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L11-L13)

---

## 7.3 CI, Pages Deploy and Release Workflows

Automated workflows in [.github/workflows](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows) manage continuous integration, testing, and multi-platform release distribution [.github/workflows/ci.yml:1-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L1-L103), [.github/workflows/release.yml:1-158](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L1-L158). The CI pipeline validates formatting, unit tests, and headless end-to-end tests for both web and Go backend integration `._github/workflows/ci.yml:13-104`. The release workflow performs matrix builds across operating systems, runs local smoke tests, and publishes archives with SHA256 cryptographic checksums [.github/workflows/release.yml:26-158](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L26-L158).

```mermaid
graph TD
    subgraph "GitHub Actions Pipelines"
        CI[".github/workflows/ci.yml"] -->|Test, Lint, Go/E2E jobs| PR["Pull Requests & Push"]
        REL[".github/workflows/release.yml"] -->|Matrix Build & SHA256SUMS| GHR["GitHub Releases"]
    end
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.3: GitHub Actions continuous integration and release workflow architecture.*

For detailed information on workflow steps, matrix builds, smoke testing, and artifact publishing, see [CI, Pages Deploy and Release Workflows](7.3-CI-Pages-Deploy-and-Release-Workflows).

Sources: [.github/workflows/ci.yml:1-103](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L1-L103), [.github/workflows/release.yml:1-158](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L1-L158)

---
