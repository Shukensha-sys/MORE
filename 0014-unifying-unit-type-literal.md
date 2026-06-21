# MORE-0014 - Unifying Unit Type Literal to `mu`

- **Status:** Implemented (v3.8.0)
- **Proposed:** May 2026
- **Category:** Language Syntax, Compatibility

## Summary

Consolidate `mu` as the single literal for the unit type `()`, deprecating and eventually removing the `none` keyword and literal. This transition simplifies Mire's grammar and type system, aligning it with a compact, unambiguous terminology.

## Motivation

Mire currently supports the legacy `none` as a unit literal. However:
1. `none` is easily confused with null-pointer concepts (`null` or `nil`) in other languages (such as C/Python), which conflicts with Mire's safety model.
2. Maintaining two keywords or representations for the same unit concept complicates the grammar and documentation unnecessarily.
3. The literal `mu` is already used internally and is more compact.

## Proposed Design

### Lexical and Grammatical Changes

1. Remove `none` from the list of reserved keywords in the lexer starting from version v4.0.0.
2. Maintain `mu` as the sole literal representation of the unit type `()`.

### Gradual Transition (Deprecation)

To avoid immediately breaking the existing ecosystem (Kioto, Owl, test apps), we propose a two-step deprecation phase:

*   **Phase 1 (v3.10.x / current Beta):**
    *   The lexer/parser continues to accept `none` but emits a warning of category `W0010` (Deprecated syntax):
        ```text
        warning[W0010] ── Deprecated Syntax
        ╭─[ main.mire:4:13 ]
        │ 4 │     return none
        │   │            ^^^^
        ╰─ Literal `none` is deprecated. Use `mu` instead.
        ```
*   **Phase 2 (v4.0.0):**
    *   `none` is no longer a keyword. If found in the source code, the parser throws a hard error `E0004` (Unexpected token) with a helpful message:
        ```text
        error[E0004] ── Unexpected Token
        ╰─ Found literal `none`. Support was removed. Did you mean `mu`?
        ```

## Migration

All official projects (`mire-kioto/`, `mire-owl/`, `mire-apps/`) must be refactored to replace all instances of `none` with `mu` prior to the release of v4.0.0.
