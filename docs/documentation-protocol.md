# Protocolo de documentación

El proyecto mantiene un sistema documental de cinco capas. Este repositorio publica una proyección curada de ese sistema, no el sistema completo: el código, las decisiones literales y los procedimientos de operación son privados.

## Las cinco capas y dónde se ven aquí

| Capa | Qué es en el proyecto | Qué se publica aquí |
|---|---|---|
| **Arquitectura (arc42)** | Documento de arquitectura con principio, contenedores, módulos canónicos, inventario de efectos con consecuencia externa, autoridad del dato, seguridad, observabilidad y dependencias | [docs/overview.md](overview.md) y [docs/architecture.md](architecture.md) |
| **C4** | Niveles de contexto y contenedores | [assets/diagrams/c4-context.mmd](../assets/diagrams/c4-context.mmd), [assets/diagrams/c4-container.mmd](../assets/diagrams/c4-container.mmd) y tres diagramas de flujo en la misma carpeta |
| **Decisiones (ADR)** | 35 decisiones registradas con contexto, alternativas y consecuencias | Cinco, resumidas en el [README](../README.md#decisiones-de-arquitectura-seleccionadas). El texto literal no se publica |
| **Procedimientos de operación** | Manual de operación, plantilla de alta de cliente, procedimiento de publicación y vuelta atrás de la demo | Se mencionan; su contenido no se publica |
| **Incidentes y retrospectivas** | Informes de ejecución por tarea y retrospectivas | Seis, reescritos como [retos técnicos](../README.md#retos-técnicos-resueltos) con síntoma, causa raíz, corrección y lección |

Además de esas cinco:

| Documento del proyecto | Para qué sirve |
|---|---|
| Estado | Dónde está el proyecto hoy, con la fecha de la última verificación |
| Catálogo de funciones | Todas las funciones del producto, con su estado, si están en la demo y dónde viven en el código. Un gate impide tocar una función sin actualizar su entrada |
| Especificación de tarea | Una por tarea: alcance, clase de riesgo, contrato funcional si hay dinero o estado, esfuerzo estimado y criterio de cierre |
| Modelo de amenazas | STRIDE por frontera, con cada celda resuelta en un test, un pendiente con fecha o un riesgo registrado |
| Registro de licencias | Cada dependencia añadida, con su licencia y la obligación que impone |
| Preguntas abiertas | Lo que está sin decidir y quién lo decide |

## Reglas que se aplican

- **El estado se declara desde la evidencia.** Una afirmación de estado lleva el commit o la ejecución que la sostiene. Las cifras de este repositorio siguen la misma regla: [docs/metrics.md](metrics.md).
- **Ningún documento huérfano.** Un gate falla si un documento no está enlazado desde el índice.
- **Una decisión no se edita: se sustituye.** Las decisiones son solo de adición.
- **Lo que no se sabe se dice.** Un dato sin verificar se marca como tal en lugar de redondearlo hacia el lado favorable.
- **Ningún dato real de un cliente entra en el repositorio.** Los datos de prueba se escriben a mano y se marcan como ficticios.

## Qué se ha dejado fuera y por qué

| Fuera | Motivo |
|---|---|
| Código fuente, pruebas y configuración de despliegue | Producto comercial |
| Texto literal de decisiones, prompts y umbrales de las reglas | Lógica propia del producto |
| Cualquier dato de un cliente | No es público y no hace falta para explicar el sistema |
| Direcciones de servidores, credenciales y cuentas de la demo | Seguridad |
| Modelos IFC | La demo usa modelos de ejemplo públicos; aquí solo se cita el que tiene licencia estándar |

## Disciplina común a los proyectos de SatData Solutions

Este proyecto comparte método con el resto del portfolio:

- Un cuerpo de protocolos de ingeniería común: ciclo de cambio por etapas, verificación posterior al desarrollo en cuatro niveles, gates previos a la integración y al despliegue, zonas congeladas y prevención de regresiones, y diseño de prompts con capa de guarda.
- Revisión adversarial: quien audita un cambio no es quien lo construyó, y un hallazgo no se publica sin intentar refutarlo.
- Tests de contrato escritos sin leer la implementación para todo lo que mueve dinero o estado.
- Gates con autoprueba: cada uno demuestra que puede fallar.
- Idioma y tono: español en la documentación, inglés en el código, sin adornos.

Más proyectos: [github.com/KamilSlodki/satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio).
