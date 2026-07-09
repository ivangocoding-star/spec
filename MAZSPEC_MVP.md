# MazSpec — MVP (Walking Skeleton)

**Versión:** 0.1 · **Documento derivado** (regenerado desde `MVP_TEMPLATE.md` §0 + FLUJO).

> **No editar a mano de forma independiente.** Este documento es la rebanada "walking skeleton"
> de [`MAZSPEC_ARCHITECTURE_FLUJO.md`](./MAZSPEC_ARCHITECTURE_FLUJO.md). Cuando cambie FLUJO,
> **regenéralo** siguiendo [`MVP_TEMPLATE.md`](./MVP_TEMPLATE.md) §0.

> **Objetivo del MVP en una frase:** demostrar de punta a punta que **OpenSpec funciona debajo**
> (con su `config.yaml` nativo, su custom schema del flujo y sus workflows) y que un cambio real
> recorre `init → propose → apply → archive` con **Claude Code**, produciendo un PR con **código +
> spec vivo actualizado + change archivado** — **sin** DevOps, sin `REQ-`, sin extensiones, sin
> gobierno todavía.

Es un **esqueleto que camina**: lo más fino que aporta valor e2e. Cada capa posterior (extensiones,
skills, trazabilidad, MCP, gobierno) **cuelga de aquí sin rehacer** lo construido.

---

## 1. Decisiones que fijan este MVP

| Decisión | Elección | Por qué |
|---|---|---|
| Alcance | **Walking skeleton e2e** | De-riesga lo único que puede invalidar la arquitectura: que OpenSpec no se comporte como asumimos (ADR-001: OpenSpec es el motor) |
| Backlog | **Modo manual** (sin MCP Azure DevOps) | El MVP no debe depender de fases posteriores (MCP/DevOps): el AF se aporta local, pegado en Discovery (§46 "Dependencias del MVP") |
| Provider | **Claude Code** (único) | Un solo adaptador de referencia; añadir agentes no toca el Core (ADR-005) |
| Schema del flujo | **Empaquetado en el npm `mazspec`, instalado a nivel usuario por `init`** | Reproducible y atado a la versión (ADR-019). OpenSpec no resuelve schemas de terceros → `mazspec init` lo **sincroniza al dir de schemas *usuario*** de OpenSpec; no se copia al repo; `doctor` detecta un schema project-local que lo sombree |
| Lenguaje / build | **TypeScript + Node; monorepo npm workspaces + `tsc`** | ADR-009; distribución npm multiplataforma; binario `mazspec` vía `npm link` en desarrollo |
| Conducción del agente | **Orquestar + instruir** (no invocar IA) | `propose`/`apply` preparan el estado y **guían** los `/opsx:*`; `archive` = passthrough a `openspec archive` con **gate determinista** (validate + gate K por evidencia) (§19) |

---

## 2. Alcance — qué ENTRA y qué NO

### Entra (IN)
- **CLI `mazspec`** (TS/Node), fina: interpreta comandos y delega. Sin lógica de dominio.
- **OpenSpec Adapter**: detecta/usa `openspec`, ejecuta `init`, fija el schema, y conduce los
  workflows; aísla toda la superficie de la CLI de OpenSpec en un paquete.
- **Schema del flujo built-in** (`mazspec-flow`): `schema.yaml` + `templates/{proposal,spec,design,
  tasks}.md`, empaquetado dentro de `mazspec` (ADR-019) y **sincronizado por `mazspec init` al dir
  de schemas *usuario*** de OpenSpec (OpenSpec no resuelve schemas de terceros).
- **`mazspec init`**: deja el repo listo — sincroniza el schema a nivel usuario, `openspec init`,
  `openspec/config.yaml` con `schema: mazspec-flow`, crea `specs/`/`changes/` (openspec no las crea
  en `init`) y *stubs* de Claude Code. **Idempotente**.
- **Provider Claude Code** (mínimo): traduce contexto/instrucciones a `.claude/`.
- **Discovery manual**: plantilla `discovery.md` que el humano rellena con el AF pegado (sin MCP);
  Discovery ligero, no la máquina completa del §22.
