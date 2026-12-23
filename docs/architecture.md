# Arquitectura

Monolito modular con cuatro contenedores. La decisión es deliberada: un equipo pequeño, un dominio con muchas relaciones entre módulos y la necesidad de transacciones que crucen varios de ellos. Los microservicios habrían añadido red y despliegue sin quitar ningún problema.

## C4 nivel 1: contexto

```mermaid
flowchart TB
    subgraph personas["Personas"]
        direccion["Dirección del estudio<br/>decide sobre avisos y borradores"]
        equipo["Equipo del estudio<br/>proyectos, horas, actas"]
        admin["Operador de la plataforma<br/>altas, conexiones, vigilancia"]
    end

    resolia["<b>Plataforma ResolIA</b><br/>concilia, avisa, propone<br/>y deja rastro de cada cifra"]

    subgraph fuentes["Fuentes, solo lectura"]
        gestor["Gestor de proyectos<br/>(Wrike)"]
        erp["ERP de facturación<br/>(Holded)"]
        drive["Unidad documental<br/>(Drive)"]
    end

    subgraph servicios["Entradas y salidas"]
        grab["Transcripciones<br/>de reuniones"]
        llm["Proveedor de LLM<br/>por cliente, apagado por defecto"]
        chat["Canal de avisos<br/>del estudio"]
    end

    direccion -->|"valida, aplaza o descarta"| resolia
    equipo -->|"consulta y completa"| resolia
    admin -->|"opera"| resolia
    resolia -->|"GET"| gestor
    resolia -->|"GET"| erp
    resolia -->|"GET metadatos"| drive
    grab -->|"las sube una persona"| resolia
    resolia -->|"contexto mínimo"| llm
    resolia -->|"webhook"| chat

    classDef sistema fill:#1f4e79,stroke:#7fb2e5,color:#ffffff
    class resolia sistema
```

## C4 nivel 2: contenedores

```mermaid
flowchart TB
    usuario["Persona del estudio"]

    subgraph plataforma["Plataforma ResolIA"]
        proxy["<b>Proxy con TLS</b> · Caddy<br/>única superficie pública"]
        web["<b>Web</b> · Next.js, React, TypeScript<br/>pinta fichas de métrica, no calcula cifras"]
        api["<b>API</b> · Python, FastAPI<br/>monolito modular"]
        worker["<b>Worker</b> · Python<br/>conciliación nocturna, cola, avisos, IA"]
        db[("<b>PostgreSQL + PostGIS</b><br/>RLS forzada, cola SKIP LOCKED, auditoría")]
    end

    fuentes["Herramientas del estudio<br/>gestor, ERP, unidad documental"]
    llm["Proveedor de LLM<br/>por cliente"]

    usuario -->|"HTTPS"| proxy
    proxy -->|"HTTP interno"| web
    web -->|"llamadas de servidor"| api
    api -->|"rol sin BYPASSRLS"| db
    worker -->|"reclama trabajos"| db
    worker -->|"solo GET, con presupuesto"| fuentes
    fuentes -->|"webhooks firmados"| api
    worker -->|"adaptador único"| llm

    classDef externo fill:#555555,stroke:#999999,color:#ffffff
    class usuario,fuentes,llm externo
```

| Contenedor | Responsabilidad | Lo que no hace |
|---|---|---|
| Proxy | TLS, cabeceras de seguridad, política de contenido | No guarda estado |
| Web | Pinta lo que la API entrega | No calcula cifras ni decide accesos por su cuenta |
| API | Reglas de negocio, autorización, derivación de cifras en lectura | No llama a un modelo fuera del adaptador |
| Worker | Conciliación, cola, reglas de aviso, ejecuciones de IA | No expone ninguna superficie pública |
| Base de datos | Dato, aislamiento por filas, cola, auditoría | No es accesible desde fuera |

Los módulos de la API siguen el dominio: núcleo (identidad, autorización, auditoría, clientes, ficha de métrica), integraciones (un paquete por fuente más las piezas comunes), coordinación (reuniones, actas, avisos), economía, capacidad, cuadros, comercial, documentación, producción e IA. La demostración vive en un paquete aparte.

## Flujo del dato: de la fuente al cuadro de mando

