# Renderer Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/index.html](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html)
- [src/main.js](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js)
- [src/styles/components.css](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css)

</details>



The renderer layer of PathwayScope provides a unified vanilla-JavaScript single-page application experience across both web and desktop environments. It centers around a declarative [src/index.html](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html) application shell [src/index.html:1-163](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L1-L163) controlled by [src/main.js](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js), which implements a lightweight hash router, view registry, and shared context bindings [src/main.js:1-175](https://github.com/reeper316099/PathwayScope/blob/main/src/main.js#L1-L175). Styling is structured via CSS token, base, and component layers supporting dynamic light and dark modes [src/index.html:10-12, src/styles/components.css:1-50]. 

This page summarizes the high-level architecture of the renderer shell and links to child pages for specific feature views and utilities.

```mermaid
graph TD
    sub5["UserAction"] -->|"LocationHash"| sub6["parseHash"]
    sub6 -->|"ModeAndParam"| sub7["showMode"]
    sub7 -->|"ViewName"| sub8["ensureView"]
    sub8 -->|"Element"| sub9["ViewInstance"]
    
    sub9 -->|"explorer"| subA["createGeneExplorer"]
    sub9 -->|"enrichment"| subB["createEnrichmentView"]
    sub9 -->|"browser"| subC["createBrowserView"]
    sub9 -->|"settings"| subD["createSettingsView"]
    sub9 -->|"home"| subE["createHomeView"]

    style sub5 fill:none
    style sub6 fill:none
    style sub7 fill:none
    style sub8 fill:none
    style sub9 fill:none
    style subA fill:none
    style subB fill:none
    style subC fill:none
    style subD fill:none
    style subE fill:none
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

Common DOM manipulations, notification badges, global search suggestions, item selections, file operations, and theme toggling reside in utilities such as [src/ui/dom.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/dom.js), [src/ui/badges.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/badges.js), [src/ui/search.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/search.js), [src/ui/selection.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/selection.js), [src/ui/files.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/files.js), and [src/ui/theme.js](https://github.com/reeper316099/PathwayScope/blob/main/src/ui/theme.js). These are coupled with a modular CSS layer architecture (`tokens.css`, `base.css`, `components.css`) handling responsive layouts and native dark mode.

For details, see [Shared UI Utilities and Styling](2.6-Shared-UI-Utilities-and-Styling).

Sources: [src/index.html:10-12](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L10-L12), [src/styles/components.css:1-50](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css#L1-L50)

```mermaid
graph TD
    subTop["DocumentRoot"] --> subHeader["header.topbar"]
    subTop --> subLayout["div.layout"]
    subLayout --> subRail["nav.rail"]
    subLayout --> subWorkspace["main.workspace"]
    subWorkspace --> subViewExplorer["section.view[data-view='explorer']"]
    subWorkspace --> subViewEnrich["section.view[data-view='enrichment']"]
    subWorkspace --> subViewBrowser["section.view[data-view='browser']"]
    subWorkspace --> subViewSettings["section.view[data-view='settings']"]
    subWorkspace --> subViewHome["section.view[data-view='home']"]
    subTop --> subDrawer["aside#drawer"]

    style subTop fill:none
    style subHeader fill:none
    style subLayout fill:none
    style subRail fill:none
    style subWorkspace fill:none
    style subViewExplorer fill:none
    style subViewEnrich fill:none
    style subViewBrowser fill:none
    style subViewSettings fill:none
    style subViewHome fill:none
    style subDrawer fill:none
```
Sources: [src/index.html:16-101](https://github.com/reeper316099/PathwayScope/blob/main/src/index.html#L16-L101), [src/styles/components.css:1-116](https://github.com/reeper316099/PathwayScope/blob/main/src/styles/components.css#L1-L116)

---
