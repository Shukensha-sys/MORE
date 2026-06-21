# MORE-0010 - Function Return Callbacks

## Estado
Accepted - 2026-05-25

## Resumen
Se soporta callback retornado por función y ejecutado directamente:

- `fn make: () :function { return add1 }`
- `call(make(), 41)`

## Alcance
- `call(...)` acepta callbacks como expresión evaluable a `function`, no solo identificadores/closures.
- Typecheck permite callback dinámico si la expresión resuelve a `function`.
- Backend genera indirect call estable sobre puntero función para ese caso.