```mermaid
flowchart LR
    subgraph Fuentes["Herramientas del estudio (solo lectura)"]
        GP["Gestor de proyectos"]
        ERP["ERP de facturación"]
        DOC["Unidad documental"]
    end

    subgraph Entrada["Entrada"]
        WH["Webhook firmado<br/>adelanta el dato"]
        NOC["Conciliación nocturna<br/>es la que manda"]
    end

    subgraph Nucleo["Núcleo"]
        COLA["Cola persistente<br/>idempotente, con reintentos"]
        CAN["Modelo canónico<br/>código de proyecto como clave"]
        DQ["Incidencias de calidad del dato"]
        REG["Reglas de aviso<br/>cobro, facturación, fase, carga"]
    end

    subgraph Salida["Lo que ve la persona"]
        FICHA["Ficha de métrica<br/>valor + fuente + corte + estado"]
        CM["Cuadro de mando y cuadro del comité"]
        AV["Avisos con su rastro"]
    end

    GP --> WH
    ERP --> WH
    GP --> NOC
    ERP --> NOC
    DOC --> NOC
    WH --> COLA
    NOC --> COLA
    COLA --> CAN
    COLA --> DQ
    CAN --> REG
    CAN --> FICHA
    REG --> AV
    FICHA --> CM
    NOC -. "reconciliado: provisional pasa a definitivo" .-> FICHA
```

Reglas del flujo:

- **Solo lectura por construcción.** Un único cliente HTTP para todos los conectores. Rechaza cualquier método distinto de GET antes de abrir la conexión.
- **La conexión nace en ensayo.** La primera pasada lee, informa de lo que habría hecho y no guarda nada de negocio. Pasarla a activa es una decisión de una persona.
- **El webhook adelanta; la conciliación manda.** Un evento durante el día deja el dato como provisional. La pasada nocturna lo confirma o lo corrige. Con el mismo corte, solo una observación conciliada sustituye a la anterior.
- **Presupuesto de llamadas.** Cada petición se descuenta antes de enviarse. Con el presupuesto agotado no sale ninguna. Los límites por minuto de cada fuente se respetan con un limitador compartido.
- **Los fallos se distinguen.** Una credencial caducada no se reintenta. Un límite de ritmo espera. Un listado que desaparece corta la pasada entera: leerlo como vacío anularía horas reales.
- **Sin decimales de coma flotante.** Los importes se leen como decimales exactos desde el primer byte.
- **Cola idempotente.** Reclamo con `SKIP LOCKED`, arrendamiento, espera creciente y límite de reintentos. Cada transición escribe el antes y el después en el registro de auditoría.

### La ficha de métrica

Toda cifra de un cuadro sale de un único módulo con la misma forma:

| Campo | Qué dice |
|---|---|
| Valor | La cifra, con su unidad |
| Fuente | El sistema del que sale |
| Corte | Hasta qué instante es cierta |
| Estado | `definitivo` (conciliada), `provisional` (aún no conciliada) u `obsoleto` (pasó su umbral de frescura) |

El estado es una máquina de estados sin efectos: recibe el reloj como parámetro, no modifica nada y solo puede envejecer un dato, nunca rejuvenecerlo. La web recibe la ficha hecha; un test unitario falla si un componente intenta calcular por su cuenta.

El estado de una conexión sigue la misma idea: no se guarda, se deriva en cada lectura a partir de la última conciliación. Nada se pinta como conectado si no hay una conciliación dentro de su ventana.

### Dato en vivo

Las pantallas que muestran actividad se actualizan por sondeo con cursor cada 15 segundos mientras la página está visible, y se detienen al ocultarla. La petición la hace el servidor de la web; el navegador no llama a la API. El canal por eventos del servidor está planificado.

## Flujo de un borrador con IA

```mermaid
sequenceDiagram
    autonumber
    participant P as Persona
    participant API as API
    participant AD as Adaptador de IA
    participant LLM as Proveedor de LLM
    participant GL as Guard Layer (determinista)
    participant BD as Base de datos

    P->>API: Sube la transcripción de la reunión
    API->>AD: Pide propuestas de acuerdos
    AD->>AD: Comprueba: IA activa para el cliente, eval del cliente superada, presupuesto de tokens
    alt Alguna comprobación falla
        AD-->>API: Bloqueado, con motivo
        API-->>P: La persona redacta a mano
    else Todo en orden
        AD->>LLM: Contexto mínimo (prompt versionado, transcripción, fecha)
        LLM-->>AD: Salida
        AD->>GL: Salida completa
        GL->>GL: Esquema cerrado, evidencia literal en la transcripción, sin cifras ni datos personales
        GL-->>AD: Propuestas válidas y descartes contados por motivo
        AD->>BD: Registra la ejecución (ids, hashes, recuentos)
        AD-->>API: Borradores
        API-->>P: Borradores marcados como propuesta
        P->>API: Valida, corrige o descarta cada uno
        API->>BD: Solo lo validado pasa a ser acuerdo, con su autor y su instante
    end
```

