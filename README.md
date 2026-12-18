# DHI Language Support (`v0.3.0 Alpha`)

> **Public Support & Issue Tracker:** This repository hosts public documentation, changelogs, release notes, issue tracking, and community discussions for the **DHI Language Support** VS Code extension.

> **Living Diagrams & Technical Documentation as Code (`.dhi`)** — powered by an in-extension **WebAssembly** compiler and layout engine. Zero external CLI, runtime, or server installation required.

![DHI Living Technical Documentation, Metrics & Embedded Mind-Map Preview](assets/sreenshots/documentation_ui.png)

![DHI Embedded Sequence & State Machine Diagrams in Living Documentation](assets/sreenshots/documentation_ui2.png)

![DHI UML Timing Diagram Preview](assets/sreenshots/timing_diagram_ui.png)

---

## Features

- **Type-Checked Living Documentation (`dialect doc;`)**: Write PRDs, Architecture Design Docs (`doc::design`), ADRs, Requirements, Metrics, Risks, Checklists, and Code Tabs with **live embedded diagrams**, **cross-file interpolation** (`${@ADR01.rationale}`), and **0 broken links** verified by the compiler.
- **Interactive Reader Experience**: Segmented sidebar (`Outline` | `Marks` | `Notes`), **Topic Mind-Map** modal, **Tracemark** step-by-step walkthroughs, and **W3C-anchored reader highlights & notes** (plus team-shared `.dhi` `markup` with LSP Quick-Fixes).
- **14 UML Dialects + Mind-Maps + EBNF Railroad + Generic Diagrams**: Compile Sequence, Activity, State Machine, Timing, Class, Component, Deployment, Mind-Map (`general::mindmap`), EBNF Railroad (`general::ebnf`), and generic diagrams side-by-side.
- **Zero-Setup Bundled Compiler (WASM)**: Compiles `.dhi` files directly inside the extension host with real-time diagnostics, hover info, completions, document symbols, semantic tokens, code actions, and go-to-definition.
- **VS Code Adaptive Theming**: Automatically follows your active VS Code Light, Dark, or High-Contrast color theme.
- **Markdown Fenced Code Block Highlighting**: Syntax highlighting for ```` ```dhi ```` blocks in Markdown files.

---

## Supported Diagram Dialects

DHI `v0.3.0 Alpha` supports **Living Documentation (`dialect doc;`)**, **Mind-Maps (`general::mindmap`)**, **EBNF Railroad Diagrams (`general::ebnf`)**, **14 UML dialects**, and **Generic Diagrams**:

| Category | Dialects (`doc::*` / `general::*` / `uml::*`) |
|---|---|
| **Documentation** | `doc::prd`, `doc::design`, `doc::rfc`, `doc::runbook` |
| **General** | `general::mindmap`, `general::ebnf`, `diagram "..."` (dialect-free generic diagrams) |
| **Behavioral** | `sequence_diagram`, `activity_diagram`, `state_machine` / `protocol_state_machine`, `use_case_diagram`, `communication_diagram`, `interaction_overview_diagram`, `timing_diagram` |
| **Structural** | `class_diagram`, `component_diagram`, `composite_structure_diagram`, `deployment_diagram`, `object_diagram`, `package_diagram`, `profile_diagram` |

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

- **Read-Only Canvas**: Diagram previews are read-only in `v0.2.0 Alpha`; edit `.dhi` source files directly for live updates.
- **VS Code Theme Only**: Diagrams and living docs adapt automatically to your active VS Code Light, Dark, or High-Contrast theme.
- **Layout & Edge Routing (Preview)**: Complex or dense topologies are actively being improved in upcoming releases.
- **Saved Local Files Only**: Diagnostics, completions, hover, and go-to-definition require `.dhi` files to be saved on local disk (`file://`)—unsaved untitled buffers and virtual/remote tabs are not supported yet. Multi-file `use` / `link` resolution works across saved `.dhi` files in the workspace.
- **Early Access**: See the bundled `LICENSE` file for terms of use.

---

## Documentation & Feedback

- **Website & Language Guide**: [dhi-lang.org](https://dhi-lang.org)
- **Live Browser Sandbox**: [dhi-lang.org/sandbox](https://dhi-lang.org/sandbox)
- **Example Diagrams**: [github.com/dhi-lang-org/vscode-dhi/tree/main/examples](https://github.com/dhi-lang-org/vscode-dhi/tree/main/examples)
- **Bug Reports & Issue Tracking**: [github.com/dhi-lang-org/vscode-dhi/issues](https://github.com/dhi-lang-org/vscode-dhi/issues)
- **Questions & Discussions**: [github.com/dhi-lang-org/vscode-dhi/discussions](https://github.com/dhi-lang-org/vscode-dhi/discussions)
