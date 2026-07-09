# MazSpec — MVP (Walking Skeleton)

**Versión:** 0.1 · Deriva de [`MAZSPEC_ARCHITECTURE_FLUJO.md`](./MAZSPEC_ARCHITECTURE_FLUJO.md) §46 (Roadmap) y §48 (Adopción).

> **Objetivo del MVP en una frase:** demostrar de punta a punta que **OpenSpec funciona
> debajo** (con su config, su custom schema built-in y sus workflows) y que un cambio real
> recorre `init → propose → apply → archive` con **Claude Code**, produciendo un PR con
> código + spec vivo actualizado + change archivado — **sin** DevOps, sin REQ-, sin
> extensiones, sin gobierno todavía.

Este MVP es un **esqueleto que camina**: lo más fino que aporta valor e2e. Cada capa
posterior (extensiones, skills, trazabilidad, MCP, gobierno) cuelga de aquí **sin rehacer**
lo construido.

---

## 1. Decisiones que fijan este MVP

| Decisión | Elección | Por qué |
|---|---|---|
| Alcance | **Walking skeleton e2e** | De-riesga lo único que puede invalidar la arquitectura: que OpenSpec no se comporte como asumimos |
| Backlog | **Modo manual** (sin MCP Azure DevOps) | No depender de roadmap fases 5/6 para tener algo funcionando; el AF se aporta local |
| Provider | **Claude Code** (único) | Un solo adaptador de referencia; el resto se añade después sin tocar Core (ADR-005) |
| Schema del flujo | **Built-in en el npm `mazspec`** | Reproducible, atado a la versión (ADR-019); no se copia al repo |
| Lenguaje | **TypeScript + Node** | ADR-009; distribución npm multiplataforma |

---

## 2. Alcance — qué ENTRA y qué NO

### Entra (IN)
- **CLI `mazspec`** (TS/Node), fina: interpreta comandos y delega. Sin lógica de dominio.
- **OpenSpec Adapter**: instala/detecta `openspec`, ejecuta `init`, selecciona el schema y
  el profile, y conduce los workflows.
- **Schema del flujo built-in** (`mazspec-flow`): `schema.yaml` + `templates/{proposal,
  specs,design,tasks}.md`, empaquetado dentro de `mazspec` (ADR-019).
- **`mazspec init`**: deja el repo listo — `openspec init`, `openspec/config.yaml` con
  `schema: mazspec-flow`, profile activado y *stubs* de Claude Code. Idempotente.
- **Provider Claude Code** (mínimo): traduce contexto/instrucciones a `.claude/`.
- **Discovery manual**: plantilla `discovery.md` que el humano rellena con el AF pegado
  (sin MCP). Discovery ligero, no la máquina completa del §22.
- **Flujo e2e**: `propose → 👤 → apply → 👤 → archive` sobre una rama real, con los 2 gates
  HITL imprescindibles (revisar proposal/spec; validar implementación).
- **`mazspec validate`**: passthrough a `openspec validate` (estructura del change).
- **`mazspec status` / `doctor`**: estado del change / smoke test de la superficie OpenSpec.

### No entra (OUT — explícito, para no confundir "no hecho" con "olvidado")
- Registry, Cache, Resolver, instalación de **Packs**, índice de **Skills**, presupuesto de
  contexto (§10-§13, §17).
- **MCP Azure DevOps**, PBIs, estimación en UV, Test Plans/Suites (§16, §23, §26).
- **`REQ-`**, matriz de trazabilidad, `mazspec gate` de gobierno, `sync-backlog`, `trace`
  (§30, §32) — y con ello **la concurrencia C3/C4**: el MVP asume **un change a la vez**.
- Múltiples Providers, políticas corporativas, firmas, marketplace (§37-§39).

---

## 3. Milestones (orden de ejecución)

### M0 — Spike de verificación de OpenSpec  *(de-risk primero, ½–1 día)*
**Objetivo:** convertir la tabla del §5 de "verificado por docs" a "verificado por
ejecución" **antes** de escribir código de MazSpec.
**Tareas:** instalar `openspec`; correr a mano `openspec init`, `openspec schema init/which`,
`openspec config profile`, `openspec new change`, editar un delta, `openspec archive`;
observar cómo se funde el delta en `specs/` y cómo se resuelve el schema built-in vs
project-local.
**Criterio de aceptación:** cada fila del §5 marcada ✅/⚠️/❌ **por observación real**;
decisión **go / no-go** y ajustes documentados en el §5.
**Roadmap:** prerequisito transversal (no es una fase del §46).

### M1 — Esqueleto CLI + schema built-in + `init`
**Objetivo:** `mazspec init` deja un repo listo con OpenSpec debajo y el schema built-in
aplicado sin copiarse al repo.
**Entregables:** paquete `mazspec` (CLI + OpenSpec Adapter); `mazspec-flow` empaquetado;
`mazspec init` idempotente; `mazspec doctor` (smoke test §5).
**Criterio de aceptación:** en un repo vacío, `mazspec init` crea `openspec/` con
`config.yaml → schema: mazspec-flow`; `openspec schema which` resuelve al built-in del
paquete (no a `openspec/schemas/`); re-ejecutar `init` no pisa ficheros.
**Roadmap:** §46 fase 1 (Core inicial) + parte de fase 4.