- **Flujo e2e**: `propose → 👤 → apply → 👤 → archive` sobre una rama real, con los **2 gates HITL**
  imprescindibles del §31 (revisar proposal + spec delta; validar implementación).
- **`mazspec validate`**: passthrough a `openspec validate` (estructura del change).
- **`mazspec status` / `doctor`**: estado del change / smoke test propio de la superficie OpenSpec.

### No entra (OUT — explícito, para no confundir "no hecho" con "olvidado")
- Registry, Cache, Resolver, instalación de **Packs**, índice de **Skills**, presupuesto de
  contexto (§10–§13, §17).
- **MCP Azure DevOps**, PBIs, estimación en UV, Test Plans/Suites (§16, §23, §26).
- **`REQ-`**, matriz de trazabilidad, `mazspec gate` de gobierno, `sync-backlog`, `trace`
  (§30, §32) — y con ello la **concurrencia C3/C4**: el MVP asume **un change a la vez**.
- Múltiples Providers, políticas corporativas, firmas, marketplace (§37–§39).

---

## 3. Milestones (orden de ejecución)

### M0 — Spike de verificación de OpenSpec *(de-risk primero)*
- **Objetivo:** pasar los supuestos sobre OpenSpec de "verificado por docs" a "verificado por
  **ejecución**", **antes** de escribir código de MazSpec.
- **Tareas:** instalar `openspec`; correr a mano `openspec init`, `schema which/fork`,
  `new change`, editar un delta, `validate`, `archive`; observar cómo se funde el delta en `specs/`
  y cómo se resuelve el schema (package vs user vs project-local).
- **Criterio de aceptación:** cada supuesto marcado ✅/⚠️/❌ **por observación real**; decisión
  **go / no-go** documentada.
- **Roadmap:** prerequisito transversal (no es una fase del §46).

### M1 — Esqueleto CLI + schema built-in + `init`
- **Objetivo:** `mazspec init` deja un repo listo con OpenSpec debajo y el schema del flujo aplicado
  sin copiarse al repo.
- **Entregables:** paquete `mazspec` (CLI + OpenSpec Adapter); `mazspec-flow` empaquetado;
  `mazspec init` idempotente; `mazspec doctor` (smoke test propio).
- **Criterio de aceptación:** en un repo vacío, `mazspec init` crea `openspec/` con
  `config.yaml → schema: mazspec-flow`; `openspec schema which mazspec-flow` resuelve **a nivel
  usuario** (`Source: user`), **no** a `openspec/schemas/` del repo; re-ejecutar `init` no pisa
  ficheros; `mazspec doctor` en verde.
- **Roadmap:** §46 fase 1 (Core inicial) + parte de fase 4.

### M2 — Provider Claude Code + Discovery manual
- **Objetivo:** el contexto llega a Claude Code y el humano puede arrancar desde un AF pegado.
- **Entregables:** Provider Claude Code (stubs `.claude/` que apuntan al método); plantilla
  `docs/discovery/<iniciativa>-discovery.md`; comando `mazspec discovery` (ligero, manual).
- **Criterio de aceptación:** tras `init`, Claude Code ve las instrucciones del flujo (stubs +
  slash-commands `/opsx:*`); un `discovery.md` generado y rellenado a mano queda como entrada
  válida del siguiente paso.
- **Roadmap:** §46 fase 5 (Providers) recortada a **un** provider + inicio de fase 4 (Discovery).

### M3 — Flujo e2e `propose → apply → archive`  *(Definition of Done del MVP)*
- **Objetivo:** **el corazón del MVP** — un cambio real recorre el ciclo con 2 gates HITL.
- **Entregables:** `mazspec propose/apply/archive` que conducen los workflows de OpenSpec vía
  Claude Code (orquestar+instruir); gates HITL **3** (proposal + spec delta) y **K** (validar
  implementación) del §31/§20.
- **Criterio de aceptación (DoD):** en el **repo piloto**, partiendo de una necesidad pequeña, se
  genera `proposal.md` + spec delta + `design.md` + `tasks.md`; tras 👤 se implementa con Claude
  Code y se marcan las tareas; tras 👤 se `archive` en la rama (delta fundido en
  `openspec/specs/<cap>/spec.md`, change movido a `changes/archive/`); el PR contiene **código +
  spec vivo actualizado + change archivado**; el schema **nunca** se copió al repo.
