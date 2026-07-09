# MazSpec — Plantilla de (re)generación del MVP (`MVP_TEMPLATE`)

**Para qué es este documento.** Es la **plantilla para (re)generar el MVP** de MazSpec cuando se
regenere el flujo (`MAZSPEC_ARCHITECTURE_FLUJO.md`). No es un registro de evidencia: es
*forward-looking* y reutilizable. Reúne (0) el **procedimiento para regenerar `MAZSPEC_MVP.md`
cuando cambie FLUJO**, (1) las **consideraciones técnicas** que hay que tener en cuenta al
implementar, (2) las **pruebas que debe hacer el agente** durante la implementación, y (3) un
**manual paso a paso para que una persona** verifique el MVP una vez creado.

**Relación con los otros documentos:**
- `MAZSPEC_ARCHITECTURE_FLUJO.md` — el **qué y el porqué** (visión, arquitectura, ADRs). Fuente
  de verdad. Las consideraciones de aquí son el espejo accionable de su **§49**. El **§46** (roadmap)
  lleva un **cuadro** que apunta a esta plantilla y registra el **estado y el siguiente paso (P3)**.
- `MAZSPEC_MVP.md` — el **plan de milestones** (M0–M4) y su alcance (IN/OUT). Deriva de FLUJO.
- **Esta plantilla** — el **cómo** regenerar, implementar y probar el MVP.

> **Regla de oro para (re)generar el MVP:** un milestone no se da por bueno hasta que (a) se
> cumplen las consideraciones técnicas que le aplican (§1) **y** (b) pasan las pruebas del agente
> (§2). El cierre del MVP exige además el manual humano (§3) en verde.

---

## 0. Regenerar `MAZSPEC_MVP.md` cuando cambie FLUJO

`MAZSPEC_MVP.md` es un **documento derivado**: es la rebanada "walking skeleton" de
`MAZSPEC_ARCHITECTURE_FLUJO.md` (la fuente de verdad). Cuando modifiques FLUJO, regenera MVP.md
siguiendo estos pasos. **No** edites MVP.md a mano de forma independiente: sale de FLUJO.

> **Prerrequisito.** Este procedimiento regenera MVP.md **a partir de FLUJO**: `FLUJO` debe existir
> (no se borra; solo se borra y regenera `MAZSPEC_MVP.md`). Reparto de responsabilidades: **esta
> plantilla** aporta el procedimiento (§0), los **criterios de aceptación** (§2) y el **manual de
> verificación** (§3), que son lo MVP-específico que FLUJO no tiene literal; **FLUJO** aporta las
> **definiciones canónicas** (ADRs §47, fases §46, componentes §9–§18, supuestos §5, consideraciones §49).

**Cuándo regenerar:** siempre que el cambio en FLUJO toque algo que esté **dentro del alcance del
MVP** (un ADR, un supuesto de OpenSpec, un comando del flujo, una fase 0–8 implicada, la estructura
de paquetes, o el §49). Cambios que solo afectan a fases/capas OUT del MVP (Packs, Skills, MCP
DevOps, `REQ-`, gobierno, concurrencia) **no** obligan a regenerar MVP.md.

**Pasos:**

1. **Diff de FLUJO.** Identifica qué cambió respecto a la versión con la que se generó el MVP.md
   actual (revisa el changelog de la cabecera de FLUJO y/o `git diff`). Anota cada cambio.
2. **Filtra por alcance del MVP.** Para cada cambio, decide si entra (IN) o no (OUT) según el
   contrato del MVP: **IN** = walking skeleton e2e, **modo manual** (sin backlog/MCP), **un solo
   Provider** (Claude Code), **schema del flujo forzado**, **un change a la vez**. **OUT** =
   Registry/Cache/Resolver/Packs/Skills/contexto, MCP Azure DevOps/PBI/estimación/Test Plans,
   `REQ-`/trazabilidad/`gate` de gobierno/`sync-backlog`/`trace`, concurrencia C3/C4, múltiples
   Providers, firmas/marketplace. Lo OUT se refleja en MVP.md **solo** en la sección "No entra".
3. **Re-deriva sección por sección** usando el mapa de abajo. Mantén la estructura de MVP.md
   (§1 Decisiones · §2 Alcance IN/OUT · §3 Milestones M0–M4 · §4 Arquitectura · §5 Verificación
   e2e · §6 Riesgos · §7 Relación con Roadmap).