### M2 — Provider Claude Code + Discovery manual
**Objetivo:** el contexto llega a Claude Code y el humano puede arrancar desde un AF pegado.
**Entregables:** Provider Claude Code (stubs `.claude/` que apuntan al método); plantilla
`docs/discovery/<iniciativa>-discovery.md`; comando `mazspec discovery` (ligero, manual).
**Criterio de aceptación:** tras `init`, Claude Code ve las instrucciones del flujo; un
`discovery.md` rellenado a mano queda como entrada del siguiente paso.
**Roadmap:** §46 fase 5 (Providers) recortada a **un** provider + inicio de fase 4 (Discovery).

### M3 — Flujo e2e `propose → apply → archive`
**Objetivo:** **el corazón del MVP** — un cambio real recorre el ciclo con 2 gates HITL.
**Entregables:** `mazspec propose/apply/archive` que conducen los workflows de OpenSpec vía
Claude Code; gates HITL 3 (proposal+spec) y K (validar implementación) del §31.
**Criterio de aceptación (Definition of Done del MVP):** en el **repo piloto**, partiendo de
una necesidad pequeña, se genera `proposal.md` + spec delta + `design.md` + `tasks.md`; tras
👤 se implementa con Claude Code; tras 👤 se `archive` en la rama (delta fundido en
`openspec/specs/<cap>/spec.md`, change movido a `changes/archive/`); el PR contiene **código
+ spec vivo actualizado + change archivado**.
**Roadmap:** §46 fase 4 (flujo SDD) sin gobierno.

### M4 — Validación mínima + endurecer + piloto
**Objetivo:** que no sea una demo frágil.
**Entregables:** `mazspec validate` (passthrough) y `mazspec status`; manejo básico de
errores (`apply` parcial se retoma; `validate` rojo bloquea avanzar, §28 "Modos de fallo");
README del paquete.
**Criterio de aceptación:** 2-3 features piloto reales (§48), una de ellas brownfield,
completadas e2e; lista de fricciones para priorizar la siguiente capa.
**Roadmap:** cierre de fase 1 + preparación de fase 2.

---

## 4. Arquitectura del MVP (subconjunto del §18)

Solo estos paquetes; el resto del §18 se difiere:

```text
mazspec/
    packages/
        cli          # interpreta comandos, delega
        core         # contratos mínimos: Context, Configuration, Provider
        openspec     # OpenSpec Adapter: init, schema, profile, workflows, archive
        providers    # solo claude-code
        schemas      # schema built-in mazspec-flow + templates
    tests/  README.md
```

**Difuridos del §18:** `resolver`, `registry`, `cache`, `extensions` (llegan con Packs/Skills).

---

## 5. Cómo se verifica el MVP (end-to-end)

1. Repo piloto limpio → `mazspec init` → confirmar `openspec/` + `config.yaml` +
   `schema which` = built-in.
2. `mazspec doctor` → smoke test de la superficie OpenSpec en verde.
3. Rellenar `discovery.md` con un AF de ejemplo (manual).
4. `mazspec propose <slug>` → revisar proposal + spec delta (👤).
5. `mazspec apply` con Claude Code → revisar implementación y tests (👤).
6. `mazspec archive` en la rama → PR a `develop` con código + spec vivo + change archivado.
7. Confirmar que `openspec/specs/<cap>/spec.md` refleja el delta y que el schema **nunca**
   se copió al repo.

---

## 6. Riesgos del MVP y mitigación

| Riesgo | Mitigación |
|---|---|
| OpenSpec no se comporta como asumimos | **M0 primero**; go/no-go antes de invertir |
| El schema built-in no gana a un project-local | Confirmar en M0; si hace falta, allowlist mínima que fije el schema |
| Acoplarse a la CLI de OpenSpec y que cambie | Aislar todo en `packages/openspec`; `doctor` detecta drift |
| Alcance se infla ("ya que estamos, Packs…") | Sección 2 OUT es contrato: lo de fuera **no** entra al MVP |

---

## 7. Relación con el Roadmap (§46)

- **MVP ≈ fase 1 (Core inicial)** + rebanada de **fase 4 (flujo SDD)** + **un** provider de
  **fase 5**, **sin** gobierno.
- **Siguiente capa** (post-MVP), en este orden sugerido: (2) Extensiones/Resolver/Cache →
  (3) Skills + contexto → (6) MCP Azure DevOps + `REQ-`/trazabilidad + gates → (7) seguridad
  → (8) ecosistema.
- La concurrencia (C3/C4) y la semántica de merge `MODIFIED`/`MODIFIED` entran **con** la
  trazabilidad `REQ-`, no antes (el MVP asume un change a la vez).
