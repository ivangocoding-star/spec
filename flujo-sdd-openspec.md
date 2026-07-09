# Flujo SDD con OpenSpec (v2)

Documento de referencia del flujo de desarrollo basado en especificaciones (Spec-Driven Development), migrado de spec-kit a **OpenSpec**, con **fase de Discovery** añadida al inicio y una fase de **implementación agnóstica de herramienta/agente**, integrado con Azure DevOps, MCPs internos y el proceso de PMO.

Cambios principales respecto a la v1 (spec-kit):

- **spec-kit → OpenSpec**: modelo de dos carpetas (`openspec/specs/` = verdad actual, `openspec/changes/` = propuestas), spec como documento vivo en vez de spec por feature que se archiva sin más.
- **Nueva Fase 1: Discovery**: antes se asumía que la épica ya existía en DevOps. Ahora, antes de tocar DevOps, se audita AF, código y documentación existente, se determina el tipo de proyecto (greenfield / brownfield / evolutivo) y se proponen o validan la épica y las PBIs funcionales candidatas.
- **Implementación agnóstica de herramienta/agente**: `apply` (o equivalente) no está atado a una herramienta concreta. El equipo puede usar Codex, Claude Code u otra herramienta compatible, pero el flujo no reparte tareas entre IDEs/agentes distintos por tipo de trabajo.
- **Generación conjunta de artefactos**: en OpenSpec, `propose` genera de una vez `proposal.md` + specs delta + `design.md` + `tasks.md`. Las fases de revisión siguen siendo secuenciales aunque la generación no lo sea — se documenta esa diferencia con spec-kit explícitamente.

---

## 1. Visión general

El flujo combina seis elementos:

- **Discovery** como fase cero de análisis: qué hay ya (código, docs, AF previos) antes de decidir nada.
- **PMO** como origen (o validador) de los requisitos funcionales (work items en Azure DevOps).
- **OpenSpec** para estructurar el ciclo de cambio (`explore` → `propose` → `apply` → `archive`).
- **Skills MCP** para arquitectura prescriptiva y convenciones del proyecto.
- **`openspec/project.md` + `AGENTS.md`** para reglas locales y contexto del proyecto.
- **MCPs internos** para integración con Azure DevOps (creación de PBIs, Test Plans) y estimación basada en histórico.

El código y los specs viven en el repo (`openspec/specs/` es la fuente de verdad viva; `openspec/changes/` son las propuestas en curso). La gestión organizacional (épicas, PBIs, Test Plans, estimaciones) vive en Azure DevOps. Ambos sistemas se enlazan bidireccionalmente.

**Diferencia clave con spec-kit**: en spec-kit cada spec es un documento por feature que se archiva al terminar. En OpenSpec, el *delta spec* de cada cambio se funde en un spec único y vivo por capacidad (`openspec/specs/<capability>/spec.md`) cuando el cambio se archiva. Esto significa que la "fuente de verdad" del sistema se mantiene actualizada de forma continua, no como una colección de documentos históricos.

---

## 2. Esquema general del flujo

