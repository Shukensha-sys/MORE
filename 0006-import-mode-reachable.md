# MORE-0006 - Reachable Global Imports (P0.5)

- Status: Implemented
- Date: 2026-05-25
- Scope: Compiler loader and build pipeline

## Summary

Introduce `--import-mode legacy|reachable` to control how global imports (`import modulo`) are expanded.

- `legacy`: loads full exported surface (backward-compatible behavior).
- `reachable`: loads only symbols actually used by importer code, plus required private transitive dependencies.

## Motivation

P0 completed selective imports (`import x: (...)`), but global imports still loaded broad module surfaces.
This penalizes compile time and transient memory in large modules.

## Design

1. Collect importer dependency candidates from non-import statements.
2. Infer used export seeds per imported module.
3. Resolve transitive closure with statement-level dependency graph.
4. Keep fallback to `legacy` behavior when no stable seed is inferred.

## Compatibility

No syntax changes.
Default mode remains `legacy` for safe rollout.

## Validation

- Full test suite green.
- Added regression for `legacy` vs `reachable` with global local import.