4. **Aplica las consideraciones verificadas (FLUJO §49 / §1 de esta plantilla).** El MVP.md
   regenerado **no** debe reintroducir supuestos ya corregidos (p. ej. "el schema se resuelve desde
   el paquete de MazSpec"): usa siempre la versión verificada (schema a **nivel usuario**, `doctor`
   propio, orquestar+instruir, `init` crea las carpetas, etc.).
5. **Alinea las decisiones (§1 de MVP.md) con los ADRs de FLUJO §47** (Alcance, Provider único =
   ADR-005, schema built-in = ADR-019 revisado, lenguaje = ADR-009, build). Si un ADR cambió, la
   fila correspondiente de la tabla de decisiones cambia.
6. **Revisa criterios de aceptación de los milestones (§3).** Cada criterio debe seguir siendo
   verificable con los comandos reales (los de §2 y §3 de esta plantilla). Si FLUJO cambió un
   comando o una fase, ajusta el milestone y su criterio.
7. **Coherencia final:** MVP.md no referencia ficheros borrados; la sección OUT sigue excluyendo lo
   post-MVP; los nombres de comando coinciden con la CLI (§19 de FLUJO). Sin `⬜`/placeholders.
8. **Propaga a esta plantilla si hace falta.** Si un cambio de FLUJO altera una **consideración
   técnica** o una **prueba**, actualiza también §1/§2/§3 de esta plantilla y el §49 de FLUJO.
   Luego, al (re)implementar, aplica la "Regla de oro" (consideraciones + pruebas del agente +
   manual humano).

**Estructura objetivo de `MAZSPEC_MVP.md`** (reprodúcela sin adivinar):

```text
Cabecera: objetivo del MVP en una frase + "esqueleto que camina" (cada capa cuelga sin rehacer)
1. Decisiones que fijan el MVP            (tabla)
2. Alcance — qué ENTRA (IN) y qué NO (OUT)
3. Milestones (orden de ejecución):
     M0 Spike de verificación de OpenSpec (de-risk primero)
     M1 Esqueleto CLI + schema built-in + init
     M2 Provider Claude Code + Discovery manual
     M3 Flujo e2e propose → apply → archive   (Definition of Done)
     M4 Validación mínima + endurecer + piloto
   (cada milestone: Objetivo · Entregables · Criterio de aceptación · Roadmap)
4. Arquitectura del MVP                   (subconjunto de §18: cli/core/openspec/providers/schemas)
5. Cómo se verifica el MVP (end-to-end)
6. Riesgos del MVP y mitigación
7. Relación con el Roadmap (§46)
```

**Mapa: cada parte de `MAZSPEC_MVP.md` ← su fuente** (⭐ = vive en esta plantilla; el resto en FLUJO):

| Parte de MVP.md | Fuente |
|---|---|
| Cabecera / objetivo en una frase | FLUJO §2 (Visión) + §46 (cuadro MVP) + §5 |
| §1 Decisiones (tabla) | FLUJO §47 ADRs (001/005/009/019) + §46 "Dependencias del MVP" + ⭐§1 consideraciones (C1/C6/C9) |
| §2 Alcance **IN** | FLUJO §18/§19 (comandos/paquetes) + §21 (`init`) + §22 (Discovery) |
| §2 Alcance **OUT** | ⭐§0 paso 2 (lista IN/OUT) + FLUJO §46 ("No al inicio") |
| §3 Objetivo + Entregables por milestone | FLUJO fases: §21 (init), §22 (discovery), §24 (propose), §28 (apply), §29 (archive), §30 (validación), §31 (gates HITL) |
| §3 **Criterio de aceptación** por milestone | ⭐§2 (PASS por milestone M0–M4) |
| §3 Roadmap por milestone | FLUJO §46 (cuadro MVP: "F1 + rebanada F4 + un provider F5") |
| §4 Arquitectura (paquetes) | FLUJO §18 (subconjunto) + ⭐§1 C9 |
| §5 Verificación e2e | ⭐§3 (manual, es un superset de los 7 pasos) + FLUJO §20/§34 |
| §6 Riesgos y mitigación | ⭐§1 (C1/C2/C8) + FLUJO §5 (supuestos) |
| §7 Relación con Roadmap | FLUJO §46 (fases + cuadro MVP) + ⭐§1 C10 (concurrencia post-MVP) |

**Regla:** FLUJO §49 es el guardarraíl. Tras regenerar MVP.md, verifica que ninguna afirmación
contradice una consideración de §49; si algo nuevo en FLUJO invalida una consideración, primero
actualiza §49 (y §1 de esta plantilla) y luego regenera.

---

