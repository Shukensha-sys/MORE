# MORE-0011 - Function Signature Hardening + FFI/Perf Validation

## Estado
Accepted - 2026-05-25

## Resumen
Cierre de cuatro bloques del compilador principal:

1. Firma interna para valores `function` (metadatos por scope, sin cambio de sintaxis).
2. Endurecimiento de `call(...)` dinámico: valida aridad/tipos cuando la firma es conocida.
3. Regresiones FFI ampliadas con callback dinámico multi-argumento.
4. Benchmark reproducible de tiempo/RAM para import reachability (`legacy` vs `reachable`).

## Implementación
- TypeChecker:
  - `function_value_sig_scopes`
  - `function_return_signatures` (inferencia simple para `fn ... :function { return ident_fn }`)
- Backend Avenys:
  - Propagación de firma en bindings `function`.
  - Validación de aridad para callback dinámico cuando existe firma.
- Tests:
  - callback dinámico por parámetro `:function`
  - callback retornado por función
  - callback dinámico `extern fn` multi-arg
- Benchmark:
  - `benchmarks/p0_import_reachability_bench.sh`
