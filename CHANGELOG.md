# Changelog

All notable changes to the **DHI Language Support** extension are documented in this file.

## [0.2.0] - 2026-12-16 (Alpha / Early Preview)

### Added
- **Living Technical Documentation (`dialect doc;`)**: Author PRDs, Architecture Design Docs (`doc::design`), ADRs, requirements, metrics, risks, queries, tables, checklists, code tabs, rollout steps, and embedded diagrams in a single type-checked `.dhi` workspace.
- **Documentation Reader & Annotations**: Segmented left sidebar (`Outline` | `Marks` | `Notes`) with click-to-expand context, Interactive Topic Mind-Map, Tracemark walkthrough stepper, color-tagged reader highlights/notes (`workspaceState` persistence), and global `.dhi` `markup` reconciliation with LSP Quick-Fixes (`W604`–`W606`).
- **Mind-Map Dialect (`dialect general;` / `general::mindmap`)**: Balanced, radial, and directional mind-map layouts with `group` boundaries, `floating` callouts, and interactive subtree collapse.
- **Timing Diagram & Kinematic Layout Enhancements**: Vertical track stacking, waveform step handle & mid-segment stimulus anchor binding (`zLayer: 'above-nodes'`), and `RFC-018` per-member layout overrides (`gap`, `align`, `offset`, `W049`, `E109`).

### Fixed
- Synced Webview Light/Dark/High-Contrast theming across documentation blocks and embedded diagrams.
- Fixed diagram preview panel reload race when switching between `.dhi` files, CSV/Markdown table export copy actions, disabled unsupported Print button feedback inside VS Code webviews, and aligned full-width section heading separators.

## [0.1.0] - 2026-12-08 (Alpha / Early Preview)

### Added
- **Bundled WebAssembly Compiler & Layout Engine**: Zero-setup `.dhi` compilation, diagnostics, hover, completions, document symbols, go-to-definition, and semantic tokens out of the box.
- **15 Diagram Dialects**: Live diagram canvas preview for `sequence`, `activity`, `state_machine`, `class`, `component`, `composite_structure`, `deployment`, `object`, `package`, `profile`, `use_case`, `communication`, `interaction_overview`, `timing`, and `generic` diagrams.
- **Read-Only Interactive Preview**: Pan, zoom, minimap, fit-to-view, and click-to-reveal source location in the `.dhi` editor.
- **VS Code Adaptive Theme**: Automatic Light, Dark, and High-Contrast theme adaptation across all supported diagram dialects.
- **TextMate Grammar**: Syntax highlighting for `.dhi` files and ```` ```dhi ```` Markdown code blocks.
