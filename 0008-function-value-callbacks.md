# MORE-0008 - Function Value Callbacks (`set f = fn`)

## Estado
Accepted - 2026-05-25

## Resumen
Se habilita el uso estable de funciones como valor reutilizable en callbacks:
- `set f = add1` y `call(f, 41)`
- `set f = abs` (extern) y `call(f, -7)`

Sin cambios de sintaxis. La resolución usa alias léxicos en typecheck/backend.

## Alcance
- Soporte de alias de función por scope para validación de firma en `call(...)`.
- Soporte backend para materializar identificadores de función como valor y resolver alias en invocación.
- Regresiones e2e para alias de `fn` local y `extern fn`.