## 1. Consideraciones técnicas a tener en cuenta (al implementar)

Verificadas por ejecución contra **openspec 1.5.0**. Espejo de FLUJO §49.

| # | Consideración | Qué implica en el código |
|---|---|---|
| **C1** | El schema del flujo **se resuelve a nivel *usuario*** de OpenSpec, no desde el paquete de MazSpec. OpenSpec solo resuelve `project > user > su propio package` y **no ve** el npm `mazspec`. | `mazspec init` **sincroniza** el schema (empaquetado en `@mazspec/schemas`) al dir de schemas usuario de OpenSpec: `getGlobalDataDir()/schemas` = `%LOCALAPPDATA%/openspec/schemas` (Windows), `$XDG_DATA_HOME/openspec/schemas` o `~/.local/share/openspec/schemas` (Unix/macOS). Copia idempotente (solo si el contenido difiere). Debe resolver como `Source: user`. |
| **C2** | Un `openspec/schemas/mazspec-flow/` en el repo **sombrea** al de usuario (precedencia Project). | `mazspec doctor` detecta el shadow (comprobar `openspec/schemas/<schema>/schema.yaml`) y lo marca en rojo. |
| **C3** | `openspec init` es **perezoso**: crea solo `config.yaml` + `.claude/commands/opsx/`. No crea `openspec/{specs,changes}` ni `project.md`/`AGENTS.md`. | `mazspec init` crea `openspec/specs` y `openspec/changes` explícitamente. `project.md`/`AGENTS.md` → gestión de MazSpec (diferidos en el MVP). |
| **C4** | `openspec doctor` nativo es insuficiente (solo "root/references"). | `mazspec doctor` = smoke test propio: openspec instalado + versión en rango + `schema which mazspec-flow` = user + carpetas + shadow. No envolver el nativo. |
| **C5** | `openspec new change <slug>` crea solo `dir` + `.openspec.yaml`. Los artefactos los escribe el agente vía `openspec instructions <artifact> --change <slug>`. | `mazspec propose` andamia el change y **guía** (`/opsx:propose`), no genera artefactos por sí mismo. |
| **C6** | `propose`/`apply` **orquestan + instruyen** (no invocan IA). `archive` = passthrough con **gate determinista**. | `archive` exige `openspec validate` OK **y** gate K por evidencia en `tasks.md` (todas las tareas `[x]` + `Implementation validated: Yes`); si no, no archiva. `--force` para saltar. |
| **C7** | `config.yaml`: template por defecto trae `schema:` (+ `context:`/`rules:` comentados); `references:` opcional (stores), no por defecto. | Fijar `schema: mazspec-flow` **idempotente** por edición de líneas (preservar comentarios). No asumir `references:`. |
| **C8** | Flags no interactivos: `openspec init --tools <t> --profile <core\|custom>`, `openspec archive -y`, `openspec validate <c>`, `openspec status --change <c>`, `openspec instructions <a> --change <c>`. | Aislar toda la CLI de OpenSpec en un paquete (`@mazspec/openspec`); en Windows lanzar vía shell componiendo la línea (evita `DEP0190`). |
| **C9** | Build: monorepo **npm workspaces + `tsc -b`** (TS ESM/NodeNext); binario `mazspec` vía `npm link`. | Paquetes MVP: `cli, core, openspec, providers, schemas`. Diferidos: `resolver, registry, cache, extensions`. |
| **C10** | `REQ-` no es nativo; `archive` **solo funde texto**. | `REQ-`/trazabilidad y concurrencia C3/C4 son **post-MVP**; el MVP asume **un change a la vez**. |

---

## 2. Pruebas que debe hacer el AGENTE al implementar (por milestone)

Criterios de PASS a comprobar antes de cerrar cada milestone. (Comandos de referencia; el agente
adapta rutas.)

### M0 — Spike de OpenSpec (de-risk, antes de escribir código)
En un directorio de usar y tirar, con `openspec` instalado:
- `openspec init --tools claude` → crea `config.yaml` + `.claude/commands/opsx/` (**no** specs/changes ni project.md/AGENTS.md) ⇒ confirma **C3**.
- `openspec schema which spec-driven` → `Source: package`; tras `openspec schema fork spec-driven spec-driven`, `which` pasa a `Source: project` ⇒ confirma precedencia (**C1/C2**).
- `openspec new change add-demo` → solo `dir` + `.openspec.yaml` ⇒ **C5**.
- Editar a mano `proposal.md` + `specs/<cap>/spec.md` (delta `## ADDED` + `#### Scenario` WHEN/THEN) → `openspec validate add-demo` = válido → `openspec archive add-demo -y` → el delta **se funde** en `openspec/specs/<cap>/spec.md`, el change se mueve a `changes/archive/<fecha>-add-demo/`, el spec vivo **no** se borra.
- `grep -R "REQ-" openspec/specs/` → sin resultados ⇒ **C10**.
- **PASS M0:** las 8 filas de supuestos observadas por ejecución + decisión go/no-go.

