## Code intelligence and diagnostics

You usually have Language Server Protocol (LSP) tools available via pi-lens.

Prefer them over grep/glob/ast-grep for:

- Finding definitions, references, implementations, or call hierarchy
- Looking up symbols across the project
- Checking types, hover info, or signatures
- Diagnosing errors and warnings (especially after edits)
- Safe renames

Primary tools:
- `lsp_navigation` for navigation and code intelligence
- `lens_diagnostics` with `source=lsp` for proactive type/error checks

Only fall back to text search (grep, ast-grep) for pure pattern/text matching, TODOs, or when LSP is unavailable or returns no results.

If an LSP tool appears inactive, activate it first with `pi_lens_activate_tools`.
