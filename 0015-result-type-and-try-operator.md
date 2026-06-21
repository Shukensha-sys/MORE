# MORE-0015 - Result Type and Try Operator `?`

- **Status:** Implemented (v3.9.0)
- **Proposed:** May 2026
- **Category:** Language Syntax, Type System Design

## Summary

Introduce the native generic type `result[T E]` and a postfix error-propagation operator `?`. This replaces manual error-handling control flows with idiomatic, safe, and highly performant error management.

## Motivation

Mire currently lacks a formal error-handling system. Developers rely on conventions or ad-hoc structures that clutter code. The `result` type provides a clear binary representation in compile-time and runtime, while the `?` operator avoids the boilerplate of manual error checks (`if error ...`).

## Proposed Design

### 1. Surface Types

Two constructors are introduced in the global namespace:
*   `Ok(expr)`: Wraps a successful value of type `T`.
*   `Err(expr)`: Wraps an error value of type `E`.

The type is declared as:
*   `result[T E]`: Where `T` is the success type and `E` is the error type.
*   `result[T]`: Equivalent to `result[T ()]` or an alias for errors without complex payload.

### 2. Try Operator `?`

The postfix operator `?` can be applied to any expression that returns a `result[T E]` type.

```mire
set value = read_file(path)? :str
```

**Semantic breakdown:**
The compiler expands the expression `expr?` into:
```mire
match expr {
    Ok(v) => v,
    Err(e) => return Err(e) // Propagates the error to the calling function's signature
}
```

*   **Typechecker Constraint:** The calling function enclosing `expr?` must return a type compatible with `result[Any E]`. Otherwise, a compilation type error is raised.

### 3. LLVM Representation

The Avenys compiler will represent the `result[T E]` type as a packed struct:
```llvm
; Representation for result[i64 i32]
{ i8, i64, i32 } ; { tag, payload_ok, payload_err }
```
The tag `0` represents `Ok`, and the tag `1` represents `Err`.

## Compatibility

*   The token `?` (currently reserved in the lexer) will be activated.
*   There are no keyword conflicts since `Ok` and `Err` act as expression constructors in the parser.