:::mermaid
graph TD
    A["Discovery: auditar contexto → discovery.md"] --> B["👤 HITL: validar épica y PBIs candidatas"]
    B --> C["Crear/actualizar épica y PBIs en Azure DevOps"]
    C --> D["Cola priorizada por PBI"]
    D --> D1["Se pasa a 'En curso'"]
    D1 --> D2["Crear rama feature/<num-pbi>-nombre"]
    D2 --> E["propose: proposal + spec delta + design + tasks"]
    E --> F["👤 HITL: proposal + spec delta + design.md + tasks"]
    F --> H["Planificación DevOps: confirmar PBIs + Task + Test Plan, estimaciones (MCP)"]
    H --> I["👤 HITL: tasks.md + estimación + Tasks técnicas en DevOps"]
    I --> J["apply: por PBI"]
    J --> K["👤 HITL: validar implementación (ejecutar test, pruebas local)"]
    K --> L["archive: spec delta se funde en specs vivos (en la rama)"]
    L --> M["PR a develop: código + spec vivo + change archivado → revisión IA"]
    M --> N["👤 HITL: revisión del PR"]
    N --> O["Merge único a develop"]
    O --> P["Cierre y trazabilidad"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class B,F,I,K,N hitl;
:::

> Vista panorámica de alto nivel: los pasos con 👤 son gates human-in-the-loop. El detalle de decisiones, bucles de iteración y sincronización con DevOps se desarrolla en las Fases 1-8 y en la sección 7 (puntos human-in-the-loop críticos).

---

## 3. Fases detalladas

### Fase 0: Preparación (una sola vez por repo)

Se ejecuta al inicializar SDD en un repo. No se repite por feature.

:::mermaid
graph LR
    A["openspec init"] --> B["openspec/ creado (specs/, changes/)"]
    A --> C["comandos de agente instalados (.claude/, .codex/, etc. según herramienta)"]
    B --> D["openspec/project.md"]
    D --> E["Contexto de proyecto, stack, convenciones"]
    F[Skills MCP existentes] --> E
    G["AGENTS.md generado/gestionado por OpenSpec"] --> E
:::

**Artefactos producidos:**

- `openspec/project.md`: stack, arquitectura, convenciones, reglas globales del proceso SDD en este repo (sustituye a `constitution.md` de spec-kit).
- `openspec/AGENTS.md`: hand-off gestionado por OpenSpec para que cualquier agente entienda el proyecto sin depender de una herramienta concreta.
- `openspec/specs/`: carpeta vacía al inicio; se irá poblando por capacidad conforme se archiven cambios.
- `openspec/changes/`: carpeta de propuestas activas (vacía al inicio).

**Decisiones de equipo a documentar en `project.md`:**

- Convenciones de nombrado de *changes* (`openspec/changes/<slug-descriptivo>/`).
- Organización de `openspec/specs/` por capacidad/dominio (ej. `auth`, `billing`, `reporting`).
- Regla de actualización de documentación: el código manda; la doc se actualiza con instrucción explícita.
- Stack tecnológico permitido y vetado.
- Idioma de specs, comentarios y commits.
- Herramienta/agente de implementación soportado para el repo o equipo (ver Fase 7).

---

### Fase 1: Discovery (NUEVA — no existe en spec-kit)

Esta fase es la que corrige la asunción de la v1 de que la épica ya existe en DevOps. Se ejecuta **antes** de tocar Azure DevOps, tanto en el arranque de SDD en un repo como, de forma más ligera, cada vez que llega una nueva iniciativa a un repo ya maduro. Su salida no es solo una épica candidata: también puede proponer PBIs funcionales candidatas, o validar que las PBIs ya existentes encajan con el AF, el código y la documentación revisada.

:::mermaid
graph TD
    A["Iniciativa / solicitud de negocio"] --> A1["Discovery: leer requisitos desde:"]
    A1 --> B["Auditoría: AF existentes (Word/PDF/work items)"]
    A1 --> C["Auditoría: código del repo"]
    A1 --> D["Auditoría: documentación existente (READMEs, ADRs, wikis)"]
    B --> E["Análisis de contexto"]
    C --> E
    D --> E
    E --> F{"¿Hay código/producto ya funcionando?"}
    F -- No hay nada --> G["Tipo: Greenfield"]
    F -- Sí, se modifica lo existente --> H["Tipo: Brownfield"]
    F -- Sí, y hay roadmap incremental --> I["Tipo: Evolutivo"]
    G --> J["discovery.md"]
    H --> J
    I --> J
    J --> K{"¿Existen épicas/PBIs en DevOps para esto?"}
    K -- No existen --> L["Proponer épica + PBIs candidatas en discovery.md"]
    K -- Sí existen --> M["Contrastar épica/PBIs existentes vs AF/código/doc"]
    M --> N{"¿Encajan?"}
    N -- Sí --> O["Validar épica/PBIs tal cual"]
    N -- No / parcialmente --> P["Señalar huecos o desalineaciones en discovery.md"]
    L --> Q["👤 HITL: discovery.md"]
    O --> Q
    P --> Q
    Q --> R["discovery.md APROBADO"]
    R --> S["Backlog funcional aprobado para DevOps"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class Q hitl;
:::

**Contenido de `discovery.md`** (vive en `docs/discovery/<iniciativa>-discovery.md` o similar, fuera de `openspec/` porque es un artefacto previo a la propuesta de cambio):

- **Resumen del contexto**: qué existe hoy (sistemas, módulos, integraciones relevantes para la iniciativa).
- **Fuentes revisadas**: AF aportados, work items existentes, código inspeccionado (rutas/módulos), documentación leída (READMEs, ADRs, wikis).
- **Tipo de proyecto**:
  - **Greenfield**: no hay código ni producto previo relacionado.
  - **Brownfield**: hay un sistema existente que hay que entender y modificar; el reto es entender cómo funciona lo actual antes de proponer el cambio.
  - **Evolutivo**: hay un roadmap o iniciativa ya en marcha de la que esta feature es una iteración incremental.
- **Épica propuesta** (si no existe en DevOps): título, objetivo, alcance estimado, dependencias detectadas.
- **PBIs funcionales candidatas** (si no existen en DevOps): título, objetivo funcional, alcance preliminar, dependencia con otras PBIs, criterios de aceptación de alto nivel y vínculo con la épica candidata.
- **Épica/PBIs contrastadas** (si ya existen en DevOps): veredicto de encaje con AF/código/documentación, huecos detectados, duplicidades, riesgos de desalineación y ajustes recomendados.
- **Riesgos y supuestos** detectados en la auditoría que deben confirmarse con `explore`, iterando `propose` con human-in-the-loop o directamente con PMO.

**Apartados exigibles por cada PBI generada en `discovery.md`:**

Entradas mínimas exigibles al análisis de discovery:

- Objetivo de negocio claro.
- Criterios de aceptación (definition of done).

Recomendables:

- Casos de uso.
- Comportamiento esperado en casos límite.
- Restricciones no técnicas.

Interlocutor identificado para resolver dudas durante el desarrollo.

**Lectura de requisitos dentro de Discovery:** para no perder el paso de v1 donde se adjuntaba el análisis al agente, Discovery debe leer el AF o la fuente funcional equivalente desde Word/PDF, adjuntos de Azure DevOps o texto del work item vía MCP DevOps. Esta lectura produce un resumen estructurado con objetivo, actores, criterios, restricciones, dudas abiertas y referencias de origen. Ese resumen forma parte de `discovery.md` y se usa después como entrada de `propose`.

**Qué NO debe contener `discovery.md`**: decisiones técnicas de implementación (eso es `design.md` más adelante), tareas técnicas ejecutables (eso es `tasks.md`) ni criterios de aceptación detallados (eso es la especificación de la Fase 3). Discovery puede bajar a PBIs funcionales candidatas, pero no debe convertirlas aún en plan técnico de ejecución.

**Por qué es una fase separada y no un paso de `explore`**: `explore` en OpenSpec es una conversación exploratoria sobre una idea concreta ya acotada. Discovery es más amplio: audita el estado del repo/organización *antes* de que exista una idea acotada, y su salida (tipo de proyecto + épica/PBIs candidatas o validadas) es la entrada de Fase 2. Es perfectamente compatible con usar `explore` como herramienta de apoyo dentro de esta fase para conversar sobre hallazgos concretos del código.

---

### Fase 2: Origen y validación del backlog funcional (PMO + Discovery)

:::mermaid
graph LR
    A["discovery.md aprobado"] --> B{"¿Épica/PBIs nuevas o existentes?"}
    B -- Nuevas --> C["Crear Épica + PBIs funcionales (con descripción funcional) en DevOps vía MCP DevOps"]
    B -- Existentes validadas --> D["Actualizar work items con la descripción/hallazgos de discovery.md"]
    B -- Existentes con huecos --> E["Comentario en work items señalando desalineación + reunión con PMO"]
    C --> G[Priorización por PBI]
    D --> G
    E --> G
    G --> H[Cola priorizada de PBIs]
:::

**Entradas mínimas exigibles antes de crear/validar la épica y sus PBIs:**

- `discovery.md` aprobado (Fase 1).
- Objetivo de negocio claro (del AF original o extraído en discovery).
- PBIs funcionales candidatas o PBIs existentes contrastadas.
- Criterios de aceptación de alto nivel por PBI (pueden refinarse en la fase de propuesta).

**Interlocutor identificado** en PMO para resolver dudas durante el desarrollo.

**Regla human-in-the-loop:** el agente puede proponer la épica y las PBIs, o validar las existentes, pero la creación o actualización en Azure DevOps requiere aprobación human-in-the-loop previa. Esta aprobación evita fijar en histórico una estructura funcional equivocada.

**Contenido de los work items:** cada PBI lleva **obligatoriamente** en su **descripción** los apartados exigibles definidos en la Fase 1 para esa PBI — *Entradas mínimas* (objetivo de negocio claro; criterios de aceptación / definition of done) y *Recomendables* (casos de uso; comportamiento esperado en casos límite; restricciones no técnicas), más el interlocutor identificado. La Épica lleva su objetivo y alcance funcional. No se adjuntan `discovery.md` ni el AF como ficheros a los work items; la trazabilidad al `discovery.md` del repo se mantiene por enlace/referencia.

---

### Fase 3: Arranque y propuesta (el "qué")

:::mermaid
graph TD
    A[PBI priorizada] --> B[Pasar PBI a 'En curso']
    B --> C["Crear rama feature/<num-pbi>-nombre desde develop"]
    C --> D["Definir change-name para OpenSpec (slug de la PBI)"]
    D --> E["propose <change-name> (fuente de verdad: PBI con descripción de entradas mínimas exigibles)"]
    E --> F["proposal.md generado"]
    E --> G["specs/<capability>/spec.md (delta) generado"]
    F --> H["👤 HITL: proposal + spec delta"]
    G --> H
    H --> I{"¿Ambigüedades / dudas funcionales, técnicas o de diseño?"}
    I -- Sí --> J["Iterar con agente: refinar proposal/spec (y design/tasks) hasta resolver la duda"]
    J --> E
    I -- No --> O["proposal.md + spec delta FINAL (dudas resueltas, cambios consolidados)"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class H hitl;
:::

**Convenciones:**

- Rama: `feature/<num-pbi>-<slug-descriptivo>`.
- Change de OpenSpec: `openspec/changes/<slug-descriptivo>/` (mismo slug que la rama/PBI para trazabilidad directa).
- Unidad normal de cambio: una PBI validada. Una épica grande se divide en varios changes OpenSpec, normalmente uno por PBI.

La **fuente de verdad de `propose` es únicamente la PBI con la descripción de las entradas mínimas exigibles** (objetivo de negocio y criterios de aceptación / definition of done; con los recomendables si están). El `discovery.md` y el AF quedan como contexto y trazabilidad de las Fases 1-2, no como entrada que `propose` vuelva a leer.

**Resolución de dudas durante la iteración**: las dudas que surjan —funcionales, técnicas o de diseño— se resuelven y se itera `propose` hasta que quedan resueltas y los cambios se consolidan. Para consolidar, **todos los cambios deben quedar reflejados en la descripción de la PBI** con el formato obligatorio de la Fase 1 (los apartados exigibles de `discovery.md`). **Ningún comentario se usa como fuente de verdad**: el acuerdo debe trasladarse a la descripción de la PBI.

**Contenido de `proposal.md`:**

- Referencia a la PBI (`AB#NNNNN`), a su épica padre y a `discovery.md`.
- Por qué se hace el cambio (motivación de negocio).
- Qué cambia a alto nivel para esa PBI.
- Enlace a las capacidades afectadas en `openspec/specs/`.

**Contenido del *delta spec* (`changes/<slug>/specs/<capability>/spec.md`):**

- Requisitos marcados como `ADDED`, `MODIFIED` o `REMOVED` respecto al spec vivo actual.
- En `MODIFIED`, `REMOVED` y `RENAMED`, referencia al **ID estable del requisito** que se toca (`REQ-<capacidad>-NNN`, ver sección 4) para emparejar contra el spec vivo sin depender del título. Los `ADDED` no llevan ID en el delta: lo reciben al fundirse en el spec vivo (Fase 8, apartado Archivado).
- Escenarios/criterios de aceptación verificables (formato `SHALL`/`WHEN...THEN` recomendado por OpenSpec).
- Casos de uso / actores afectados.

**Qué NO debe contener esta fase:** decisiones técnicas de arquitectura (eso va en `design.md`, Fase 4) ni desglose de tareas (eso va en `tasks.md`, Fase 6) — aunque OpenSpec los genere en el mismo comando `propose`, la revisión se hace por separado y en este orden.

**Criterio para parar de iterar el spec:** las preguntas restantes son técnicas (van a `design.md`) o son irrelevantes para los criterios de aceptación.

---

### Fase 4: Diseño técnico (el "cómo")

:::mermaid
graph TD
    A["proposal.md + spec delta FINAL"] --> B["design.md (generado junto con propose, revisado aquí)"]
    B --> C["👤 HITL: revisión"]
    C --> D{"¿Coherente con skills, project.md, convenciones?"}
    D -- No --> E["Ajustar design.md o regenerar propose"]
    E --> B
    D -- Sí --> J["design.md FINAL"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class C hitl;
:::

**Contenido de `design.md`** (opcional en OpenSpec, pero recomendado como obligatorio en este flujo para features no triviales):

- Stack y tecnologías.
- Arquitectura de la feature (componentes, capas, módulos afectados).
- Modelo de datos y migraciones.
- Contratos (endpoints, DTOs, eventos).
- Decisiones técnicas y alternativas descartadas.
- Dependencias con otros módulos y librerías.
- Estrategia de testing.
- Consideraciones operativas (deployment, feature flags, configuración).

> **Nota de higiene de contexto**: OpenSpec recomienda limpiar el contexto del agente entre la fase de diseño/planificación y la fase de implementación (Fase 7). No arrastrar la conversación completa de `propose` hasta `apply`.

---

### Fase 5: Planificación organizacional (PBIs + Test Plan)

Paso intermedio, no nativo de OpenSpec; se añade igual que en la v1 para integrar con Azure DevOps. En este flujo las PBIs no nacen aquí desde cero salvo excepción: se proponen en Discovery (Fase 1) y se crean/validan en Azure DevOps (Fase 2) con su descripción funcional obligatoria (apartados de Fase 1). Esta fase confirma que la PBI del change, sus hermanas de épica y el plan de pruebas siguen encajando después de revisar `proposal.md`, spec delta y `design.md`.

:::mermaid
graph TD
    A["design.md final"] --> B["Recuperar épica/PBIs de Azure DevOps (creadas en Fase 2)"]
    A --> C[Identificar Test Plan y Test Suites]
    B --> D[Confirmar, ajustar o completar PBIs y Test Suites]
    C --> D
    D --> E["👤 HITL: revisión"]
    E --> F[Crear/actualizar vía MCP DevOps]
    F --> G[Test Plan asociado a épica]
    F --> H[PBIs funcionales como hijas de épica]
    F --> I[PBI 'Diseño plan de pruebas']
    G --> J[Test Suites por PBI + Suite E2E]
    H --> K[Vincular Test Suites a PBIs]
    J --> K
    I --> K
    K --> L["Enviar tasks.md al MCP de estimación"]
    L --> M["Estimación granular por task + suma por PBI"]
    M --> N["👤 HITL: estimaciones"]
    N --> O["👤 HITL: actualizar PBI (estimación total) + preparar Tasks técnicas"]
    O --> R[Backlog organizacional listo]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class E,N,O hitl;
:::

**Estructura recomendada de Test Plans:**

- **Un Test Plan por feature**, asociado a la épica.
- **Una Test Suite por PBI funcional** (pruebas incrementales al cerrar cada PBI).
- **Una Test Suite E2E** para validación integrada de la feature completa.

Las Test Suites pueden referenciar los `REQ-` que cubren (los requisitos ya existentes; los nuevos reciben su `REQ-` al archivar, Fase 8), lo que permite verificar después la cobertura de requisitos de forma mecánica (¿todo `REQ-` tiene al menos un caso?).

**PBIs típicas para una feature:**

- PBIs funcionales por incremento de valor o flujo de usuario; pueden implicar backend, frontend, integraciones y modelo de datos, pero no deberían ser simples tareas técnicas.
- PBI específica "Diseño del plan de pruebas y Test Cases" (entregable: Test Cases definidos).

**Regla de origen de PBIs:** por defecto, las PBIs funcionales se proponen o validan en Discovery y se aprueban antes de crearlas en DevOps. En Fase 5 solo se ajustan si el diseño ha descubierto una partición funcional mejor, una dependencia nueva o una PBI que sobra/duplica alcance.

**No es PBI separada:** la **ejecución** de los Test Cases. Forma parte del Definition of Done de cada PBI funcional.

**Sobre estimación:** el MCP de estimación recibe la lista de tareas de `tasks.md` y devuelve una propuesta granular por task en UV (1 UV = 12h) basada en histórico. La estimación de la PBI es la suma de las estimaciones de sus tareas. Validación human-in-the-loop obligatoria hasta consolidar confianza en el MCP por tipo de feature.

**Sincronización técnica con Azure DevOps (modo único PBI + Tasks):** tras validar `design.md` y las estimaciones, un punto human-in-the-loop aprueba la sincronización del backlog con nivel de detalle **PBI + Tasks técnicas**, que es el modo único del flujo:

- **PBI:** partiendo de su descripción funcional obligatoria (apartados de Fase 1), se refina cada PBI con resumen técnico, alcance/no alcance, dependencias, links a `proposal.md`, `design.md` y spec delta, Test Suite asociada y estimación total en UV.
- **Tasks técnicas:** se preparan Tasks hijas a partir de `tasks.md`. Cada Task incluye descripción técnica, módulo/área, orden sugerido, dependencia, estimación granular calculada por el MCP y vínculo a la PBI.

Este modo exige mantener **siempre alineados** Azure DevOps y `tasks.md`: `tasks.md` sigue siendo la fuente de verdad de las tareas técnicas ejecutables en el repo y las Tasks de Azure DevOps son su reflejo organizacional. El human-in-the-loop no decide *si* se crean Tasks (siempre se crean), sino que valida su contenido, orden, dependencias y estimación antes de escribirlas en DevOps.

---

### Fase 6: Tareas ejecutables

:::mermaid
graph TD
    A["PBI creada/validada en DevOps"] --> B["tasks.md (ya generado en propose, se revisa aquí)"]
    B --> C[Tareas de implementación de la PBI]
    C --> D["👤 HITL: revisión"]
    D --> E{"¿Completas, ordenadas y trazables a la PBI?"}
    E -- No --> F["Editar tasks.md manualmente o re-proponer"]
    F --> B
    E -- Sí --> G[tasks.md FINAL]
    G --> J["👤 HITL: Tasks candidatas, estimación y orden"]
    J --> K["Crear/actualizar Tasks técnicas vía MCP DevOps"]
    K --> L[Plan ejecutable listo]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class D,J hitl;
:::

**Diferencia con spec-kit**: aquí no se ejecuta un comando `/tasks` separado — `tasks.md` ya salió generado en la Fase 3 junto al proposal y el spec delta. Esta fase es de **revisión human-in-the-loop del plan ejecutable** para la PBI validada, no de generación desde cero.

**Recomendación de estructura de `tasks.md`:** si el change cubre una sola PBI, titular el archivo con esa PBI y listar tareas técnicas verificables. Si excepcionalmente un change cubre varias PBIs, agrupar tareas por PBI para mantener trazabilidad fina.

**Verificación antes de sincronizar estimaciones y Tasks técnicas en DevOps:** el agente debe presentar la lista de tareas derivadas de `tasks.md` con su estimación granular calculada por el MCP y la suma total de la PBI. La PBI recibe la estimación total en su campo de estimación y, en el modo único **PBI + Tasks**, se crean o actualizan además las Tasks técnicas hijas con su estimación individual. El agente espera validación human-in-the-loop antes de crear o actualizar las Tasks técnicas en Azure DevOps. La validación debe revisar granularidad, orden, dependencia entre tareas, estimación y trazabilidad con la PBI.

```markdown
## PBI #12346: Modelo de datos
- [ ] T1: Crear entidad
- [ ] T2: Configurar mapping EF Core
- [ ] T3: Generar migración

## PBI #12347: Backend - endpoints
- [ ] T4: ...
```

---

### Fase 7: Implementación con agentes (agnóstica de herramienta)

:::mermaid
graph TD
    A["tasks.md FINAL"] --> B["Herramienta/agente activo del repo o sesión"]
    B --> H["Agente ejecuta apply por PBI (contexto limpio: solo tasks.md + design.md + spec delta)"]
    H --> I["Código creado/modificado"]
    H --> J["Tests automáticos"]
    H --> K["READMEs actualizados si aplica"]
    H --> L["Marca tareas completadas en tasks.md"]
    I --> M["👤 HITL: validar implementación (ejecutar test, pruebas local)"]
    J --> M
    K --> M
    L --> M
    M --> N["Commits referencian PBI: AB#NNNNN"]
    N --> O["QA ejecuta Test Cases manuales conforme se cierran PBIs"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class M hitl;
:::

**Herramienta/agente de ejecución** (a documentar en `project.md`, se ajusta con la experiencia del equipo):

- Herramientas con comandos nativos de OpenSpec (Claude Code, Codex, Cursor, Copilot, entre otras) pueden usar los slash-commands directamente; el resto funciona con instrucciones en lenguaje natural ("aplica el change X").
- La herramienta/agente no se elige por tipo de tarea. El equipo define la herramienta/agente activo para el repo, la sesión o la rama, y usa el mismo flujo completo con esa herramienta.
- Cambiar de herramienta/agente es una decisión explícita human-in-the-loop, no un enrutamiento automático por tarea. Antes de cambiar, preparar un handoff de contexto limpio.
- Para PBIs paralelas, cada rama o *worktree* debe tener su propio `change` de OpenSpec. Pueden usar la misma herramienta o herramientas distintas por decisión del equipo, pero no se mezclan varios agentes sobre la misma tarea sin handoff.

**Buenas prácticas (igual que en v1):**

- Commits referencian la PBI específica, no solo la épica: `feat: ...\n\nAB#12347`.
- Tests automáticos viven en `tests/` del repo. Los Test Cases manuales en DevOps **complementan**, no duplican, los automáticos.
- READMEs del módulo se actualizan si el cambio afecta contrato público, dependencias o comportamiento documentado. Cambios internos no tocan doc.

**Cuándo NO usar `apply` (o equivalente) sin human-in-the-loop estrecho:**

- Features que tocan dominio crítico (seguros, transacciones, datos personales).
- Cambios que afectan a varios módulos a la vez.
- Primeras veces que el equipo usa un agente concreto en un área nueva.
- Proyectos marcados como **brownfield** en `discovery.md` donde el entendimiento del sistema existente aún es bajo.

---

### Fase 8: Revisión y merge

:::mermaid
graph TD
    A[PBI/change terminado] --> A2["archive en la rama: funde spec delta en openspec/specs/ y mueve el change a archive/"]
    A2 --> B["PR feature/<num-pbi> → develop"]
    B --> C[Contenido del PR]
    C --> D["proposal.md + spec delta + design.md + tasks.md"]
    C --> D2["openspec/specs/ actualizado + change en archive/"]
    C --> E[Código + tests]
    C --> F[READMEs actualizados]
    D --> G[Revisión IA con severidades]
    D2 --> G
    E --> G
    F --> G
    G --> H["👤 HITL: revisión del PR"]
    H --> I[Test Suite de PBI y E2E si aplica ejecutadas]
    I --> J{"¿Pasa todo?"}
    J -- No --> K[Ajustes]
    K --> G
    J -- Sí --> L[Merge único a develop]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class H hitl;
:::

**Sistema de PR review** (severidades Alto/Medio/Bajo) actúa como filtro previo al human-in-the-loop, no como sustituto.

**`archive` se ejecuta en la rama, antes del PR:** así el PR contiene el código, los tests, el spec vivo (`openspec/specs/`) ya actualizado con el spec delta fundido y la carpeta del change movida a `openspec/changes/archive/`. De este modo un **único merge a develop** lleva todo (código + spec vivo + archivado) y no se fuerza un segundo commit ni un segundo merge después de mergear. El cierre organizacional (PBIs/épica, resumen ejecutivo) queda tras el merge, pero son acciones en DevOps, no commits en el repo.

#### Archivado y trazabilidad

Esta fase es propia de OpenSpec y no tenía equivalente directo en spec-kit (que simplemente "dejaba" los specs en `specs/`). En este flujo, `archive` se ejecuta **en la rama, antes del PR** (ver Fase 8), de modo que su resultado entra en el mismo PR y se consolida con un **único merge**. El cierre y la trazabilidad son las acciones posteriores al merge.

:::mermaid
graph TD
    A["archive <change-name> (en la rama, antes del PR)"] --> B["spec delta se funde en openspec/specs/<capability>/spec.md"]
    A --> C["openspec/changes/<slug>/ movido a archive/"]
    B --> D["PR: código + spec vivo + change archivado"]
    C --> D
    D --> E["Merge único a develop"]
    E --> F["openspec/specs/ queda como fuente de verdad viva y actualizada"]
    E --> G["Resumen ejecutivo opcional en comentario del work item"]
    E --> H["PBIs cerradas conforme se completan"]
    G --> I["Épica cerrada cuando feature en producción"]
    H --> I
:::

**Diferencia clave con spec-kit**: no hay "política de archivado a los 6-12 meses" para el spec en sí, porque el spec vivo (`openspec/specs/<capability>/spec.md`) **no se archiva nunca mientras la capacidad exista** — se sigue actualizando con cada nuevo change que la modifique. Lo que se archiva es el *change* concreto (`proposal.md`, `design.md`, `tasks.md`), que sí queda como histórico de decisiones en `openspec/changes/archive/`.

**Asignación de IDs y procedencia al fundir el delta** (durante `archive`, al fundir el spec delta en el spec vivo):

- Cada requisito `ADDED` recibe su ID estable `REQ-<capacidad>-NNN` al entrar en el spec vivo. El número es el siguiente libre de la capacidad y **no se reutiliza nunca**, ni siquiera si el requisito se elimina después.
- Todo requisito del spec vivo lleva sus **líneas de procedencia**: qué change lo introdujo y qué changes lo han modificado, con su PBI (`AB#`) y PR.
- Los requisitos `MODIFIED`/`RENAMED` conservan su ID (el renombrado cambia el título, nunca el ID); los `REMOVED` se retiran del spec vivo y su ID queda registrado en el change archivado sin posibilidad de reutilización.

Formato en el spec vivo (el ID va dentro del nombre del requisito para mantener el formato `### Requirement:` que valida openspec; la procedencia son las primeras líneas del bloque):

```markdown
### Requirement: REQ-AUTH-003 — Bloqueo tras intentos fallidos
- Introducido por: `login-lockout` (AB#12347, PR #89)
- Modificado por: `lockout-config` (AB#12401, PR #112)

The system SHALL...
```

El paso `trazabilidad` verifica, antes de dar por buena la fusión, que ningún requisito del spec vivo quedó sin ID ni sin procedencia, y que todo `MODIFIED`/`REMOVED`/`RENAMED` del delta apuntaba a un `REQ-` existente.

**Resumen ejecutivo en work item** (opcional):

- Manual al principio.
- Automatizable vía pipeline cuando el patrón sea estable.
- Incluye objetivo final, criterios cumplidos y enlaces al proposal/PR.

---

## 4. Trazabilidad bidireccional

:::mermaid
graph LR
subgraph DevOps
    E["Épica"]
    P["PBI"]
    T["Task técnica"]
    TP["Test Plan"]
    TS["Test Suites (por PBI + E2E)"]
end
subgraph Repo
    DISC["discovery.md"]
    CH["change: proposal + design + tasks + spec delta"]
    SPEC["spec vivo (openspec/specs/)"]
    ARC["change archivado (archive/)"]
    C["Commits AB#"]
end
    DISC --> E
    DISC -.-> P
    E --> P
    P --> T
    E --> TP
    TP --> TS
    P -.- TS
    E <--> CH
    P <--> CH
    CH --> T
    CH --> C
    CH -- "archive" --> SPEC
    CH -- "archive" --> ARC
    P <-.-> C
    subgraph Leyenda
        LWI["Work item DevOps"]
        LTEST["Test"]
        LSDD["Archivo SDD / repo"]
    end
    classDef devops fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef test fill:#dcfce7,stroke:#15803d,color:#14532d;
    classDef sdd fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class E,P,T,LWI devops;
    class TP,TS,LTEST test;
    class DISC,CH,SPEC,ARC,C,LSDD sdd;
:::

### Identificadores estables de requisito (`REQ-`)

La trazabilidad `AB#` responde a "¿por qué existe este código?" recorriendo la cadena hacia atrás desde el commit hasta el AF. Los IDs de requisito resuelven la dirección contraria, que la cadena `AB#` no cubre: **"¿de dónde salió esta regla del spec vivo?"** — sin ellos, la respuesta exige arqueología en `changes/archive/` o `git blame`.

Convención:

- **Formato**: `REQ-<capacidad>-NNN` (ej. `REQ-AUTH-003`). El prefijo es la capacidad de `openspec/specs/`; el número es secuencial por capacidad. En el spec vivo, el ID forma parte del nombre del requisito (`### Requirement: REQ-AUTH-003 — <título>`), manteniendo el formato que valida openspec.
- **Estabilidad**: el ID nunca cambia ni se reutiliza. Un requisito renombrado conserva su ID; el ID de un requisito eliminado se retira definitivamente.
- **Asignación**: en la fusión del delta al spec vivo (`archive`, Fase 8), **no en `propose`** — así dos changes paralelos no pueden reclamar el mismo número.
- **Procedencia**: cada requisito del spec vivo lista los changes que lo introdujeron o modificaron, con PBI (`AB#`) y PR (ver formato en Fase 8, apartado Archivado).
- **Uso en deltas**: los requisitos `MODIFIED`/`REMOVED`/`RENAMED` referencian el `REQ-` que tocan, de modo que el emparejamiento contra el spec vivo es por ID y no por título (robusto ante renombrados).
- **Uso en pruebas**: las Test Suites pueden referenciar `REQ-` en sus casos, lo que permite verificar cobertura de requisitos de forma mecánica ("¿todo `REQ-` tiene al menos un caso?").
- **No se crea un ID de proyecto/iniciativa nuevo**: la épica (`AB#NNNNN`) ya identifica la iniciativa de forma única. Los `REQ-` identifican requisitos; no duplicar identificadores para conceptos que ya tienen uno.

---

## 5. Pasos transversales

Pasos que no pertenecen a una fase concreta; se ejecutan a demanda en cualquier momento del flujo cuando se cumplen sus condiciones.

### Paso transversal: sincronización con backlog DevOps

Este paso verifica que el backlog real de Azure DevOps sigue alineado con los artefactos del change (`proposal.md`, spec delta, `design.md` y `tasks.md`). Se ejecuta **a demanda**, cuando alguien crea o actualiza PBIs/Tasks en DevOps o cambian criterios, estimaciones o dependencias. No es un gate obligatorio antes de `apply`.

:::mermaid
graph TD
    A["Change OpenSpec + IDs AB#"] --> B["Leer PBIs/Tasks/Test Suites vía MCP DevOps"]
    B --> C["Comparar DevOps vs proposal/spec/design/tasks.md"]
    C --> D{"¿Hay diferencias relevantes?"}
    D -- No --> E["Backlog sincronizado"]
    D -- Sí --> F["Clasificar origen del cambio"]
    F --> G{"¿DevOps cambió por decisión funcional/PMO?"}
    G -- Sí --> H["Proponer ajuste en proposal/spec/design/tasks.md"]
    G -- No --> I["Proponer ajuste en DevOps desde artefactos del repo"]
    H --> J["👤 HITL: revisión"]
    I --> J
    J --> K["Aplicar cambios aprobados"]
    K --> L["Revalidar OpenSpec y trazabilidad AB#"]
    L --> B
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class J hitl;
:::

**Cuándo se ejecuta:**

- **A demanda**: si PMO, QA, arquitectura o el equipo ajustan título, descripción, aceptación, estimación, dependencias, estado, partición de PBIs o Tasks técnicas en Azure DevOps.
- **Como gate de pipeline**: una fase automática puede consultar DevOps vía MCP, comparar contra los artefactos del repo y bloquear o advertir si hay deriva pendiente de human-in-the-loop.

**Qué compara:**

- PBI: título, descripción funcional/técnica, criterios de aceptación, estimación total, dependencias, links a proposal/design/spec delta y estado.
- Tasks técnicas, si existen: título, descripción, estimación granular, orden, dependencia, área/módulo, estado y vínculo con la PBI.
- Test Plan/Test Suites: existencia, vínculo con la épica/PBI y consistencia con los criterios de aceptación.
- Repo: `proposal.md`, spec delta, `design.md`, `tasks.md` y referencias `AB#NNNNN`.

**Regla de resolución:** Azure DevOps es la fuente de verdad organizacional del backlog aprobado; OpenSpec es la fuente de verdad del cambio en el repo. Si DevOps cambia por una decisión funcional válida, se actualizan los artefactos del change. Si el repo contiene la versión aprobada y DevOps quedó atrás, se propone actualizar DevOps. En ambos sentidos, el ajuste requiere human-in-the-loop.

**Salida esperada:** informe de sincronización con diferencias detectadas, decisión tomada, artefactos o work items actualizados y confirmación de que el change puede pasar a implementación.

---

## 6. Mapa de artefactos

| Artefacto | Ubicación | Propósito |
|---|---|---|
| Análisis funcional (AF) | Azure DevOps / adjunto | Input de PMO |
| discovery.md | `docs/discovery/<iniciativa>-discovery.md` | Contexto, tipo de proyecto, épica y PBIs propuestas/validadas |
| project.md | `openspec/project.md` | Reglas globales, stack, convenciones (sustituye a `constitution.md`) |
| AGENTS.md | `openspec/AGENTS.md` (gestionado por OpenSpec) | Hand-off agnóstico de agente |
| Skills | MCP centralizado | Arquitectura prescriptiva |
| proposal.md | `openspec/changes/<slug>/proposal.md` | Por qué y qué cambia |
| spec delta | `openspec/changes/<slug>/specs/<capability>/spec.md` | Requisitos ADDED/MODIFIED/REMOVED (MODIFIED/REMOVED referencian su `REQ-`) |
| design.md | `openspec/changes/<slug>/design.md` | Plan técnico (opcional pero recomendado) |
| tasks.md | `openspec/changes/<slug>/tasks.md` | Tareas ejecutables |
| Informe de sync backlog | `openspec/changes/<slug>/backlog-sync.md` o comentario del agente | Diferencias entre Azure DevOps y artefactos del change cuando se sincroniza a demanda |
| spec vivo | `openspec/specs/<capability>/spec.md` | Fuente de verdad actual del sistema, por capacidad; requisitos con ID estable `REQ-` y procedencia (change, `AB#`, PR) |
| Changes archivados | `openspec/changes/archive/<slug>/` | Histórico de decisiones de cada cambio |
| PBIs | Azure DevOps (hijas de épica) | Unidades organizacionales y unidad normal de cambio OpenSpec |
| Tasks técnicas | Azure DevOps (hijas de PBI) | Reflejo organizacional de `tasks.md`; el flujo sincroniza siempre PBI + Tasks |
| Test Plan + Suites | Azure DevOps | Plan de pruebas formal |
| Tests automáticos | `tests/` en el repo | Verificación ejecutable |
| Código | `src/` en el repo | Verdad ejecutable |
| READMEs de módulo | `src/<area>/<modulo>/README.md` | Doc funcional viva |

---

## 7. Puntos human-in-the-loop críticos

Momentos donde **no se debe dejar al agente decidir solo**:

1. **project.md / AGENTS.md**: decisión de equipo al inicio del repo.
2. **discovery.md**: validar tipo de proyecto detectado, épica/PBIs propuestas o el veredicto de encaje con épica/PBIs existentes — decidir esto mal desalinea todo lo que viene después.
3. **Human-in-the-loop del proposal + spec delta tras `propose`**: validar la interpretación de la PBI (su descripción de entradas mínimas exigibles), que es la fuente de verdad del `propose`.
4. **Duda compleja con PMO**: las respuestas vienen de negocio, no del agente.
5. **Human-in-the-loop de skills obligatorias**: si no existe skill del cliente para una decisión relevante, se bloquea el avance hasta publicar o corregir la skill en el MCP del cliente.
6. **Human-in-the-loop de `design.md`**: arquitecto valida coherencia con skills y `project.md`.
7. **Human-in-the-loop de PBIs antes de crearlas o actualizarlas**: crear PBIs erróneas en DevOps queda en histórico.
8. **Creación de Tasks técnicas en Azure DevOps**: validar el mapeo `tasks.md` → Tasks hijas (descripción, módulo/área, orden, dependencia, estimación) antes de crearlas o actualizarlas en histórico. El flujo siempre sincroniza PBI + Tasks; lo que se aprueba es el contenido, no si se hace.
9. **Human-in-the-loop de `tasks.md` y desglose estimado**: revisar granularidad, orden, dependencias, estimación por task y suma total de la PBI antes de sincronizar estimaciones en DevOps.
10. **Human-in-the-loop de estimaciones del MCP**: sesgos del histórico, especialmente en features nuevas o en proyectos greenfield sin histórico comparable. Se valida la estimación total de la PBI y la estimación individual de cada Task técnica.
11. **Definición de Test Cases por QA**: el agente puede generar borradores, QA decide.
12. **Elección de agente de implementación** para dominios críticos: no delegar la elección al propio agente.
13. **Human-in-the-loop del PR**: como cualquier código.
14. **`archive`**: confirmar que el spec delta fusionado en `openspec/specs/` no introduce contradicciones con otras capacidades, y que todo requisito fusionado quedó con su ID `REQ-` asignado y su procedencia (change, `AB#`, PR) estampada.

---

## 8. Pasos de apoyo human-in-the-loop

Estos pasos son parte del flujo AI-first SDD. No todos son nativos de OpenSpec: algunos son controles operativos para ordenar la revisión, consultar MCPs internos y preparar decisiones human-in-the-loop.

| Paso lógico | Fase aplica | Cuándo usarlo | Para qué sirve | Salida esperada |
|---|---|---|---|---|
| `checklist human-in-the-loop` | Todas las fases | Antes de cerrar cualquier fase con decisión human-in-the-loop | Genera checklist de revisión para Discovery, proposal, design, backlog, tasks, implementación, PR o archive | Lista de puntos a aprobar, riesgos y preguntas abiertas |
| `Discovery` | Fase 1 / Fase 3 | Al iniciar una iniciativa o arrancar una PBI | Lee requisitos desde AF/DevOps, audita código, documentación y specs, y valida o propone épica/PBIs | `discovery.md` con contexto, tipo de proyecto, PBIs, dudas, riesgos y fuentes |
| `validación de skills` | Fases 3-7 / antes de PR | Antes de design, apply o review | Consulta el MCP de skills del cliente y bloquea si falta una skill aplicable | Skills aplicadas, skills no encontradas y bloqueo si falta alguna obligatoria |
| `validación del change` | Fases 3-6 / antes de Fase 7 | Tras proposal/design/tasks y antes de pasar a implementación | Revisa coherencia proposal ↔ spec delta ↔ design ↔ tasks ↔ DevOps ↔ Test Plan | Informe de huecos, contradicciones y acciones recomendadas |
| `sync backlog` | Paso transversal | A demanda si cambia DevOps (PBIs/Tasks/criterios/estimaciones) | Consulta DevOps vía MCP y compara PBIs/Tasks/Test Suites con artefactos del repo | Informe de deriva y propuesta de actualización |
| `trazabilidad` | Fase 8 | Validar el delta antes de archivar y la fusión tras `archive` (antes del PR), o cuando falten enlaces | Verifica trazabilidad épica/PBI/Tasks/Test Suites/commits/proposal/design/spec/tasks, y los `REQ-` del spec vivo (ID asignado, procedencia estampada, deltas apuntando a `REQ-` existentes) | Matriz de trazabilidad con enlaces faltantes o inconsistentes |
| `estimación` | Fase 5 / Fase 6 | Tras validar `tasks.md` y antes de actualizar DevOps | Envía tasks al MCP de estimación, calcula estimación granular y suma por PBI | Tabla de estimación por task, total de PBI y supuestos |
| `validación Test Plan` | Fase 5 / Fase 8 | En planificación organizacional y antes de PR | Propone o valida Test Plan, suites por PBI y suite E2E frente a criterios y `REQ-` | Cobertura de pruebas y huecos por PBI/criterio/`REQ-` |
| `revisión de riesgos` | Fase 4 / Fase 7 | Antes de implementar cambios críticos o brownfield | Revisa riesgos de datos, seguridad, transacciones, migraciones, integraciones y dominio crítico | Lista de riesgos, mitigaciones y bloqueos human-in-the-loop |
| `flujo bugfix` | Mantenimiento / bugs pequeños | Cuando hay un bug acotado que no requiere SDD completo | Lee bug/PBI técnica, reproduce o localiza causa, propone fix mínimo y tests | Plan breve de fix, cambios esperados, tests y trazabilidad AB# |
| `handoff` | Antes de Fase 7 | Justo antes de `apply` o al cambiar de herramienta/agente | Limpia contexto y prepara paquete mínimo para implementación | Resumen con PBI, proposal, spec delta, design, tasks, decisiones y riesgos |
| `cierre` | Fase 8 | Tras el merge (con `archive` ya ejecutado en la rama) | Prepara cierre organizacional y técnico | Resumen ejecutivo, enlaces PR/artefactos, PBIs cerrables y estado de archive |

**Regla de uso:** si un paso detecta una discrepancia que cambia alcance, aceptación, diseño, estimación, trazabilidad o riesgo, no debe aplicar cambios por sí solo. Debe producir informe, propuesta de resolución y esperar human-in-the-loop.

---

## 9. Metodología de uso en equipo

Esta metodología define cómo aplicar el flujo en el día a día del equipo. La regla base es: **el código lo modifica el agente**, no se cambian archivos manualmente salvo ajustes documentales o decisiones human-in-the-loop reflejadas en los artefactos. Así se conserva contexto, trazabilidad y coherencia entre DevOps, OpenSpec y código.

| Situación | Flujo recomendado | Comandos principales | Human-in-the-loop obligatorio | Regla de equipo |
|---|---|---|---|---|
| Greenfield | Discovery completo + propuesta OpenSpec por PBI | `Discovery`, `propose`, `validación del change`, `handoff`, `apply` | Discovery, proposal, design, estimación, PR | No empezar a codificar hasta validar alcance, diseño y backlog |
| Brownfield | Discovery completo o reforzado antes de proponer | `Discovery`, `explore`, `revisión de riesgos`, `propose`, `sync backlog` | Discovery, riesgos, design | No asumir que specs existentes reflejan el código real |
| Evolutivo | Discovery ligero apoyado en specs vivos y DevOps existente | `sync backlog`, `propose`, `validación del change`, `trazabilidad` | Encaje con épica/PBIs existentes y cambios de alcance | Cada incremento debe mantener actualizado el spec vivo |
| Feature/PBI funcional | Flujo SDD completo por PBI | `propose`, `estimación`, `validación Test Plan`, `handoff`, `apply` | Proposal/spec, design, tasks, estimación, PR | Unidad normal de trabajo: una PBI validada |
| Varias PBIs en paralelo | Un change/worktree/rama por PBI cuando sea viable | `sync backlog`, `trazabilidad`, `validación del change` | Antes de PR y antes de merge | Cada rama debe revalidar contra DevOps y cambios de otras PBIs |
| Migración legacy | Brownfield reforzado + estrategia de migración por PBIs | `Discovery`, `explore`, `revisión de riesgos`, `validación Test Plan`, `sync backlog`, `trazabilidad` | Discovery, estrategia de migración, riesgos, pruebas de paridad y PR | No tratar una migración como reimplementación libre; hay que mapear comportamiento existente, deuda, datos e integraciones |
| Bug pequeño | Flujo ligero sin Discovery completo | `flujo bugfix`, `sync backlog`, `trazabilidad` si aplica | Confirmar causa, fix mínimo y tests | Aunque no haya SDD completo, el agente modifica código y registra trazabilidad |
| Bug que revela diseño defectuoso | Fix mínimo + change OpenSpec posterior | `flujo bugfix`, `propose`, `revisión de riesgos` | Decidir si el bug cambia comportamiento esperado | No meter rediseños grandes dentro de un hotfix |
| Hotfix urgente | Flujo gitflow/hotfix, con control mínimo | `flujo bugfix`, `trazabilidad`, `cierre` | Aprobación del fix, pruebas y cierre | Después del hotfix, crear change OpenSpec si cambia capacidad documentada |
| Refactor menor | PR técnico ligero | `flujo bugfix` o instrucción equivalente, tests | Si afecta contrato público o spec vivo | No tocar specs salvo que cambie comportamiento observable |
| Cambio crítico | SDD completo + risk review | `revisión de riesgos`, `validación del change`, `sync backlog` | Riesgo, diseño, implementación, PR | No usar `apply` sin human-in-the-loop estrecho |

**Ruta común del flujo:** greenfield, brownfield, evolutivo y migración legacy no son metodologías distintas. Todos pasan por la misma ruta de gobierno: Discovery, propuesta por PBI, validación human-in-the-loop, design/tasks cuando aplique, estimación, sincronización con DevOps a demanda, validación de skills, implementación por agente, pruebas, trazabilidad, PR y cierre/archive. Lo que cambia es la profundidad:

- **Sin repo o greenfield**: Discovery completo para crear baseline de producto, arquitectura, PBIs, specs vivos y criterios de prueba antes de implementar.
- **Repo existente bien documentado**: Discovery ligero, apoyado en `openspec/specs/`, DevOps y código actual.
- **Evolutivo**: Discovery ligero por incremento si la épica/PBIs/specs ya existen y están vivos; si el incremento contradice o amplía la capacidad, se actualiza proposal/spec/tasks y se valida con human-in-the-loop.
- **Brownfield sin specs fiables**: Discovery reforzado; el código es fuente de verdad ejecutable y hay que crear o corregir specs vivos antes de asumir comportamiento.
- **Migración legacy**: Discovery reforzado + estrategia de migración. Además del flujo normal, debe existir mapeo de comportamiento actual, brechas funcionales, datos, integraciones, compatibilidad, pruebas de paridad y plan de corte o convivencia.

**Reglas operativas del equipo:**

- **No cambiar código manualmente**: el desarrollador puede decidir, revisar y aprobar, pero la edición de código debe hacerla el agente para mantener contexto y trazabilidad. Si hay un cambio manual excepcional, debe informarse al agente y ejecutarse `sync backlog` o `validación del change` antes de continuar.
- **No diseñar ni implementar sin skills del cliente**: antes de `design.md`, `apply` o PR, consultar skills del cliente. Si falta una skill aplicable, no se usa conocimiento propio ni plantillas operativas como sustituto; se bloquea el flujo hasta publicar o corregir la skill en el MCP.
- **No merge sin revalidar**: antes de PR/merge, ejecutar `validación del change` y `trazabilidad`. Si otra PBI del mismo repo cambió specs, contratos, dependencias o módulos compartidos, ajustar proposal/design/tasks antes del merge.
- **No inventar comportamiento**: cualquier ambigüedad funcional vuelve a PMO/funcional con human-in-the-loop.
- **No duplicar sin gobierno**: el flujo sincroniza siempre PBI + Tasks, así que Azure DevOps y `tasks.md` deben mantenerse alineados en todo momento; `tasks.md` es la fuente de verdad de las tareas técnicas y las Tasks de DevOps su reflejo organizacional.
- **No archivar a ciegas**: antes de `archive`, confirmar que el spec delta fusionado no contradice specs vivos de otras capacidades y que todo requisito fusionado tiene su `REQ-` y procedencia.

**Gate mínimo antes de merge:**

| Check | Comando | Bloquea merge si... |
|---|---|---|
| Skills resueltas | `validación de skills` | Falta una skill obligatoria en el MCP del cliente |
| Coherencia del change | `validación del change` | Proposal, spec delta, design o tasks se contradicen |
| Trazabilidad | `trazabilidad` | Falta vínculo AB#, Test Suite, PR, commit o artefacto, o un requisito quedó sin `REQ-`/procedencia |
| Riesgo | `revisión de riesgos` | Hay riesgo crítico sin mitigación aprobada |
| Pruebas | `validación Test Plan` y tests automáticos | Faltan pruebas para criterios de aceptación |

---

## 10. Decisiones caso por caso

No tienen respuesta global, se deciden por feature:

- **Discovery completo vs ligero**: primera vez en un repo → discovery completo (auditoría a fondo). Repo ya maduro con `openspec/specs/` poblado → discovery ligero, apoyado en los specs vivos existentes en vez de re-auditar todo el código.
- **PBI como unidad normal vs change multi-PBI**: por defecto, un change OpenSpec por PBI validada. Solo agrupar varias PBIs en un mismo change cuando sean inseparables técnicamente o el coste de separarlas sea mayor que el valor de la trazabilidad fina.
- **Una rama por feature** vs **sub-ramas por PBI**: feature pequeña → una rama. Feature grande con PBIs paralelas → sub-ramas, posiblemente con *worktrees* separados por agente.
- **`design.md` obligatorio vs opcional**: obligatorio para features que tocan arquitectura o más de un módulo; opcional para cambios acotados a un solo componente ya bien especificado.
- **Resumen al cierre manual vs automatizado**: empezar manual, automatizar cuando el patrón sea estable.
- **Test Plan opción A, B o C**: por defecto C (un Test Plan por feature con suites por PBI + suite E2E).
- **PBI específica de diseño de plan de pruebas**: sí si QA es parte del flujo, no si QA es externo.
- **Replicar tareas técnicas como Tasks en DevOps**: siempre sí (modo **PBI + Tasks** fijo, ya no es una decisión caso por caso). La estimación se calcula desde las tareas de `tasks.md`: el total se guarda en la PBI y la estimación granular en cada Task técnica hija. Azure DevOps y `tasks.md` se mantienen sincronizados, con validación human-in-the-loop explícita del contenido antes de crear o actualizar los work items técnicos.
- **Sync backlog a demanda**: se ejecuta cuando alguien cambie PBIs, Tasks, criterios, estimaciones o dependencias en Azure DevOps durante propuesta, diseño, planificación, implementación o revisión. No es un gate obligatorio antes de `apply`.
- **Herramienta/agente de implementación**: se define por repo, equipo, sesión o rama. No se alternan IDEs/agentes por tipo de tarea; si se cambia de herramienta/agente, debe hacerse con handoff y human-in-the-loop.

---

## 11. Qué queda fuera de SDD

SDD se aplica a **features y cambios significativos**, no a todo el trabajo:

- **Hotfixes**: flujo gitflow propio sin SDD completo. Si revelan diseño defectuoso, eso genera un `change` de OpenSpec posterior.
- **Bugs pequeños**: PBI técnica con PR normal y `flujo bugfix`, sin ritual SDD ni discovery completo.
- **Refactors menores**: igual que bugs pequeños, salvo que toquen una capacidad documentada en `openspec/specs/`, en cuyo caso conviene un *change* mínimo para mantener el spec vivo alineado.
- **Documentación general del sistema**: vive en READMEs junto al código y skills MCP, no en `openspec/specs/` (que es específicamente comportamiento/requisitos).
- **Decisiones arquitectónicas transversales**: cubiertas por skills. ADRs solo para decisiones gordas puntuales no cubiertas por skills.

---

## 12. Reglas para el agente (`project.md` / `AGENTS.md` mínimo sugerido)

### Fuente de verdad

> En caso de discrepancia entre documentación/specs y código, el código es la fuente de verdad ejecutable: la documentación describe intención y contexto, no comportamiento ejecutable. En caso de discrepancia entre Azure DevOps y los artefactos OpenSpec, Azure DevOps representa el backlog organizacional aprobado y OpenSpec representa el cambio en curso dentro del repo. No modifiques código, specs, `tasks.md` ni work items para alinearlos automáticamente entre sí sin confirmación human-in-the-loop. Si detectas discrepancias relevantes, señálalas, clasifica si afectan a intención funcional, planificación o ejecución, y espera confirmación antes de actualizar DevOps, OpenSpec o código.

### Precedencia de fuentes

> Cuando varias fuentes puedan aplicar a una decisión, respeta este orden:
> 1. Código existente para comportamiento ejecutable.
> 2. Azure DevOps para backlog aprobado.
> 3. OpenSpec para intención del cambio y specs vivos.
> 4. Skills MCP del cliente para arquitectura, convenciones, librerías, testing y documentación.
> 5. `project.md` / `AGENTS.md` para reglas locales del repo.
> 6. Plantillas operativas OPSX solo como apoyo de proceso, nunca como sustituto de skills obligatorias del cliente.
> 7. Conocimiento general del agente solo para tareas no cubiertas por skills obligatorias ni estándares del cliente.

### Resolución de skills obligatorias

> Antes de diseñar, implementar, documentar o revisar, consulta el MCP de skills del cliente para identificar reglas de arquitectura, patrones, librerías permitidas, convenciones de código, testing y documentación aplicables al cambio. Las skills del cliente son obligatorias: si falta una skill aplicable, no uses conocimiento propio ni plantillas operativas como sustituto. Detén el flujo, declara qué skill falta y pide human-in-the-loop para publicar, corregir o exponer la skill en el MCP del cliente antes de continuar.

### Discovery antes de proponer

> Si vas a trabajar en una capacidad para la que no existe spec en `openspec/specs/`, o el spec existente parece incompleto frente al código real, señala esta discrepancia antes de generar un `proposal.md`. No asumas que el spec vivo está completo solo porque existe.

### Sincronización código-documentación

> Al modificar código:
> - Si cambia el contrato público, dependencias declaradas o comportamiento descrito del módulo, actualiza el `README.md` del módulo en el mismo cambio.
> - Si el cambio es interno (refactor, rendimiento, formato), no toques documentación.
> - No edites ADRs existentes. Si una decisión queda invalidada, crea un ADR nuevo que la supersede.

### Edición de código gobernada por agente

> El código debe modificarlo el agente para conservar contexto, trazabilidad y relación con `tasks.md`, DevOps y OpenSpec. Si una persona realiza un cambio manual excepcional, debe declararlo al agente antes de continuar. El agente debe ejecutar o proponer `sync backlog`, `validación del change` o `trazabilidad` según corresponda antes de seguir implementando o abrir PR.

### Defensa de IP y código limpio

> No introduzcas dependencias de librerías no permitidas por `project.md`. No copies fragmentos de código de fuentes externas con licencia incompatible.

### Verificación de supuestos

> Antes de implementar (`apply` o equivalente), si detectas ambigüedades en el spec delta o en `design.md`, detente y pide aclaración. No inventes comportamiento.

### Sincronización con backlog DevOps

> Si detectas o te informan de cambios en Azure DevOps (PBIs, Tasks técnicas, criterios, estimaciones, dependencias o estado) respecto a los artefactos del change, consulta DevOps vía MCP usando los IDs `AB#` y compara contra `proposal.md`, spec delta, `design.md` y `tasks.md`. Si hay deriva, presenta el informe de diferencias y espera human-in-the-loop para decidir si se actualiza DevOps o los artefactos del repo.

---

## 13. Pasos de OpenSpec y del flujo (referencia rápida)

| Paso lógico | Fase | Producto |
|---|---|---|
| `openspec init` | Fase 0 | `openspec/`, `project.md`, `AGENTS.md` |
| `Discovery` (flujo) | Fase 1 / Fase 3 | Contexto, fuentes funcionales, código, documentación, tipo de proyecto y épica/PBIs candidatas o validadas |
| `explore` (opcional) | Apoyo a Discovery / Fase 3 | Conversación exploratoria, sin artefacto formal |
| `propose <change-name>` | Fases 3-4-6 (generación conjunta) | `proposal.md`, spec delta, `design.md`, `tasks.md` |
| `validación de skills` (flujo) | Fases 3-7 / antes de PR | Skills del cliente aplicadas, skills faltantes y bloqueo human-in-the-loop |
| `validación del change` (flujo) | Tras proposal/design/tasks | Informe de coherencia ampliado entre OpenSpec, DevOps, Test Plan y trazabilidad |
| `estimación` (flujo) | Fase 5 / Fase 6 | Estimación granular por task y suma por PBI |
| `validación Test Plan` (flujo) | Fase 5 / antes de PR | Propuesta o validación de Test Plan, suites por PBI y suite E2E, con cobertura por `REQ-` |
| `sync backlog` (flujo, no OpenSpec nativo) | Paso transversal / a demanda | Consulta Azure DevOps vía MCP, compara PBIs/Tasks con artefactos del change e informa deriva |
| `trazabilidad` (flujo) | Tras `archive` y antes del PR, o cuando falten enlaces | Matriz de trazabilidad épica/PBI/Tasks/Test Suites/commits/artefactos/`REQ-` |
| `revisión de riesgos` (flujo) | Antes de implementar cambios críticos | Informe de riesgos y mitigaciones para human-in-the-loop |
| `flujo bugfix` (flujo) | Bugs pequeños / hotfix | Plan breve de fix, cambios mínimos, tests y trazabilidad AB# |
| `handoff` (flujo) | Antes de `apply` o al cambiar de herramienta/agente | Paquete de contexto limpio para implementación |
| `openspec validate <change>` (opcional) | Fase 4 | Informe de coherencia proposal ↔ spec ↔ design |
| `apply <change-name>` | Fase 7 | Código, tests, doc actualizada, `tasks.md` marcado |
| `openspec show <change>` | Cualquier fase | Ver detalle de un change activo |
| `openspec list` | Cualquier fase | Ver changes activos |
| `archive <change-name>` | Fase 8 | Spec delta fundido en `openspec/specs/`, change movido a `archive/` |
| `cierre` (flujo) | Tras merge / Fase 8 | Resumen ejecutivo, cierre DevOps y checklist de archive |

---

## 14. Migración desde spec-kit (v1) — qué cambia en la práctica

| Aspecto | spec-kit (v1) | OpenSpec (v2) |
|---|---|---|
| Estructura de carpetas | `specs/<num>-<slug>/` por feature | `openspec/specs/<capability>/` (vivo) + `openspec/changes/<slug>/` (propuesta) |
| Ciclo de vida del spec | Se archiva o borra a los 6-12 meses | Nunca se archiva mientras la capacidad exista; se actualiza con cada change |
| Generación de artefactos | Secuencial: `/specify` → `/clarify` → `/plan` → `/tasks` | Conjunta: `propose` genera proposal + spec delta + design + tasks a la vez; la revisión sigue siendo secuencial |
| Constitution | `constitution.md` | `project.md` + `AGENTS.md` |
| Punto de partida de la feature | Se asumía épica ya creada en DevOps | Fase de Discovery previa, que puede generar o validar épica y PBIs funcionales |
| Herramienta/agente de implementación | Implícitamente ligado a la herramienta del equipo | Agnóstico de herramienta; el mismo flujo puede ejecutarse con la herramienta/agente elegido por el equipo |
| Enfoque | Más fuerte en greenfield | "Brownfield-first": pensado para sistemas existentes, encaja mejor con Discovery |

---

## 15. Cobertura funcional de v1 en v2

| Paso de v1 | Cobertura en v2 | Mejora añadida |
|---|---|---|
| PMO genera AF | Discovery | Lee Word/PDF/DevOps, audita contexto y estructura dudas antes de proponer |
| Épica/Feature en DevOps | Discovery + Fase 2 | Valida o propone épica y PBIs antes de tocar DevOps |
| Cola priorizada y rama feature | Fase 3 | Rama y change OpenSpec alineados con PBI |
| `/specify` | `propose` | Genera proposal + spec delta en modelo OpenSpec |
| `/clarify` | `explore`, iteración de `propose`, PMO con human-in-the-loop | Evita inventar un comando no nativo y mantiene aclaración de negocio |
| `/plan` | `design.md` | Mantiene diseño técnico, alineado con skills y `project.md` |
| `/analyze` | `openspec validate` + `validación del change` | Amplía coherencia a DevOps, Test Plan, tasks y trazabilidad |
| PBIs + Test Plan | Fase 5 + `validación Test Plan` | Añade sincronización PBI + Tasks y estimación por task |
| Estimación MCP | `estimación` | Calcula granular por task y suma por PBI |
| `/tasks` | `tasks.md` generado por `propose` y revisado en Fase 6 | Añade validación, sincronización a Tasks DevOps y sync backlog |
| `/implement` | `apply` | Añade implementación agnóstica de herramienta y handoff limpio |
| PR review + QA | Fase 8 | Mantiene revisión IA + human-in-the-loop y Test Suite de PBI/E2E |
| Cierre y trazabilidad | `archive` + `cierre` | Spec vivo en `openspec/specs/` y change archivado |
| Reglas de agente | `project.md` + `AGENTS.md` | Añade fuente de verdad multi-plano y sync DevOps |

---

## 16. Notas sobre adopción

Recomendaciones para introducir esta versión progresivamente:

- **No aplicar SDD a todo desde el día uno**. Empezar con 2-3 features piloto de complejidad media, incluyendo al menos una en un repo brownfield para probar Discovery a fondo.
- **Mantener el flujo actual en paralelo** para features pequeñas y mantenimiento.
- **Revisar a las 4-6 semanas** qué partes aportan valor y cuáles generan overhead, prestando especial atención a si Discovery se está haciendo demasiado pesado para repos ya maduros (ver sección 10, decisión "Discovery completo vs ligero").
- **Negociar con PMO progresivamente** mejoras al formato del análisis funcional, mostrando evidencia de las ventajas.
- **No automatizar prematuramente** la creación de PBIs ni la estimación. Validar manualmente hasta consolidar confianza.
- **`project.md` vivo**: revisar y actualizar cada pocas features según se descubran patrones, igual que la `constitution.md` en v1.
- **Herramienta/agente de implementación**: empezar con una herramienta/agente de referencia por equipo o repo hasta que el equipo tenga soltura con OpenSpec. Si se permite usar más de una herramienta, documentar cuándo se cambia y exigir handoff antes de continuar.

---

## 17. Empaquetado del flujo: el plugin `maz-core-sdd`

Esta sección no redefine la metodología: describe cómo se materializa en un artefacto instalable. El flujo se empaqueta como **`maz-core-sdd`**, un wrapper CLI versionado de OpenSpec (prefijo `maz`) pensado para usarse desde IAs (Claude Code, Codex, Copilot, Cursor) y scripts. Fuerza siempre el schema del flujo (plantillas OPSX con trazabilidad a PBI de Azure DevOps y human-in-the-loop) y trae OpenSpec como dependencia; no incorpora IA propia.

### Qué prepara en el repo

Un solo comando de inicialización deja el repo listo: inicializa OpenSpec con el schema del flujo, genera por cada IA seleccionada un "stub" ligero que apunta a las skills del plugin, y deja la configuración de los MCPs del flujo y una plantilla de pipeline. Es idempotente y no pisa ficheros ajenos.

### Skills que guían el flujo

El plugin trae un conjunto de skills (definición única en el plugin, no se copian al repo) que cubren todas las fases del flujo: discovery, propuesta, diseño/validación, planificación y estimación, gates de human-in-the-loop (skills obligatorias, validación del change, sincronización de backlog, riesgos, trazabilidad, checklist HITL), implementación, handoff, cierre y bugfix. Las skills de los comandos de workflow tienen **gate**: el comando se bloquea hasta invocar su skill, forzando pasar por el procedimiento.

### Gate de CI que bloquea el merge

El plugin ofrece un gate determinista (sin IA) que materializa el "Gate mínimo antes de merge": comprueba que el change valida, que las tareas están completas y que las evidencias de los gates están aprobadas. Se configura como validación de PR para bloquear el merge si algo falta. No rehace el razonamiento: verifica que cada gate se ejecutó y se aprobó dejando su evidencia.

### Integración con MCPs y wiki

El cliente de los MCPs es el **agente**, no el CLI: el plugin deja la configuración para que el agente conecte los MCPs del flujo (skills corporativas y Azure DevOps: work items y Test Plans). También permite publicar la documentación del repo al wiki de Azure DevOps como paso human-in-the-loop.

### Qué garantiza

- El schema del flujo se aplica siempre y **no se copia al repo** del equipo (vive como capa global de OpenSpec).
- Solo se ejecutan los comandos y subcomandos permitidos (allowlist).
- Los puntos human-in-the-loop y la trazabilidad a Azure DevOps se conservan.

### Comandos del CLI (`maz`)

Cada paso lógico de la metodología encaja en un comando `maz`. Algunos ya existen en el plugin y otros son los que necesita incorporar para cubrir el flujo completo; hoy estos últimos se ejecutan como skills de metodología vía `maz skill <name>`.

| Comando `maz` | Paso lógico / fase que materializa |
|---|---|
| `maz init` | Fase 0 — preparación del repo (OpenSpec + skill-stubs + config MCP + pipeline) |
| `maz discovery` | Fase 1 — Discovery: auditoría, tipo de proyecto y épica/PBIs candidatas o validadas |
| `maz explore` | Apoyo — conversación exploratoria antes/durante un change |
| `maz propose` | Fase 3 — propuesta por PBI (proposal + spec delta + design + tasks) |
| `maz validate` | Fases 3-4 — validación del change contra el schema OpenSpec |
| `maz validate-change` | Fases 3-6 — coherencia proposal ↔ spec ↔ design ↔ tasks ↔ DevOps ↔ Test Plan |
| `maz skills-check` | Transversal — exigir skills obligatorias del cliente |
| `maz risk-review` | Fases 4/7 — revisión de riesgos (datos, seguridad, dominio…) |
| `maz estimate` | Fases 5-6 — estimación por task (MCP) y suma por PBI |
| `maz test-plan` | Fase 5 / pre-PR — proponer o validar Test Plan y Suites |
| `maz sync-backlog` | Transversal / a demanda — comparar backlog DevOps vs artefactos del repo |
| `maz handoff` | Pre-Fase 7 — paquete de contexto limpio para implementación |
| `maz apply` | Fase 7 — implementación asistida de las tasks |
| `maz hitl-check` | Todas las fases — checklist human-in-the-loop por fase |
| `maz sync` | Volcado del delta de specs a las specs vivas |
| `maz archive` | Fase 8 — archivado del change: funde el spec delta en las specs vivas (asigna IDs `REQ-` y estampa procedencia) y mueve el change a `archive/` |
| `maz trace` | Fase 8 — matriz de trazabilidad Épica ↔ PBI ↔ Tasks ↔ commits y verificación de `REQ-` (ID + procedencia) |
| `maz closeout` | Fase 8 — cierre organizacional y técnico tras merge |
| `maz bugfix` | Mantenimiento — flujo ligero gobernado para bugs pequeños |
| `maz gate` | CI — bloquea el merge si faltan validación, tareas o evidencias |
| `maz status` / `maz list` | Estado del change y changes activos (solo lectura) |
| `maz doctor` / `maz config` | Diagnóstico del entorno y configuración efectiva (solo lectura) |
| `maz docs check\|publish` | Publicación de documentación al wiki de Azure DevOps (HITL) |
| `maz skill <name>` | Invocar una skill del flujo (deja la prueba para el gate) |
| `maz version` / `maz help` | Versión y ayuda |

### Distribución

Se distribuye como paquete instalable (registro npm, tarball interno o desde git), agnóstico del stack del repo (sirve para .NET, Python, frontend u otros). El detalle técnico completo (arquitectura, versiones, MCPs, flags) vive en el `README.md` del propio plugin.
