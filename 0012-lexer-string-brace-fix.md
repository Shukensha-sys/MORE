# MORE-0012 - String Lexer Brace Fix

## Estado
Accepted - 2026-05-25

## Resumen
Se corrige el lexer de strings para que `{` y `}` no rompan el cierre de comillas.

No hay cambio de sintaxis:
- Interpolación sigue activa en templates de `dasu(...)`.
- Braces literales en templates se mantienen con escape existente `{{` y `}}`.

## Impacto
- El error espurio `Unterminated string` desaparece en literales que contienen braces.
- Owl y otros generadores de código pueden construir strings con braces sin fallo léxico.
