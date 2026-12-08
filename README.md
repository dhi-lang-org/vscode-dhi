# DHI Language Support (Alpha / Early Preview)

> **Public Support & Issue Tracker:** This repository hosts public documentation, changelogs, release notes, issue tracking, and community discussions for the proprietary **DHI Language Support** VS Code extension.

> **Early Preview (`v0.1.0`)**: This release is an alpha preview of the DHI Diagram DSL (`.dhi`) and live diagram preview for VS Code and VS Code-compatible editors. Syntax, diagnostics, and layout behavior are actively evolving.

DHI is a strongly-typed, multi-dialect diagram domain-specific language powered by an in-extension **WebAssembly** compiler and layout engine—no external runtime, CLI, or server installation required.

---

## Features

- **Zero-Setup Bundled Compiler (WASM)**: Compiles `.dhi` files directly inside the extension host with real-time diagnostics, hover info, completions, document symbols, semantic tokens, and go-to-definition.
- **Live Read-Only Diagram Preview**: Open the side-by-side diagram canvas preview (`Ctrl+K V` / `Cmd+K V` or the editor title preview button) with pan, zoom, minimap, fit-to-view, and click-to-reveal source lines.
- **VS Code Adaptive Theming**: Automatically follows your active VS Code Light, Dark, or High-Contrast color theme.
- **Markdown Fenced Code Block Highlighting**: Syntax highlighting for ```` ```dhi ```` blocks in Markdown files.

---

## Supported Diagram Dialects

DHI `v0.1.0` supports **14 UML dialects** plus **Generic Diagrams**:

| Category | Dialects (`uml::<kind>` / `diagram`) |
|---|---|
| **Behavioral** | `sequence_diagram`, `activity_diagram`, `state_machine` / `protocol_state_machine`, `use_case_diagram`, `communication_diagram`, `interaction_overview_diagram`, `timing_diagram` |
| **Structural** | `class_diagram`, `component_diagram`, `composite_structure_diagram`, `deployment_diagram`, `object_diagram`, `package_diagram`, `profile_diagram` |
| **General** | `diagram "..."` (dialect-free generic diagrams) |

---

## Quick Example

DHI uses `dialect` headers with `schema { ... }` declarations (`@Identifier` + `[...]` attribute bags) and `flow { ... }` behavioral statements:

```dhi
dialect uml;

uml::sequence_diagram "Order Checkout" {
  schema {
    lifeline actor   @Customer  [label: "Customer"];
    lifeline client  @Gateway   [label: "API Gateway"];
    lifeline service @OrderSvc  [label: "Order Service"];
  }

  flow {
    Customer -> Gateway.checkout: "POST /checkout";

    Gateway.checkout {
      -> OrderSvc.createOrder: "createOrder(cart)" => "201 Created";
    }
  }
}
```

Open any `.dhi` file and run **DHI: Show Diagram Preview** (`dhi.showPreview`) from the Command Palette or press `Ctrl+K V` (`Cmd+K V` on macOS).

---

## Preview Scope & Known Limitations

- **Read-Only Canvas**: The diagram preview is read-only in `v0.1.0`; interactive canvas editing will be available in a future release. Edit `.dhi` source files directly for live updates.
- **VS Code Theme Only**: Custom `theme { ... }` styling blocks are deferred from canvas rendering in this alpha preview; diagrams adapt automatically to your VS Code theme.
- **Layout & Edge Routing (Alpha)**: The layout engine and orthogonal edge router handle basic diagram connectivity, but complex or dense topologies still have rough routes/spacing and need significant improvements in upcoming releases.
- **No Export Yet**: Exporting diagrams to SVG, PNG, or HTML from the preview panel is not included in `v0.1.0`.
- **Partial Multi-File (`use ...`) Support**: Cross-file imports are experimental (up to 100 workspace `.dhi` files, limited to compilation, diagnostics, completions, and go-to-definition; hover, formatting, symbols, and code actions run single-file).
- **Saved Local Files Only**: Language features (diagnostics, completions, hover, go-to-definition) activate only for saved local `.dhi` files (`file://`), not unsaved untitled buffers.
- **Single Preview Panel**: One shared diagram preview panel updates automatically as you switch between `.dhi` editors rather than pinning separate side-by-side panels per file.
- **UML + Generic Dialects Only**: Includes the 14 UML dialects and generic `diagram` blocks; SysML and other upcoming domains are not included yet.
- **Proprietary Early Access**: See the bundled `LICENSE` file for terms of use.

---

## Documentation & Feedback

- **Website & Language Guide**: [dhi-lang.org](https://dhi-lang.org)
- **Live Browser Sandbox**: [dhi-lang.org/sandbox](https://dhi-lang.org/sandbox)
- **Example Diagrams**: [github.com/dhi-lang-org/vscode-dhi/tree/main/examples](https://github.com/dhi-lang-org/vscode-dhi/tree/main/examples)
- **Bug Reports & Issue Tracking**: [github.com/dhi-lang-org/vscode-dhi/issues](https://github.com/dhi-lang-org/vscode-dhi/issues)
- **Questions & Discussions**: [github.com/dhi-lang-org/vscode-dhi/discussions](https://github.com/dhi-lang-org/vscode-dhi/discussions)
