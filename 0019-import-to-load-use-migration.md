# MORE-0019 — `import` to `load` Migration

- Status: Draft
- Date: 2026-06-02
- Scope: Language syntax, Compiler architecture, Owl tooling, Kioto

## Summary

Introduce `load` as the canonical module authorization keyword, deprecating
`import` with a transition window. `load` separates concerns into three
layers: `owl.toml` declares what packages exist, `load` authorizes
namespaces at the file level, and the compiler infers which symbols are
reachable. Owl becomes the manifest editor; the compiler only reads.

## Motivation

`import` conflates three concerns — package discovery, capability
authorization, and symbol resolution — in a single keyword. The current
resolution chain mixes project files, bundled compiler paths, and global
owl cache in an unpredictable fallback. There is no file-level declaration
of intent, making dependency auditing impossible without full source
scanning.

The language should describe *what* a file needs, not *where* to find it.
Resolution is a tooling concern.

## Proposal

### Syntax

```mire
load ./helpers              # local file, stable path
load helpers                # module namespace via manifest or cache
load strings                # kioto sub-module (hardcoded fallback)
load kioto: (strings lists)  # sub-module selection
```

Bare name resolution follows this order:

1. Kioto hardcoded fallback (`strings`, `lists`, `math`, etc.)
2. `[dependencies]` in `owl.toml`, resolved via manifest entry
3. Project filesystem (`./<name>.mire`, `./<name>/mod.mire`, etc.)
4. `~/.owl/modules/<name>/` (global owl cache)

`import` maps to the same AST node as `load` with a `legacy` flag. It emits
warning W0010 unless `--allow-legacy-imports` is passed.

### `load ./X` — Local File Loading

`load ./<path>` resolves from the filesystem relative to the project root.
Requires a project root with `owl.toml`. Functions are registered with
their original names — no namespace prefix. Internal recursion works
without special handling.

### `load X` — Namespace Module Loading

`load <name>` resolves via the chain above. Functions are registered with a
`{name}.` prefix to prevent cross-module collision. The compiler must
rewrite internal references (recursive calls, cross-references, type
references) within the loaded module's AST so that they match the prefixed
names.

This applies to:

- `Statement::Function { body, ... }` — walk and rewrite body
- `Statement::Type`, `Statement::Enum` — rewrite type references
- `Expression::Call { name }` — rename if name matches a known export
- `Expression::Identifier { name }` — rename if name matches a known export
- All other expression containers (BinaryOp, UnaryOp, Closure, If,
  MemberAccess, etc.)

### `use` — Unchanged

`use` remains the function-call prefix (`use dasu("...")`). Scope-injection
`use` (e.g., `use fs::read`) is not part of this proposal.

### Manifest Format

Owl manages `owl.toml`:

```toml
[dependencies]
helpers = { path = "./lib/helpers" }
kioto = "3.11"
```

The compiler reads `[dependencies]` via `resolve_import_from_manifest()`:

- `Simple { version }` → `~/.owl/modules/<name>/lib.mire`
- `PathOnly { path }` → resolves path (relative or absolute)
- `WithPath { version, path }` → resolves path

Owl handles writing. The compiler handles reading.

### `~/.owl/modules/` Structure

```
~/.owl/
  config.toml
  modules/
    <name>/
      lib.mire       # main entry, loaded by `load <name>`
      submod.mire    # sub-modules
      subdir/
        mod.mire
```

## Owl Changes

Add `owl add` command:

```
owl add <name>                    # writes [dependencies.<name>] to owl.toml
owl add <name> --version <ver>    # with version metadata
owl add <name> --path <ruta>      # copies to ~/.owl/modules/<name>/ + writes owl.toml
```

Owl initializes `~/.owl/config.toml` and `~/.owl/modules/` on first use.

## Kioto

Kioto stays as the hardcoded resolution step 0. `strings`, `lists`, `math`,
and other sub-module names resolve directly to the bundled kioto package.
The `std` alias is preserved during the transition for backward
compatibility.

## Compatibility

- `import` continues to work with W0010 warning during the transition.
- `--allow-legacy-imports` suppresses the warning.
- Existing `owl.toml` files with `[imports]` (alias for `[dependencies]`)
  are accepted.
- No existing code breaks immediately.

## Drawbacks

- `load ./X` requires `owl.toml` project root, which is a new restriction
  for standalone scripts that previously used `import ./X` without a
  manifest.
- The namespace-prefixing in `load X` requires a complete AST rewriter for
  internal references, which is a new compiler component.
- The transition window means two keywords (`import` and `load`) coexist
  for the same mechanism, adding temporary complexity.