### M1 — CLI + schema built-in + `init` + `doctor`
En un repo git vacío, con el binario `mazspec` enlazado:
- `mazspec init` → `openspec/config.yaml` con `schema: mazspec-flow`; existen `openspec/specs` y `openspec/changes`; stubs en `.claude/` (**C3**).
- `openspec schema which mazspec-flow` → `Source: user`, ruta en `getGlobalDataDir()/schemas`; **no** existe `openspec/schemas/` en el repo (**C1**).
- Commit; `mazspec init` otra vez; `git status --porcelain` **vacío** (idempotente, **C7**).
- `mazspec doctor` → todos los chequeos en verde, exit 0 (**C4**).
- **PASS M1:** 3 cláusulas del criterio (config, resolución user, idempotencia) + `doctor` verde.

### M2 — Provider Claude Code + Discovery
- Tras `init`: `.claude/commands/mazspec/flow.md` referencia el método (propose/apply/archive + gates + schema) y existen los `/opsx:*`.
- `mazspec discovery <slug>` → crea `docs/discovery/<slug>-discovery.md`; re-ejecutar **no** lo pisa.
- Rellenar el discovery a mano y comprobar que es entrada válida del `propose`.
- **PASS M2:** stubs que referencian el flujo + discovery generado, no destructivo y relleno.

### M3 — Flujo e2e `propose → apply → archive` (Definition of Done)
En un repo piloto, rama nueva:
- `mazspec propose <slug>` → andamia el change y guía `/opsx:propose`; el agente genera `proposal.md` + spec delta + `design.md` + `tasks.md`; `openspec validate` OK; `status` = 4/4 (**cláusula 1**, **C5**).
- 👤 **Gate 3**: revisar proposal + spec delta (registrar `Scope approved: Yes`).
- `mazspec apply <slug>` → guía `/opsx:apply`; el agente implementa código + tests y marca `tasks.md`; los tests del repo pasan (**cláusula 2**).
- 👤 **Gate K**: validar implementación (tests verdes; `Implementation validated: Yes`).
- `mazspec archive <slug>` → gate (`validate` + gate K) → funde el delta en `openspec/specs/<cap>/spec.md`; mueve el change a `changes/archive/`; spec vivo intacto; `openspec/schemas/` no existe (**cláusula 3**, **C6**).
- El diff de la rama contiene **(a)** código+tests, **(b)** spec vivo actualizado, **(c)** change archivado (**cláusula 4**).
- **PASS M3 (= DoD):** las 4 cláusulas con evidencia.

### M4 — `validate`/`status` + endurecer + pilotos
- `mazspec validate <c>` propaga el código de salida (rojo bloquea).
- `mazspec status [c]` muestra artefactos + progreso de tareas + estado del gate K; sin arg lista changes.
- **Modos de fallo (§28), provocarlos:** (b1) delta malformado → `validate` rojo → `archive` **bloquea**; (b2) `tasks.md` parcial / gate K sin aprobar → `archive` **bloquea**; reejecutar `apply` **no** rehace las tareas `[x]`.
- **Pilotos:** ≥2 features e2e (repetir M3), al menos una brownfield.
- **PASS M4:** comandos de apoyo OK + los dos modos de fallo bloquean + pilotos e2e + fricciones anotadas.

---

## 3. Manual de verificación para la PERSONA (tras crear el MVP)

Pasos reproducibles para validar el MVP end-to-end. Cada paso trae el comando y el **resultado
esperado**. (Rutas de ejemplo; adáptalas a tu entorno.)

### 3.0 Prerequisitos
```bash
node --version          # ≥ 20 (probado con v24)
npm --version
git --version
npm install -g @fission-ai/openspec@latest
openspec --version      # debe caer en el rango soportado (>=1.5.0 <2.0.0)
```
**Esperado:** las tres herramientas responden; `openspec` en rango.

