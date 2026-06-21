# MORE - Mire Official Records & Evolution
Mire Official Records &amp; Evolution, but you can call it RFCs

Each MORE document is identified using a numeric identifier:

```text
MORE-1  — Updated std module
MORE-2  — Owl package layout
MORE-3  — FFI ABI design
MORE-7  — call(...) callbacks + FFI stabilization
MORE-8  — function-value callbacks
MORE-9  — dynamic function-value callbacks
MORE-10 — function-return callbacks
MORE-11 — function-signature hardening and perf
MORE-12 — string lexer brace fix
MORE-13 — callback lowering hardening
MORE-14 — Unifying Unit Type Literal to `mu`
MORE-15 — Result Type and Try Operator `?`
MORE-16 — Closure Signature Inference Constraints
MORE-17 — C-FFI ABI and Type Mappings
MORE-18 — Owl Lockfile Schema and Dependency Resolution
```

### Status

A "MORE" document may have one of the following states:

* Draft
* Reviewing
* Accepted
* Implemented
* Rejected

### Scope

"MORE" documents may cover:

* Language syntax and semantics
* Compiler architecture
* Runtime behavior
* Owl tooling and package management
* Standard library changes
* ABI and FFI specifications
* Formatting and ecosystem conventions
* Performance and optimization designs

### Repository Structure

```text
more/
├── 0001-std-module-update.md
├── 0002-owl-package-layout.md
├── 0003-ffi-abi.md
```

MORE exists to provide LTS, transparency, and technical direction for the entire Mire ecosystem.
