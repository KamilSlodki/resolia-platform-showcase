# Métricas y cómo se han contado

Fecha de corte de todas las cifras: **23 de diciembre de 2026**. Se cuentan sobre el repositorio privado del producto, en su rama de integración, cuyo último commit es del 25/11/2026. Son conteos estáticos: dicen cuánto hay escrito, no cuánto pasa.

En el README se redondean a la baja.

## Cifras del hero

| Cifra publicada | Valor contado | Comando |
|---|---:|---|
| 2.200+ funciones de test de backend | 2.276 | `git grep -E '^\s*(async )?def test_' <rama> -- backend/tests \| wc -l` |
| 35 decisiones de arquitectura | 35 | `git show <rama>:docs/01_ADR.md \| grep -cE '^#{2,3} ADR-[0-9]+'` |
| 35+ tareas con especificación | 36 | `git ls-tree --name-only <rama> specs/ \| grep -cE 'TASK-[0-9]+\.md'` |

## Cifras de apoyo

| Cifra | Valor contado | Comando |
|---|---:|---|
| Ficheros de test de frontend | 90 | `git ls-tree -r --name-only <rama> -- frontend \| grep -cE '\.(test\|spec)\.(ts\|tsx)$'` |
| de ellos, de navegador real | 43 | mismo comando, carpeta `frontend/e2e` |
| de ellos, unitarios y guardarraíles | 41 | mismo comando, carpeta de tests de `frontend/src` |
| de ellos, de contrato | 6 | mismo comando, carpeta `frontend/tests/contrato` |
| Ficheros de test de backend | 237 | `git ls-tree -r --name-only <rama> -- backend/tests \| grep -cE 'test_.*\.py$'` |
| Commits en la rama de integración | 722 | `git rev-list --count <rama>` |
| Migraciones de base de datos | 20 | `git ls-tree -r --name-only <rama> -- backend \| grep -c 'versions/.*\.py'` |
| Invariantes declarados | 16 | identificadores `INV-NNN` distintos en los documentos de decisiones y arquitectura |
| Invariantes sin test propio | 2 | líneas activas del fichero de excepciones que lee el gate de invariantes |

## Lo que estas cifras no dicen

- **No son resultados de ejecución.** El número de funciones de test no equivale a tests en verde. La última ejecución completa registrada en la rama de integración (06/11/2026) dio 1.345 superados, 32 fallos esperados y 0 fallos; desde entonces la suite ha crecido y las ejecuciones se hacen por módulo.
- **Existe un manifiesto de fallos conocidos.** Los tests en rojo aceptados están listados con su motivo. Un gate impide que la lista crezca sin decisión.
- **La rama de la demo es otra.** La demo publicada sale de una rama propia que lleva pantallas y pruebas que el producto todavía no tiene. No se cuenta aquí.
- **No hay métricas de uso.** No hay clientes en producción, así que no hay volúmenes, latencias ni disponibilidad que publicar.

## Comprobaciones de disponibilidad

| Dirección | Respuesta | Fecha | Comando |
|---|---|---|---|
| `https://demo.resols.es` | 307, redirige a la pantalla de entrada | 23/12/2026 | `curl -s -o /dev/null -w "%{http_code} %{redirect_url}" https://demo.resols.es` |
| `https://resols.es` | 301 hacia `www.resols.es` | 23/12/2026 | `curl -s -o /dev/null -w "%{http_code}" https://resols.es` |
| `https://www.resols.es` | 200 | 23/12/2026 | `curl -s -o /dev/null -w "%{http_code}" https://www.resols.es` |
