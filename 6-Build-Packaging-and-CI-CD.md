# Build, Packaging and CI/CD

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml)
- [.github/workflows/pages.yml](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/pages.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml)
- [LICENSE](https://github.com/reeper316099/PathwayScope/blob/main/LICENSE)
- [electron-builder.yml](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml)

</details>



## Purpose and Scope

This page provides a high-level overview of the build pipelines, desktop packaging configurations, and GitHub Actions continuous integration and delivery workflows used in PathwayScope. PathwayScope is built with Vite, packaged for desktop via Electron-Builder, and deployed automatically to GitHub Pages and GitHub Releases.

As a parent page, this section summarizes the overall architecture of the build and release process. For detailed technical information, see the child pages:
- [Build Tooling and Code Quality](6.1-Build-Tooling-and-Code-Quality)
- [Desktop Packaging and Icons](6.2-Desktop-Packaging-and-Icons)
- [CI, Pages Deploy and Release Workflows](6.3-CI-Pages-Deploy-and-Release-Workflows)

Sources: [.github/workflows/ci.yml:1-44](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L1-L44), [electron-builder.yml:1-48](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L1-L48), [.github/workflows/release.yml:1-74](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L1-L74), [.github/workflows/pages.yml:1-43](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/pages.yml#L1-L43)

---

## 6.1 Build Tooling and Code Quality

PathwayScope utilizes Vite for fast bundling and hot module replacement, alongside ESLint and Prettier for strict code quality enforcement [.github/workflows/ci.yml:23-26](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L23-L26). The build tooling supports distinct modes for web deployment (relative paths for GitHub Pages) and Electron packaging.

```mermaid
graph TD
    subgraph "Build Tooling & Quality"
        VC["vite.config.js"] -->|Builds| DIST["dist/"]
        LC["eslint.config.js"] -->|Lints| SRC["src/"]
        PC[".prettierignore"] -->|Formats| SRC
    end
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 6.1: Build tooling and code quality configuration structure.*

For details on configuration modes, rule sets, and formatting checks, see [Build Tooling and Code Quality](6.1-Build-Tooling-and-Code-Quality).

Sources: [.github/workflows/ci.yml:23-26](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L23-L26)

---

## 6.2 Desktop Packaging and Icons

Desktop binaries and installers are generated using `electron-builder` ([electron-builder.yml](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml)). The packaging process targets multiple platforms (Windows, macOS, and Linux) with specific formats including NSIS installers, portable executables, DMG disk images, AppImages, and Debian packages [electron-builder.yml:22-48](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L22-L48). Ad-hoc code signing is handled post-pack via custom scripts [electron-builder.yml:14](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L14).

```mermaid
graph TD
    subgraph "Electron Builder Pipeline"
        EB["electron-builder.yml"] -->|Targets| WIN["NSIS & Portable (Windows)"]
        EB -->|Targets| MAC["DMG (macOS)"]
        EB -->|Targets| LIN["AppImage & deb (Linux)"]
        AP["scripts/after-pack.cjs"] -->|Ad-hoc Sign| MAC
    end
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 6.2: Desktop packaging distribution matrix.*

For details on targets, post-pack signing scripts, and asset generation, see [Desktop Packaging and Icons](6.2-Desktop-Packaging-and-Icons).

Sources: [electron-builder.yml:1-48](https://github.com/reeper316099/PathwayScope/blob/main/electron-builder.yml#L1-L48)

---

## 6.3 CI, Pages Deploy and Release Workflows

Automated workflows in [.github/workflows](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows) handle continuous integration, static site deployment to GitHub Pages, and multi-platform release tagging [.github/workflows/ci.yml:1-45](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L1-L45), [.github/workflows/release.yml:1-75](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L1-L75), [.github/workflows/pages.yml:1-44](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/pages.yml#L1-L44). The CI pipeline validates linting, unit tests, and hermetic end-to-end tests [.github/workflows/ci.yml:23-37](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L23-L37). The release workflow performs matrix builds across operating systems, generates cryptographic checksums (`SHA256SUMS.txt`), and publishes draft releases [.github/workflows/release.yml:1-74](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L1-L74).

```mermaid
graph TD
    subgraph "GitHub Actions Workflows"
        CI[".github/workflows/ci.yml"] -->|Lint & Unit/Hermetic Tests| PR["Pull Requests & Push"]
        PAGES[".github/workflows/pages.yml"] -->|Deploy Static Web| GHP["GitHub Pages"]
        REL[".github/workflows/release.yml"] -->|Matrix Build & Checksums| GHR["GitHub Releases"]
    end
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 6.3: Continuous integration and deployment workflow architecture.*

For details on workflow steps, matrix strategies, and artifact publishing, see [CI, Pages Deploy and Release Workflows](6.3-CI-Pages-Deploy-and-Release-Workflows).

Sources: [.github/workflows/ci.yml:1-44](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/ci.yml#L1-L44), [.github/workflows/release.yml:1-74](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/release.yml#L1-L74), [.github/workflows/pages.yml:1-43](https://github.com/reeper316099/PathwayScope/blob/main/.github/workflows/pages.yml#L1-L43)

---
