# MORE-0009 - Dynamic Function-Value Callbacks

## Estado
Accepted - 2026-05-25

## Resumen
Se habilita `call(f, ...)` cuando `f` es un valor `function` pasado entre funciones.

Ejemplo soportado:
- `fn apply: (f :function x :i64) :i64 { return call(f, x) }`
- `set f = add1`
- `use dasu(apply(f, 41))`

## Notas
- Ruta estática (`fn`/`extern fn` resoluble por alias) se mantiene.
- Ruta dinámica usa indirect call en backend con firma inferida por argumentos y tipo de retorno esperado del nodo.