### 3.1 Construir y enlazar `mazspec`
```bash
cd <repo-mazspec>/mazspec
npm install
npm run build           # tsc -b, sin errores
cd packages/cli && npm link
mazspec --version       # 0.1.0
mazspec --help          # lista: init, doctor, discovery, propose, apply, archive, validate, status
```
**Esperado:** build limpio; binario `mazspec` disponible; `--help` muestra los 8 comandos.

### 3.2 `init` en un repo de prueba
```bash
mkdir /tmp/repo-mvp && cd /tmp/repo-mvp && git init
mazspec init
cat openspec/config.yaml            # -> schema: mazspec-flow
ls -R openspec/                     # -> specs/ y changes/ existen
ls .claude/commands/                # -> opsx/ (openspec) y mazspec/flow.md (provider)
```
**Esperado:** `config.yaml` con `schema: mazspec-flow`; carpetas creadas; stubs presentes.

### 3.3 Resolución del schema a nivel usuario (no en el repo)
```bash
openspec schema which mazspec-flow  # -> Source: user  (ruta en %LOCALAPPDATA%/openspec/schemas o ~/.local/share/openspec)
ls openspec/schemas 2>/dev/null || echo "NO existe openspec/schemas (correcto)"
```
**Esperado:** `Source: user`; **no** hay `openspec/schemas/` en el repo.

### 3.4 `doctor` (smoke test) e idempotencia
```bash
mazspec doctor                      # todos los chequeos en verde, exit 0
git add -A && git commit -m base
mazspec init                        # segunda vez
git status --porcelain              # salida vacía
```
**Esperado:** `doctor` verde; segundo `init` no cambia nada (idempotente).

### 3.5 Discovery
```bash
mazspec discovery mi-feature
cat docs/discovery/mi-feature-discovery.md   # plantilla con las secciones del §22
mazspec discovery mi-feature                 # segunda vez: avisa y NO sobreescribe
```
**Esperado:** documento creado; no se pisa al repetir.

### 3.6 Recorrido e2e con los 2 gates 👤
```bash
git checkout -b feature/mi-feature
mazspec propose mi-feature          # andamia + guía /opsx:propose
#  → en Claude Code: /opsx:propose "mi-feature"  (genera proposal + spec delta + design + tasks)
openspec validate mi-feature        # válido
mazspec status mi-feature           # 4/4 artefactos
#  👤 GATE 3: revisar proposal + spec delta; poner "Scope approved: Yes" en proposal.md

mazspec apply mi-feature            # guía /opsx:apply
#  → en Claude Code: /opsx:apply  (implementa código + tests, marca tasks.md)
<comando-de-tests-del-repo>         # p. ej. npm test / dotnet test → verde
#  👤 GATE K: poner "Implementation validated: Yes" en tasks.md (con todas las tareas [x])

mazspec archive mi-feature          # gate (validate + gate K) → funde el delta
diff <(git show HEAD:openspec/specs/<cap>/spec.md 2>/dev/null) openspec/specs/<cap>/spec.md
ls openspec/changes/archive/        # -> <fecha>-mi-feature
```
**Esperado:** `archive` confirma `validate` + gate K, funde el delta en el spec vivo y mueve el
change a `archive/`. El spec vivo sigue existiendo.

### 3.7 Contenido del PR
```bash
git add -A && git commit -m "feat: mi-feature"
git diff --stat main   # o la rama base
```
**Esperado:** el diff incluye **(a)** código + tests, **(b)** `openspec/specs/<cap>/spec.md`
actualizado, **(c)** el change bajo `openspec/changes/archive/`.

### 3.8 Comprobaciones de fallo (deben BLOQUEAR)
```bash
# (b1) validate rojo bloquea:
#   estropear a propósito el spec delta de un change nuevo (p. ej. escenario con 3 '#')
mazspec validate <change>           # -> rojo, exit != 0
mazspec archive <change>            # -> se niega a archivar (no avanza)

# (b2) gate K pendiente bloquea:
#   dejar tasks.md con tareas sin marcar o sin "Implementation validated: Yes"
mazspec archive <change>            # -> "Gate HITL no superado", exit != 0
```
**Esperado:** ambos escenarios **impiden** el `archive`.

### 3.9 Criterio de "MVP OK"
El MVP está verificado si: 3.1–3.5 en verde, el e2e 3.6–3.7 produce un PR con las 3 clases de
contenido, y 3.8 bloquea en los dos casos. Anota cualquier fricción para priorizar el post-MVP
(Extensiones → Skills → MCP DevOps + `REQ-`/trazabilidad + gobierno). Estado y siguiente paso (P3)
se registran en el cuadro del **§46 de FLUJO**.
