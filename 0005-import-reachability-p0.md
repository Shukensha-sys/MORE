# MORE-0005 - Import Reachability P0

- Status: Implemented
- Date: 2026-05-25
- Scope: Compiler architecture, performance optimization

## Summary

Complete P0 reachability for selective imports.

`import module: (symbol)` now keeps the transitive closure of symbol dependencies inside the imported unit, instead of loading all exports.

## Problem

Selective imports were pruning non-exported helpers required by selected exported symbols.
This could break valid modules that expose a public API backed by private functions.

## Decision

Use statement-level dependency traversal to build a reachable set from explicitly imported symbols.

- Seed: selected symbols in `import ...: (...)`
- Expansion: collect statement dependencies transitively
- Result: load only reachable statements, preserving private required dependencies

## Non-goals

- No syntax changes
- No semantic changes in the language model

## Validation

- Added regression: `local_import_selected_symbol_keeps_private_dependencies`
- Full test suite green (`cargo test`)
- Synthetic compile benchmark (800 unused exports in imported module):
  - full import: 287 ms, 9648 KB RSS peak
  - selective import: 242 ms, 8676 KB RSS peak

## Impact

- Better compile-time scaling for large module files
- Lower transient memory usage in the loader/typecheck path
- Safer selective imports for real-world modules (Kioto/Owl style APIs)
