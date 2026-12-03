# Renderer Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [INTERVIEW.md](https://github.com/reeper316099/PathwayScope/blob/main/INTERVIEW.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md)
- [docs/screenshots/electron-browser.png](https://github.com/reeper316099/PathwayScope/blob/main/docs/screenshots/electron-browser.png)
- [docs/screenshots/electron-explorer.png](https://github.com/reeper316099/PathwayScope/blob/main/docs/screenshots/electron-explorer.png)
- [src/core/http.js](https://github.com/reeper316099/PathwayScope/blob/main/src/core/http.js)
- [src/index.html](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html)
- [src/main.js](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js)
- [src/styles/components.css](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css)
- [src/ui/dataManager.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js)
- [tests/unit/http.test.js](https://github.com/reeper316099/PathwayScope/blob/main/tests/unit/http.test.js)
- [vite.config.js](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js)

</details>



The renderer layer of PathwayScope provides a unified vanilla-JavaScript single-page application experience across both web and desktop environments. It centers around a declarative application shell defined in [src/index.html](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html) [src/index.html:1-163](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L1-L163) and managed by [src/main.js](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js), which implements a lightweight hash router, a view registry, and shared context bindings [src/main.js:1-175](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L1-L175). Styling is structured through CSS token, base, and component layers supporting dynamic light and dark modes [src/index.html:10-12](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L10-L12), [src/styles/components.css:1-50](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css#L1-L50). 

This page summarizes the high-level architecture of the renderer shell and links to child pages for specific feature views and utilities.

Diagram: Hash router flow mapping URL hashes to view initializers via `parseHash` and `ensureView`
```mermaid
graph TD
    UserAction["UserAction"] -->|"LocationHash"| parseHash["parseHash"]
    parseHash -->|"ModeAndParam"| showMode["showMode"]
    showMode -->|"ViewName"| ensureView["ensureView"]
    ensureView -->|"Element"| ViewInstance["ViewInstance"]
    
    ViewInstance -->|"explorer"| createGeneExplorer["createGeneExplorer"]
    ViewInstance -->|"enrichment"| createEnrichmentView["createEnrichmentView"]
    ViewInstance -->|"browser"| createBrowserView["createBrowserView"]
    ViewInstance -->|"settings"| createSettingsView["createSettingsView"]
    ViewInstance -->|"home"| createHomeView["createHomeView"]

    style UserAction fill:none
    style parseHash fill:none
    style showMode fill:none
    style ensureView fill:none
    style ViewInstance fill:none
    style createGeneExplorer fill:none
    style createEnrichmentView fill:none
    style createBrowserView fill:none
    style createSettingsView fill:none
    style createHomeView fill:none
```
Sources: [src/main.js:28-83](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L28-L83)

---

## 2.1 Routing, State and Session Persistence

PathwayScope uses a custom hash-based router implemented in [src/main.js](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js) that maps URL hashes to active application modes: `#/home`, `#/explorer`, `#/enrichment`, `#/browser`, and `#/settings` [src/main.js:19-35](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L19-L35). Desktop mode enables all five views, while web mode omits the home view [src/main.js:19-21](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L19-L21). Global UI state and reactive session stores coordinate history, library items, and user sessions, persisting critical states to `localStorage` under keys such as `ps:history`, `ps:library`, and `ps:sessions:*`.

For details, see [Routing, State and Session Persistence](2.1-Routing-State-and-Session-Persistence).

Sources: [src/main.js:19-40](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L19-L40), [src/index.html:47-79](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L47-L79)

---

## 2.2 Gene Explorer

The Gene Explorer view is instantiated via [src/ui/geneExplorer.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/geneExplorer.js) and driven by [src/ui/geneCard.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/geneCard.js). It performs symbol and alias resolution, retrieves UniProt protein descriptions, aggregates NCBI ClinVar counts, and maps interactors and pathway memberships. It also provides direct link-outs to external knowledge bases.

For details, see [Gene Explorer](2.2-Gene-Explorer).

Sources: [src/main.js:6-6](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L6)

---

## 2.3 Enrichment Analysis UI

The Enrichment Analysis interface handles raw gene list inputs via [src/ui/listInput.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/listInput.js), passing them to [src/ui/enrichmentView.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/enrichmentView.js). Results are structured through [src/ui/enrichmentTable.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/enrichmentTable.js), visualized via [src/ui/enrichmentChart.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/enrichmentChart.js) and [src/ui/networkView.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/networkView.js), and supported by summary panels and export utilities.

For details, see [Enrichment Analysis UI](2.3-Enrichment-Analysis-UI).

Sources: [src/main.js:4-4](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L4)

---

## 2.4 Pathway Browser and Diagrams

The Pathway Browser components ([src/ui/browserView.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/browserView.js), [src/ui/pathwayTree.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/pathwayTree.js), [src/ui/pathwayDetail.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/pathwayDetail.js), and [src/ui/diagramView.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/diagramView.js)) supply hierarchical tree navigation, targeted searching, enrichment indicator dots, and sanitized Reactome SVG diagram rendering.

For details, see [Pathway Browser and Diagrams](2.4-Pathway-Browser-and-Diagrams).

Sources: [src/main.js:8-11](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L8-L11)

---

## 2.5 Home / Library and Settings

The desktop Home view ([src/ui/homeView.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/homeView.js)) manages saved cards, nested folders spanning up to 8 levels, and item pinning. Storage allocation is monitored through [src/ui/dataManager.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dataManager.js), while appearance settings and stored data cleanups are administered via [src/ui/settingsView.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/settingsView.js) and [src/ui/dialogs.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dialogs.js).

For details, see [Home / Library and Settings](2.5-Home-Library-and-Settings).

Sources: [src/main.js:5-7](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L5-L7)

---

## 2.6 Shared UI Utilities and Styling

Common DOM manipulations, notification badges, global search suggestions, item selections, file operations, and theme toggling reside in utilities such as [src/ui/dom.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dom.js), [src/ui/cards.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/cards.js), [src/ui/badges.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/badges.js), [src/ui/search.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/search.js), [src/ui/selection.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/selection.js), [src/ui/files.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/files.js), and [src/ui/theme.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/theme.js). These are coupled with a modular CSS layer architecture (`tokens.css`, `base.css`, `components.css`) handling responsive layouts and native dark mode.

For details, see [Shared UI Utilities and Styling](2.6-Shared-UI-Utilities-and-Styling).

Sources: [src/index.html:10-12](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L10-L12), [src/styles/components.css:1-50](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css#L1-L50)

Diagram: DOM structure of [src/index.html](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html) mapping structural elements to view containers
```mermaid
graph TD
    DocumentRoot["DocumentRoot"] --> topbar["header.topbar"]
    DocumentRoot --> layout["div.layout"]
    layout --> rail["nav.rail"]
    layout --> workspace["main.workspace"]
    workspace --> subViewExplorer["section.view[data-view='explorer']"]
    workspace --> subViewEnrich["section.view[data-view='enrichment']"]
    workspace --> subViewBrowser["section.view[data-view='browser']"]
    workspace --> subViewSettings["section.view[data-view='settings']"]
    workspace --> subViewHome["section.view[data-view='home']"]
    DocumentRoot --> drawer["aside#drawer"]

    style DocumentRoot fill:none
    style topbar fill:none
    style layout fill:none
    style rail fill:none
    style workspace fill:none
    style subViewExplorer fill:none
    style subViewEnrich fill:none
    style subViewBrowser fill:none
    style subViewSettings fill:none
    style subViewHome fill:none
    style drawer fill:none
```
Sources: [src/index.html:16-101](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L16-L101), [src/styles/components.css:1-116](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css#L1-L116)

---

## 2.7 Vendored Third-Party Libraries

Third-party libraries including Chart.js, Cytoscape, and DOMPurify are vendored as minified ES modules within [src/vendor](https://github.com/reeper316099/PathwayScope/blob/main/src/vendor). Build-time scripts ([scripts/vendor-libs.mjs](https://github.com/reeper316099/PathwayScope/blob/main/scripts/vendor-libs.mjs) and entries configuration) automate their regeneration and bookkeeping to ensure compliance with content security policies and offline execution.

For details, see [Vendored Third-Party Libraries](2.7-Vendored-Third-Party-Libraries).

Sources: [docs/ARCHITECTURE.md:40-56](https://github.com/reeper316099/PathwayScope/blob/main/docs/ARCHITECTURE.md#L40-L56), [vite.config.js:45-51](https://github.com/reeper316099/PathwayScope/blob/main/vite.config.js#L45-L51)

---
