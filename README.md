# Plataforma RESOLS

**Sistema multicliente de inteligencia operativa para estudios de arquitectura e ingeniería: conectores de solo lectura sobre el gestor de proyectos y el ERP del estudio, conciliación nocturna con cola idempotente, aislamiento por cliente forzado en la base de datos, una ficha única por cifra (fuente, fecha de corte y estado) y una IA que solo propone borradores que valida una persona.**

Producto de [RESOLS](https://www.resols.es/). Arquitectura y desarrollo de software: [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/), SatData Solutions · Valencia, España.

[![Estado](https://img.shields.io/badge/estado-demo%20desplegada%20%C2%B7%20acceso%20bajo%20petici%C3%B3n-blue.svg)](#estado)
[![Role](https://img.shields.io/badge/role-Forward%20Deployed%20AI%20Engineer-blueviolet.svg)](#contacto)
[![ADR](https://img.shields.io/badge/ADR-35%20registradas-orange.svg)](#decisiones-de-arquitectura-seleccionadas)
[![Tests](https://img.shields.io/badge/tests%20backend-2.200%2B-success.svg)](docs/metrics.md)
[![Stack](https://img.shields.io/badge/stack-FastAPI%20%7C%20Next.js%20%7C%20PostgreSQL-informational.svg)](#stack)

| 2.200+ funciones de test de backend | 35 decisiones de arquitectura registradas | 35+ tareas con especificación |
|:---:|:---:|:---:|
| más 90 ficheros de test de frontend (unitarios, de contrato y de navegador real) | cada una con su contexto, sus alternativas y sus consecuencias | 700+ commits en la rama de integración entre el 24/10 y el 25/11/2026 |

Cifras contadas el 23/12/2026, redondeadas a la baja. Comando y fecha de corte de cada una: [docs/metrics.md](docs/metrics.md).

![Cuadro de mando de la demo: seis cifras, cada una con el sistema del que sale](assets/screenshots/01-cuadro-de-mando.png)

> **Qué es esto.** El código es privado. Este repositorio enseña el comportamiento, la arquitectura y las decisiones. Todas las capturas son del cliente de demostración de la plataforma: proyectos, personas, sociedades e importes son inventados. La pantalla marca como simulados el Centro de operaciones y el canal de mensajería; el resto no lleva marca, por eso se avisa aquí.
>
> **Para clientes B2B** — un sistema que se instala encima de las herramientas que el estudio ya usa, sin escribir en ellas, y que deja cada cifra con su origen a la vista.
>
> **Para equipos de IA aplicada** — un único punto de llamada al modelo, activación por cliente solo con evaluación superada, capa de guarda determinista fuera del modelo y validación humana obligatoria antes de que nada exista como dato.

---

## Estado

| | |
|---|---|
| **Demo** | Desplegada en [demo.resols.es](https://demo.resols.es). Acceso bajo petición: la dirección redirige a la pantalla de entrada (comprobado el 23/12/2026) |
| **Web del producto** | [www.resols.es](https://www.resols.es/) (responde, comprobado el 23/12/2026) |
| **Clientes** | No hay ningún cliente en producción ni con datos reales |
| **Datos** | Solo el cliente de demostración, con datos ficticios escritos a mano |
| **Código** | Repositorio privado. Rama de integración con CI; la demo publicada sale de una rama propia |

Lo que sí está construido y probado es el producto: los conectores, la conciliación, los avisos, los módulos y la capa de IA se prueban contra una base de datos real y contra simuladores de las fuentes. La última ejecución completa registrada (06/11/2026) dio 1.345 superados, 32 fallos esperados y 0 fallos; después se ha probado por módulo. Lo que falta es la primera puesta en marcha con datos de un estudio.

## El problema

Un estudio de arquitectura de tamaño medio lleva los proyectos en un gestor de tareas, las facturas en un ERP, los documentos en una unidad compartida y los acuerdos en las cabezas de quienes fueron a la reunión. Cada herramienta es correcta por separado. Lo que nadie ve es lo que pasa entre ellas:

- una fase terminada en el gestor que nadie ha facturado;
- una factura vencida de un proyecto que sigue consumiendo horas;
- una persona al 150 % de carga dentro de tres semanas;
- un acuerdo de comité que no se convirtió en tarea.

La respuesta habitual es cambiar de herramientas o montar una hoja de cálculo que alguien mantiene a mano. Las dos fallan por lo mismo: piden al estudio más trabajo del que ahorran.

## Qué hace

La plataforma lee, cruza y avisa. El estudio sigue trabajando donde trabaja.

| Función | Qué entrega |
|---|---|
| Conectores de solo lectura | Proyectos, tareas y horas del gestor; facturas y cobros del ERP; metadatos de la unidad documental |
| Conciliación nocturna | Una pasada completa por fuente; lo que llegó por webhook durante el día se confirma o se corrige |
| Avisos | Reglas deterministas sobre cobros, facturación pendiente, fases con atraso y sobrecarga. Cada aviso tiene estados, responsable y cierre |
| Cuadro de mando y cuadro del comité | Cifras derivadas en lectura, cada una con su fuente y su fecha de corte; cierre mensual guardado como foto inmutable |
| Carga del equipo | Ocupación por persona y semana, plan de fases y simulación de si cabe un encargo nuevo |
| Cartera comercial (CRM) | Oportunidades antes del encargo, etapas configurables por cliente, pronóstico |
| Actas y acuerdos | La IA propone acuerdos desde la transcripción; una persona valida cada uno |
| Control documental | Hallazgos sobre la convención de nombres y versiones, leyendo solo metadatos |
| Revisión de memorias | Comprobaciones deterministas más extracción con IA cotejada por la plataforma |
| Modelo del proyecto | Visor IFC en el navegador, con sombras y corte de planta |

En desarrollo: gestionar el sistema por mensajería, preguntando y encargando trabajo a los agentes desde el canal que el estudio ya usa. Hoy la demo lo enseña como una vista simulada, marcada como tal; el canal real está en diseño.

## Lo diferencial, comprobado en el código

Cada fila se ha verificado leyendo el código antes de escribirla.

| Garantía | Cómo se cumple |
|---|---|
| **El sistema no escribe en las herramientas del cliente** | Todos los conectores comparten un cliente HTTP que rechaza cualquier método distinto de GET antes de tocar la red. La única excepción es el intercambio de credencial de la unidad documental, que es una petición de autenticación y no toca datos. Cada conexión nace en modo de ensayo: lee, informa y no guarda nada de negocio hasta que alguien la pasa a activa |
| **La conciliación manda; el webhook adelanta** | Cola persistente sobre PostgreSQL con reclamo `SKIP LOCKED`, arrendamiento, reintentos con espera creciente y registro de auditoría en cada transición. Un listado que desaparece corta la pasada: nunca se lee como lista vacía |
| **Cada cifra dice de dónde sale** | Un solo módulo construye la ficha de métrica: valor, fuente, fecha de corte y estado (`definitivo`, `provisional`, `obsoleto`). El estado es una máquina de estados pura; una cifra sin fuente no se sirve. La web no calcula |
| **Un cliente no ve a otro** | Toda tabla de negocio lleva `tenant_id` con seguridad por filas activada y forzada. El rol de la aplicación no puede saltársela. Las claves foráneas incluyen el `tenant_id`, así que una fila no puede apuntar a otro cliente ni por error |
| **El cliente no está en el código** | Un gate rechaza el commit si el nombre de un cliente aparece en un módulo, una tabla, una ruta o una variable. Lo propio de cada cliente (marca, etapas, umbrales, plantillas) es configuración en base de datos |
| **La IA propone y una persona valida** | Un único punto de llamada al modelo. Antes de llamar: IA activa para ese cliente, evaluación del cliente superada para esa versión del prompt y ese modelo, presupuesto de tokens sin agotar. Después: una capa de guarda determinista que exige evidencia literal en la transcripción y, en los acuerdos de reunión, descarta cifras, datos personales y frases de acción ejecutada. La IA no calcula ni decide importes, horas ni cobros. En la demo, el recordatorio de cobro aparece como redactado por IA con las cifras de la factura; es una simulación |
| **La demo no contamina el producto** | La demostración es la propia plataforma con un cliente de demostración. Sus rutas viven en un paquete aparte y responden 404 a cualquier otro cliente |
| **El dato se actualiza sin recargar** | Sondeo con cursor cada 15 segundos mientras la página está visible; se detiene al ocultarla. El canal por eventos del servidor está planificado y no construido |

## Arquitectura

Monolito modular con cuatro contenedores. Diagramas completos y flujos en [docs/architecture.md](docs/architecture.md).

```mermaid
flowchart LR
    subgraph Fuentes["Herramientas del estudio (solo lectura)"]
        GP["Gestor de proyectos"]
        ERP["ERP de facturación"]
        DOC["Unidad documental"]
    end
    WH["Webhook firmado<br/>adelanta el dato"]
    NOC["Conciliación nocturna<br/>es la que manda"]
    COLA["Cola persistente<br/>idempotente"]
    CAN["Modelo canónico"]
    REG["Reglas de aviso"]
    FICHA["Ficha de métrica<br/>valor + fuente + corte + estado"]
    CM["Cuadro de mando"]
    AV["Avisos con su rastro"]
    P["Una persona decide"]

    GP --> WH
    ERP --> WH
    GP --> NOC
    ERP --> NOC
    DOC --> NOC
    WH --> COLA
    NOC --> COLA
    COLA --> CAN
    CAN --> REG
    CAN --> FICHA
    FICHA --> CM
    REG --> AV
    AV --> P
```

| Diagrama | Fichero |
|---|---|
| C4 nivel 1, contexto | [assets/diagrams/c4-context.mmd](assets/diagrams/c4-context.mmd) |
| C4 nivel 2, contenedores | [assets/diagrams/c4-container.mmd](assets/diagrams/c4-container.mmd) |
| Flujo del dato, de la fuente al cuadro de mando | [assets/diagrams/flujo-del-dato.mmd](assets/diagrams/flujo-del-dato.mmd) |
| Borrador con IA y validación humana | [assets/diagrams/flujo-borrador-ia.mmd](assets/diagrams/flujo-borrador-ia.mmd) |
| Aislamiento multicliente | [assets/diagrams/aislamiento-multicliente.mmd](assets/diagrams/aislamiento-multicliente.mmd) |

## La demo, en pantalla

Capturas de la versión del 19/11/2026. La demo publicada hoy tiene un menú más corto; los datos son del mismo cliente de demostración.

| | |
|---|---|
| ![Centro de operaciones en tema claro](assets/screenshots/02-centro-de-operaciones-tema-claro.png) | ![Un caso con su trayectoria y el borrador propuesto](assets/screenshots/03-caso-con-borrador-y-validacion.png) |
| **Centro de operaciones.** Qué leyó el sistema durante la noche, qué detectó cada agente y qué espera decisión. | **Un caso.** A la izquierda, de qué lecturas sale el aviso. A la derecha, el borrador que propone la IA. Nada se envía sin que alguien pulse «Validar». |
| ![El rastro de un dato, parada a parada](assets/screenshots/04-rastro-de-un-dato.png) | ![Mapa de procesos](assets/screenshots/05-mapa-de-procesos.png) |
| **El rastro de un dato.** De qué factura y qué fase sale una cifra, qué regla la detectó y quién decide. | **Mapa de procesos.** Las fuentes entran como «solo lectura»; cada flujo dice cuántos pasos esperan validación. |
| ![Carga del equipo por semana y cola de avisos](assets/screenshots/06-carga-del-equipo-y-avisos.png) | ![Vista simulada del canal de mensajería](assets/screenshots/07-vista-del-canal-de-mensajeria.png) |
| **Carga y avisos.** La sobrecarga se marca con color y con un símbolo, no solo con color. | **Canal de mensajería (vista simulada).** Cada respuesta cita su fuente y su fecha de corte. La pantalla avisa de que no se envía nada a ningún teléfono. |

## Stack

| Capa | Tecnología |
|---|---|
| API | Python 3.12, FastAPI, SQLAlchemy 2, Pydantic 2, Alembic |
| Worker | Python, el mismo código que la API: conciliación, cola, avisos, ejecuciones de IA |
| Web | Next.js 16 (App Router), React 19, TypeScript, Tailwind 4, ECharts 6, MapLibre GL |
| Modelo 3D | three.js, That Open Fragments y web-ifc (WebAssembly), servidos del mismo origen |
| Base de datos | PostgreSQL 16 con PostGIS; seguridad por filas |
| IA | Adaptador propio con proveedor por cliente (Anthropic u OpenAI) y un proveedor falso para pruebas |
| Pruebas | pytest contra base de datos real, vitest, Playwright en navegador real con axe (WCAG AA) |
| Entrega | Docker Compose, proxy Caddy con TLS, GitHub Actions |

## Retos técnicos resueltos

### 1. Una página protegida que contestaba 200 (noviembre de 2026)

- **Síntoma**: pantallas que debían responder 404 o redirigir al login devolvían 200 con el contenido de carga.
- **Causa raíz**: el esqueleto de carga estaba por encima de la decisión de acceso. En Next 16, un `notFound()` o un `redirect()` lanzado dentro de un límite de `Suspense` llega cuando la cabecera 200 ya ha salido.
- **Fix**: toda decisión de acceso se toma antes del límite de streaming. Un test unitario recorre las pantallas y falla si alguna decide el acceso dentro, y el recorrido de punta a punta comprueba los códigos reales.
- **Lección**: el código de estado forma parte del contrato de seguridad. Si un marco puede cambiarlo sin que cambie lo que se ve, hace falta una prueba que mire la respuesta y no la pantalla.

### 2. La demo avanzaba a un tercio del ritmo necesario (noviembre de 2026)

- **Síntoma**: cuatro pantallas de producto en dos días cuando la demo necesitaba seis. Cuelgues de 15 a 20 minutos y fallos de autenticación que no existían.
- **Causa raíz**: medida, no supuesta. Varios agentes de desarrollo ejecutaban la suite a la vez contra la misma base de pruebas: los `TRUNCATE` de uno esperaban a transacciones abiertas de otro. Además, cada pieza pasaba la ceremonia completa en serie y la suite entera se repetía sin caché.
- **Fix**: una base de pruebas y un puerto por copia de trabajo. Pruebas por niveles: durante la construcción solo la carpeta del módulo; la suite completa una vez, al cerrar. Régimen de demo explícito: el contrato previo se exige solo para dinero y para clientes reales, con una auditoría conjunta al final y la deuda registrada con identificador.
- **Lección**: cuando el trabajo en paralelo va lento, lo primero es buscar el recurso compartido. Y el rigor se dosifica por riesgo: aplicar el máximo a todo no es más seguro, es más lento.

### 3. La demo y el producto se habían separado en 147 commits (noviembre de 2026)

- **Síntoma**: la rama publicada llevaba decisiones de marco (menú, entrada, tema) que el producto no tenía, y al producto le faltaban esas piezas mientras a la demo le faltaba casi un mes de producto.
- **Causa raíz**: las mejoras pedidas viendo la demo se construían en la rama de la demo. No había frontera escrita entre lo que es demostración y lo que es producto.
- **Fix**: el marco se llevó al producto como tarea propia, con auditoría y pruebas en navegador contra un cliente real. Regla desde entonces: la demo solo cambia dentro de su paquete y sus pantallas, detrás de la guarda del cliente de demostración; un cambio del núcleo que pida la demo es producto y entra por el camino del producto.
- **Lección**: una demo es una rama de larga vida con público. Si no tiene frontera, acaba siendo un segundo producto que nadie mantiene.

### 4. Un documento de 946 bytes que ocupaba 60 MB en memoria (noviembre de 2026)

- **Síntoma**: la auditoría de la revisión de memorias encontró un documento Word mínimo que, al procesarse, expandía entidades hasta 60 MB.
- **Causa raíz**: la defensa contra DTD buscaba la cadena en los bytes del fichero. Un documento en UTF-16 no contiene esa secuencia de bytes y pasaba el filtro.
- **Fix**: el rechazo se hace en el analizador XML, que ve la declaración sea cual sea la codificación. El caso quedó como test.
- **Lección**: validar un formato buscando cadenas en bytes no es una defensa. La regla se aplica donde el formato ya está interpretado.

### 5. Importes visibles para quien no debía verlos (noviembre de 2026)

- **Síntoma**: un usuario sin permiso sobre dinero no veía los importes en el módulo económico, pero sí en los títulos de los avisos y en su hilo.
- **Causa raíz**: el permiso se comprobaba por pantalla. Los avisos llevaban el importe dentro del texto y llegaban por otra ruta.
- **Fix**: una única regla que clasifica qué avisos son de dinero y se aplica en el punto donde se sirve el hecho, sea cual sea la ruta que lo pide.
- **Lección**: un permiso sobre un dato se aplica en el dato. Si se aplica en la pantalla, cada pantalla nueva es una fuga posible.

### 6. Una personalización que desaparecía cada madrugada (noviembre de 2026)

- **Síntoma**: el día de una presentación, el cliente de demostración había perdido su marca.
- **Causa raíz**: la demo se resiembra cada noche para volver a un estado conocido. La marca se había puesto a mano por línea de comandos y la resiembra la reponía a su valor inicial.
- **Fix**: la personalización se encadena a la resiembra, y el procedimiento quedó en el manual de operación de la demo.
- **Lección**: en un entorno que se regenera, lo que no está en la semilla no existe. Todo cambio manual necesita una respuesta a «¿qué pasa esta noche?».

## Decisiones de arquitectura seleccionadas

| Decisión | Qué se decidió | Por qué importa |
|---|---|---|
| Conectores de solo lectura | Credencial de solo lectura, conexión que nace en modo de ensayo, conciliación nocturna como fuente y webhooks solo para adelantar | El estudio puede conectar sus herramientas sin riesgo: lo peor que puede pasar es que la plataforma no lea |
| Aislamiento estructural en la base de datos | Claves foráneas y únicas con `tenant_id`, y una guarda derivada del catálogo que falla si una tabla nueva no lo cumple | El aislamiento no depende de que cada consulta se acuerde de filtrar |
| Una sola ficha de métrica | Fuente, corte y frescura en un único módulo; la web no calcula; lo simulado nunca es definitivo | Dos pantallas no pueden dar dos valores distintos de la misma cifra |
| Módulo de IA con interruptor por cliente | Apagado por defecto; se activa solo con una evaluación superada con datos de ese cliente; capa de guarda con evidencia literal | La IA es una capacidad que se gana cliente a cliente, no una opción que se enciende |
| El estado de una conexión se deriva, no se guarda | Tabla cerrada de estados calculada en lectura; nada se pinta como conectado sin una conciliación dentro de su ventana | Un indicador verde guardado en base de datos puede mentir durante días |

## Seguridad y cumplimiento

- **Identidad**: entrada federada (OIDC) para el estudio y cuenta local con segundo factor para la administración. Cookies `HttpOnly`; sin tokens en el navegador. Bloqueo progresivo por correo y por dirección de origen; todas las negativas responden igual.
- **Autorización**: rol, cliente, sociedad y proyecto en la capa de servicio, con la seguridad por filas de PostgreSQL como segunda barrera. Las rutas están cerradas por defecto y un test recorre el árbol de rutas.
- **Secretos**: fuera del repositorio; las credenciales de cada cliente se guardan cifradas con una clave externa.
- **Webhooks**: firma verificada siempre; el procesamiento es asíncrono.
- **Modelo de amenazas**: STRIDE por frontera del sistema. Cada celda termina en un test, en un pendiente con fecha o en un riesgo aceptado y registrado.
- **RGPD**: la plataforma actúa como encargada del tratamiento por cuenta del estudio (art. 28). Contrato de encargo e inventario de subencargados antes del primer dato real. Datos personales enmascarados en los registros; las transcripciones nunca van a los registros.
- **ISO/IEC 27001**: se usa como marco de control desde el inicio. No hay certificación ni se afirma.
- **Accesibilidad**: pruebas automáticas con axe (WCAG 2.2 AA) en los dos temas y a 390 px de ancho.
- **Portabilidad**: exportación completa de los datos de un cliente, probada en el recorrido de punta a punta.

## Operación y límites

| | |
|---|---|
| Demo | Un servidor propio con proxy y TLS. Se resiembra cada noche. Copia de la versión anterior y vuelta atrás documentada en cada publicación |
| Producción | Diseñada y no desplegada: dos servidores dedicados en la UE, copias con recuperación a un punto en el tiempo en dos almacenamientos (uno inmutable, en otro proveedor) y restauración mensual automática como condición de aceptación |
| Observabilidad | Registros estructurados sin secretos; contadores por fuente (última sincronización buena, duración, filas), cola pendiente, consumo de API por cliente y mes, ejecuciones de IA y su coste, incidencias de calidad del dato abiertas |
| Objetivos de servicio | Propuestos para el piloto y todavía sin medir: disponibilidad mensual del 99,5 %, conciliación terminada antes de las 07:00, punto de recuperación de 24 horas o menos |
| Presupuesto de llamadas | Cada petición a una fuente se descuenta antes de enviarse. Con el presupuesto mensual agotado no sale ninguna |

Lo que no hace, o todavía no:

- No hay ningún cliente con datos reales. Todo lo que se ve es el cliente de demostración.
- No escribe en las herramientas del estudio. Es una decisión de diseño.
- El dato en vivo es por sondeo. El canal por eventos del servidor no está construido.
- El canal de mensajería de la demo es una vista simulada.
- Los objetivos de servicio están propuestos; no hay mediciones de producción que enseñar.
- 2 de los 16 invariantes declarados siguen sin test propio. Están listados con fecha límite en un fichero que el gate lee: un invariante sin test y fuera de esa lista rompe el commit.

## Cómo se construye

Cada cambio sigue el mismo camino: especificación de la tarea, rama propia, construcción, auditoría del diff por un agente distinto del que construyó y cierre con evidencia.

- **Contrato antes del código** donde hay dinero o estado: transiciones, postcondiciones, idempotencia y qué pasa si falla a medias. Los tests del contrato los escribe un agente que no lee la implementación, y quien construye no puede editarlos.
- **Gates deterministas** en cada commit y en CI: invariantes con test, zonas congeladas, índice de documentos, literales de cliente, catálogo de funciones, migraciones con una sola cabeza, coste del CI, estimaciones calibradas y vulnerabilidades de terceros. Cada gate tiene una autoprueba que demuestra que puede fallar.
- **Fallos conocidos a la vista**: los tests en rojo aceptados viven en un manifiesto con su motivo. El manifiesto solo puede encogerse.
- **Guardarraíles visuales como tests**: contraste, color, tiempos de animación y pureza de las fichas de métrica se comprueban en la suite unitaria.

Sistema documental y cómo se proyecta en este repositorio: [docs/documentation-protocol.md](docs/documentation-protocol.md).

## Más detalle

- [docs/overview.md](docs/overview.md): el producto, módulo a módulo.
- [docs/architecture.md](docs/architecture.md): diagramas C4, flujos y garantías.
- [docs/metrics.md](docs/metrics.md): cada cifra con su comando y su fecha.

## Créditos de terceros

- La demo abre en su visor el modelo «Duplex Apartment»: BSI (2020) "Duplex Apartment Test Files", buildingSMART International, licencia CC BY 4.0, sin modificar. Este repositorio no incluye ningún modelo IFC.
- Wrike, Holded y Google Drive son marcas de sus titulares. Se nombran como fuentes de datos; no hay relación comercial con ellos.

## Contacto

Kamil Slodki · SatData Solutions · Valencia, España
[solutions.satdata@gmail.com](mailto:solutions.satdata@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kamil-adrian-slodki/) · [Más trabajos](https://github.com/KamilSlodki/satdata-portfolio)

Para contratar la plataforma: [www.resols.es](https://www.resols.es/). RESOLS es la marca que la comercializa.

---

<sub>© 2026 SatData Solutions. Todos los derechos reservados. RESOLS es una marca de su titular. Última actualización: 23 de diciembre de 2026.</sub>
