# MORE-0007 - `call(...)` callbacks end-to-end + FFI estable

## Estado
Accepted - 2026-05-25

## Resumen
Se estabiliza la ruta end-to-end de callbacks con `call(...)` sin cambiar sintaxis:
- Callback por identificador de función (`fn`) o `extern fn`.
- Callback por closure con y sin captures.
- Validación estricta de aridad y tipos en typecheck.
- Lowering estable en Avenys para llamada directa y closures.

## Impacto
- Permite usar `call(...)` como superficie compatible para callbacks de primer orden.
- Cierra la brecha entre callbacks internos y FFI en rutas simples.
- Cobertura e2e con regresiones para `fn`, `extern fn` y closure con capture léxico.
