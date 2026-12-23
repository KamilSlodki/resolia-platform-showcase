# Plataforma RESOLS: el producto

Producto de RESOLS para estudios de arquitectura e ingeniería. Arquitectura y desarrollo de software: SatData Solutions.

## Para quién es

Estudios que ya trabajan con un gestor de proyectos, un ERP de facturación y una unidad documental, y que no quieren cambiar ninguno de los tres. La dirección necesita saber cada lunes qué se ha movido, qué se ha quedado parado y qué tiene que decidir, sin pedir a nadie que prepare un informe.

## Principio

**Las herramientas del estudio siguen igual.** La plataforma se coloca encima, lee de ellas y no escribe en ellas. Si mañana se apaga, el estudio conserva sus herramientas tal como estaban.

De ese principio salen las demás reglas:

1. Cada dato tiene un dueño. Las horas y las tareas son del gestor de proyectos; las facturas y los cobros, del ERP; el documento vigente, de la unidad documental. La plataforma es dueña solo de lo que nace en ella: acuerdos validados, plan de fases, cartera comercial, avisos.
2. Las cifras se derivan, no se copian a mano. Cada una lleva su fuente y su fecha de corte.
3. La IA redacta borradores. Lo que no ha validado una persona no existe como dato.
4. Ningún modelo calcula ni decide importes, horas, facturas o cobros.

## Módulos

| Módulo | Qué resuelve | Fuente del dato |
|---|---|---|
| Inicio y cuadro de mando | Lo principal de cada módulo de un vistazo: facturado, pendiente de cobro, proyectos con atraso, margen, horas | Derivado |
| Centro de operaciones | Qué leyó el sistema, qué detectó y qué espera decisión | Registro de ejecuciones |
| Ficha de proyecto | Fases, horas, económico, documentos y reuniones de un proyecto | Gestor de proyectos, ERP, plataforma |
| Avisos | Cobro vencido, hito sin facturar, fase con atraso, sobrecarga, acuerdo vencido | Reglas deterministas |
| Carga del equipo | Ocupación por persona y semana; plan de fases; simulación de un encargo nuevo | Gestor de proyectos y plan escrito en la plataforma |
| Facturación y cobros | Hitos del contrato frente a lo facturado y lo cobrado | ERP y contrato |
| Cuadro del comité | Objetivos versionados y cierre del mes guardado como foto inmutable | Derivado; sin IA |
| Cartera comercial | Oportunidades antes del encargo, etapas configurables, pronóstico | Plataforma |
| Reuniones y actas | Orden del día generado por reglas; acuerdos propuestos por IA y validados | Transcripción subida por una persona |
| Ofertas y contratos | Documentos desde plantilla versionada, con render determinista | Plataforma |
| Control documental | Hallazgos sobre nombres y versiones | Metadatos de la unidad documental |
| Revisión de memorias | Comprobaciones deterministas y extracción con IA cotejada | Documento subido |
| Viabilidad | Parcelas sobre mapa | Servicio público de catastro |
| Modelo del proyecto | Visor IFC en el navegador | Modelo del proyecto |
| Conexiones | Estado de cada fuente, derivado en lectura | Registro de conciliaciones |

## Cómo se ve un aviso

Un aviso no es una notificación. Es un caso con recorrido:

1. **Lee.** La conciliación trae una factura emitida y la fase a la que corresponde.
2. **Cruza.** La plataforma la une al hito del contrato por el código del proyecto. Nunca por nombre.
3. **Detecta.** Una regla con umbral configurable por cliente dice que el cobro está vencido.
4. **Propone.** Si procede, se prepara un borrador de recordatorio, marcado como propuesta.
5. **Espera decisión.** Una persona valida, aplaza o descarta. La decisión queda registrada con su autor y su instante.

En la demo, ese recorrido se puede reproducir paso a paso y cada parada enlaza con la pantalla de la que sale.

## La demo

La demostración es la propia plataforma con un cliente de demostración. No es una maqueta ni un vídeo.

- Los datos son ficticios y están escritos a mano: un estudio inventado, sus proyectos, sus personas y sus importes.
- Lo simulado se marca como simulado en pantalla y en el código. Una cifra simulada no puede presentarse como definitiva.
- Las rutas propias de la demo solo responden al cliente de demostración. Cualquier otro recibe un 404.
- Se resiembra cada noche, de modo que cada visita empieza en el mismo estado.

Dirección: [demo.resols.es](https://demo.resols.es). Acceso bajo petición.

## En desarrollo: el sistema al que se le habla

La línea abierta es pasar de un cuadro de mando que se consulta a un sistema que avisa y al que se le pregunta por mensajería. Tres piezas:

| Pieza | Qué es | Estado |
|---|---|---|
| Actividad | La portada enseña lo que el sistema ha hecho desde ayer | En la demo |
| Expediente | Cada aviso con su causa, su propuesta, su decisión y su cierre | En la demo |
| Conversación | Preguntar por mensaje y recibir cifras con su fuente; encargar trabajo a los agentes | Vista simulada en la demo; canal real en diseño |

La regla del producto se mantiene en el canal: una respuesta lleva su fuente y su fecha de corte, y ninguna acción con consecuencia se ejecuta sin que una persona la confirme.

## Estado

Producto construido y probado; demo desplegada, con acceso bajo petición. No hay clientes en producción ni datos reales en la plataforma.
