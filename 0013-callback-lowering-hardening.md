# MORE-0013 - Callback Lowering Hardening (No Syntax Changes)

## Estado
Implemented - 2026-05-25

## Resumen
Se cierra la brecha entre typecheck y backend para `call(...)` en callbacks dinámicos:

1. Si el callback está tipado como `:function` pero no tiene firma inferible, se rechaza en typecheck.
2. Avenys añade guardas redundantes para rechazar lowering dinámico sin metadatos de firma.
3. Se mantiene compatibilidad de sintaxis: no hay cambios en la gramática de Mire.

## Motivación
- Evitar `call(...)` con contrato de tipos incompleto (`Unknown`) que podía producir lowering ambiguo.
- Mejorar estabilidad FFI/callback end-to-end al exigir firma resoluble antes de generar IR.

## Implementación
- Frontend (`typeck_check_expression.rs`):
  - `call(f, ...)` ahora falla si `f :function` no resuelve firma.
  - `call(expr, ...)` falla cuando `expr` devuelve `:function` opaco sin firma inferible.
- Backend (`llvm_functions.rs`):
  - rechaza callbacks identificador sin firma de `function_value_signatures`.
  - rechaza lowering dinámico si tipo de retorno permanece `Unknown`/`Function`.

## Impacto
- Casos válidos siguen iguales:
  - función nombrada,
  - `extern fn`,
  - closure,
  - alias de valor de función con firma conocida.
- Casos opacos pasan a error de compilación explícito.

## Validación
- Regresiones `callback_call_*` en `language_regressions`:
  - válidos: pasan e2e.
  - opacos sin firma: fallan en compilación con mensaje de firma no inferible.
