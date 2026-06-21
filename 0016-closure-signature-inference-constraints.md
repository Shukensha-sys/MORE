# MORE-0016 - Closure Signature Inference Constraints

- **Status:** Implemented (v3.9.0)
- **Proposed:** May 2026
- **Category:** Type System, Compiler Architecture

## Summary

Establish clear rules and bounded type signature inference for inline closures (e.g., `(x) => x * 2`). The goal is to provide flexibility for functional programming patterns in Mire (especially within pipelines) without overloading the typechecker or requiring a full Hindley-Milner type inference engine.

## Motivation

Currently, closures in pipelines require type annotations or rely on dynamic metadata that complicates the codegen phase. Full and implicit type inference of closures across aliases and unannotated variables exponentially increases compiler complexity and leads to ambiguous error diagnostics.

## Proposed Design

### Bounded Inference Rules (Call-Site)

The Mire compiler will only infer closure signatures in the following direct contexts:

1.  **Arguments to Higher-Order Functions (HOF):**
    If a closure is passed as a direct parameter to a function whose signature requires a specific `:function` type (or where the expected signature is deduced from generic type parameters), the closure's argument and return types are inferred from this expectation.
    *   *Example:* `lists.map(nums, (x) => x * 2)` infers `x :i64` because `nums` is `List[i64]`.

2.  **Direct Assignment to Annotated Variables:**
    If a closure is assigned directly to a binding annotated with a specific function type.
    *   *Example:* `set f :fn(i64):i64 = (x) => x + 1`

### Constraints (Non-Goals)

*   **No inference through opaque aliases:**
    The compiler will reject inference if the closure is declared in isolation without an explicit type:
    ```mire
    set f = (x) => x * 2  # ERROR: Parameter type for 'x' cannot be inferred.
    ```
*   Unannotated closures that cannot be inferred from their immediate context will trigger error code `E0005` (Type mismatch) or a new specific code requesting explicit type annotations.