- **Roadmap:** §46 fase 4 (flujo SDD) sin gobierno.

### M4 — Validación mínima + endurecer + piloto
- **Objetivo:** que no sea una demo frágil.
- **Entregables:** `mazspec validate` (passthrough) y `mazspec status`; manejo de los modos de
  fallo del §28 (`validate` rojo bloquea `archive`; gate HITL pendiente bloquea; `apply` parcial se
  retoma sin rehacer tareas marcadas); README del paquete.
- **Criterio de aceptación:** 2-3 features piloto reales (§48), una de ellas **brownfield**,
  completadas e2e; los dos modos de fallo bloquean como se espera; lista de **fricciones** para
  priorizar la siguiente capa.
- **Roadmap:** cierre de fase 1 + preparación de fase 2.

---

## 4. Arquitectura del MVP (subconjunto del §18)

Solo estos paquetes; el resto del §18 se difiere:

```text
mazspec/
    packages/
        cli          # interpreta comandos, delega
        core         # contratos mínimos: Provider, Configuration, constantes del flujo
        openspec     # OpenSpec Adapter: init, schema, config, workflows, archive
        providers    # solo claude-code
        schemas      # schema built-in mazspec-flow + templates
    tests/  README.md
```

**Diferidos del §18:** `resolver`, `registry`, `cache`, `extensions` (llegan con Packs/Skills).
Build: **npm workspaces + `tsc -b`** (TS ESM/NodeNext); binario `mazspec` vía `npm link`.

---

## 5. Cómo se verifica el MVP (end-to-end)

1. Repo limpio → `mazspec init` → confirmar `openspec/` + `config.yaml` + `schema which
   mazspec-flow` = `Source: user` (**no** en `openspec/schemas/`).
2. `mazspec doctor` → smoke test de la superficie OpenSpec en verde.
3. `mazspec discovery <slug>` + rellenar `discovery.md` con un AF de ejemplo (manual).
4. `mazspec propose <slug>` → revisar proposal + spec delta (👤 gate 3).
5. `mazspec apply` con Claude Code → implementar, ejecutar tests, revisar (👤 gate K).
6. `mazspec archive` en la rama → PR a `develop` con **código + spec vivo + change archivado**.
7. Confirmar que `openspec/specs/<cap>/spec.md` refleja el delta y que el schema **nunca** se copió
   al repo. (Modos de fallo: `validate` rojo / gate K pendiente **bloquean** `archive`.)

> El manual paso a paso y las pruebas del agente por milestone están en `MVP_TEMPLATE.md` (§2 y §3).

---

## 6. Riesgos del MVP y mitigación

| Riesgo | Mitigación |
|---|---|
| OpenSpec no se comporta como asumimos | **M0 primero**; go/no-go antes de invertir |
| Un schema project-local del repo sombrea al built-in de usuario | Precedencia Project > User (verificada); `mazspec doctor` detecta el shadow y avisa; el *flow enforcement* lo previene |
| Acoplarse a la CLI de OpenSpec y que cambie | Aislar todo en `packages/openspec`; `mazspec doctor` detecta drift |
| Alcance se infla ("ya que estamos, Packs…") | La sección 2 OUT es contrato: lo de fuera **no** entra al MVP |

---

## 7. Relación con el Roadmap (§46)

- **MVP ≈ fase 1 (Core inicial)** + rebanada de **fase 4 (flujo SDD)** + **un** provider de
  **fase 5**, **sin** gobierno.
- **Siguiente capa** (post-MVP), en el orden de las fases del §46: (2) Extensiones/Resolver/Cache →
  (3) Skills + contexto → (6) MCP Azure DevOps + `REQ-`/trazabilidad + gates → (7) seguridad
  → (8) ecosistema. El **estado y el siguiente paso concreto** (P3 — piloto en repo de producción
  real) se trackean en el **cuadro del §46 de FLUJO**.
- La concurrencia (C3/C4) y la semántica de merge `MODIFIED`/`MODIFIED` entran **con** la
  trazabilidad `REQ-`, no antes (el MVP asume **un change a la vez**).