- **Un solo punto de llamada.** Ningún módulo importa un proveedor de modelo; todos pasan por el adaptador.
- **Apagada por defecto.** La IA se activa por cliente y por caso de uso. Un proveedor real exige una evaluación superada con datos de ese cliente para la versión vigente del prompt y el modelo concreto. Si cambia el prompt, la evaluación caduca.
- **Capa de guarda fuera del modelo.** Código puro y determinista. La salida tiene que ser un objeto con esquema cerrado. Cada propuesta se descarta si su evidencia no es un fragmento literal de la transcripción, si lleva cifras o datos personales, o si afirma una acción como ejecutada. Los descartes se cuentan por motivo.
- **Inyección.** Una instrucción dentro de la transcripción se marca como sospecha; no cambia el comportamiento.
- **Registro.** Cada ejecución deja identificadores, hashes y recuentos. Nunca el texto.
- **Sin IA sigue funcionando.** Si la IA está apagada o bloqueada, la persona redacta a mano en la misma pantalla.

## Aislamiento multicliente

```mermaid
flowchart TB
    REQ["Petición con sesión"] --> AUTH["Autenticación<br/>rutas cerradas por defecto"]
    AUTH --> AUTHZ["Autorización en la capa de servicio<br/>rol, cliente, sociedad, proyecto"]
    AUTHZ --> TX["Transacción con contexto del cliente<br/>fijado solo para esa transacción"]
    TX --> RLS["PostgreSQL: seguridad por filas forzada<br/>el rol de la aplicación no puede saltársela"]
    RLS --> FK["Claves foráneas y únicas con tenant_id<br/>una fila no puede apuntar a otro cliente"]

    subgraph Config["Lo propio de cada cliente es configuración"]
        MARCA["Marca y tema"]
        ETAPAS["Etapas, umbrales, plantillas"]
        SECR["Credenciales cifradas con clave externa"]
    end
    FK --> Config

    GATE["Gate de literales<br/>ningún nombre de cliente en código, tablas ni rutas"] -.-> Config
    DEMO["Tenant de demostración<br/>sus rutas devuelven 404 a cualquier otro cliente"] -.-> AUTHZ
```

Cuatro barreras, cada una independiente de la anterior:

1. **Autorización en la capa de servicio**: rol, cliente, sociedad y proyecto.
2. **Seguridad por filas en PostgreSQL**, activada y forzada en toda tabla de negocio. El contexto del cliente se fija por transacción. El rol con el que se conecta la aplicación no tiene permiso para saltársela, y las migraciones se ejecutan con ese mismo rol.
3. **Integridad referencial con el cliente dentro**: claves foráneas y restricciones únicas incluyen el identificador del cliente. Una guarda derivada del catálogo de la base de datos falla si una tabla nueva no lo cumple.
4. **El cliente fuera del código**: un gate rechaza cualquier nombre de cliente en módulos, tablas, rutas o variables de entorno.

Las pruebas de aislamiento se ejecutan contra una base de datos real. La seguridad por filas y el reclamo de la cola no se simulan.

## Demo separada del producto

| Regla | Mecanismo |
|---|---|
| La demo es la plataforma, no una maqueta | Mismo código, con un cliente de demostración |
| Lo de la demo no llega a un cliente real | Paquete propio; sus rutas devuelven 404 fuera del cliente de demostración |
| Lo simulado se ve | Marca en pantalla; una cifra simulada no puede ser definitiva |
| La demo no arrastra al producto | Un cambio del núcleo pedido por la demo entra como tarea de producto, con su contrato y su auditoría |
| Estado conocido | Resiembra nocturna; copia y vuelta atrás documentadas en cada publicación |

## Operación

- **Demo**: un servidor propio, proxy con TLS, resiembra nocturna y registro de accesos.
- **Producción (diseñada, no desplegada)**: dos servidores dedicados en la UE; base de datos con recuperación a un punto en el tiempo y copias en dos almacenamientos, uno de ellos inmutable y en otro proveedor; restauración mensual automatizada como condición de aceptación.
- **Observabilidad**: registros estructurados sin secretos ni transcripciones; contadores por fuente, cola, consumo de API por cliente y mes, ejecuciones de IA e incidencias de calidad del dato. Alertas definidas sobre dos conciliaciones fallidas seguidas, credencial rechazada, firma inválida y consumo de cuota.
- **Objetivos de servicio**: propuestos para el piloto, sin medir todavía.
