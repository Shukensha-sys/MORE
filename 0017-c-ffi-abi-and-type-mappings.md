# MORE-0017 - C-FFI ABI and Type Mappings

- **Status:** Implemented (v3.9.0)
- **Proposed:** May 2026
- **Category:** Interoperability (FFI), Code Generation

## Summary

Formally define the type mapping and application binary interface (ABI) specification for integrating Mire with C libraries and functions (`extern fn`), ensuring cross-platform stability and safety.

## Motivation

Mire currently supports `extern fn` declarations but lacks a formal ABI specification for non-primitive types (such as strings or lists) and tagged types like the upcoming `result[T E]`. This introduces memory corruption risks when crossing FFI boundaries.

## Proposed Design

### Primitive Data Type Mappings

The following standard mappings are established between Mire types and native C types:

| Mire Type | Equivalent C Type | Notes |
| :--- | :--- | :--- |
| `i1` / `bool` | `bool` / `int8_t` | 1-byte size. |
| `i64` | `int64_t` | Standard integer. |
| `f64` | `double` | Double-precision floating point. |
| `char` | `uint32_t` | Unicode scalar value. |
| `str` | `const char*` | Null-terminated C string (`\0`). |
| `ptr` | `void*` | Generic opaque pointer. |

### Complex Types in FFI

1.  **Type `result[T E]`:**
    Exposed in C as a self-contained struct with word alignment:
    ```c
    struct MireResult {
        int8_t tag;        // 0 = Ok, 1 = Err
        void* payload;     // Pointer to the internal value (T or E)
    };
    ```
2.  **Vectors and Lists (`vec[T]` / `List`):**
    Passing garbage-collected or runtime-managed dynamic lists by value is prohibited across FFI. Instead, they must be passed via opaque `ptr` handles or destructured into flat arrays (`*T` plus length) to maintain a clean ABI boundary.

### Memory Ownership

*   Any resource allocated by the Mire runtime (e.g., via `mire_strdup_raw`) and passed to FFI must be explicitly freed by the receiving C code, or managed through specific lifecycle wrapper functions.
