# MazSpec — Implementación y evidencia del MVP

**Versión:** 0.1 (esqueleto) · **Documento vivo** · Deriva de
[`MAZSPEC_MVP.md`](./MAZSPEC_MVP.md) (milestones M0–M4) y
[`MAZSPEC_ARCHITECTURE_FLUJO.md`](./MAZSPEC_ARCHITECTURE_FLUJO.md).

> **Para qué es este documento.** Es la **fuente única de "qué funciona de verdad hoy"** del
> MVP. Según se implementa cada milestone, aquí se adjunta la **evidencia reproducible** que
> prueba que su criterio de aceptación se cumple, y se marca PASS/FAIL.
>
> **Regla de oro:** nada se marca ✅ sin evidencia adjunta y **reproducible por un tercero**
> siguiendo los comandos escritos. "Está hecho" sin evidencia = sigue 🚧.

**Cómo se usa:** al empezar un milestone, su fila del dashboard pasa a 🚧; al cerrarlo, se
pega la evidencia, se pone veredicto y pasa a ✅. El dashboard y el resumen ejecutivo se
actualizan en cada cierre. Leyenda: ⬜ pendiente · 🚧 en curso · ✅ probado.

---

## 0. Dashboard de estado (resumen)

| Milestone | Objetivo (resumen) | Estado | Fecha | Evidencia |
|---|---|---|---|---|
| **M0** | Spike de verificación de OpenSpec (de-risk) | ⬜ | — | [§4](#4-verificación-de-supuestos-openspec-spike-m0) |
| **M1** | Esqueleto CLI + schema built-in + `init` | ⬜ | — | [§3.M1](#m1--esqueleto-cli--schema-built-in--init) |
| **M2** | Provider Claude Code + Discovery manual | ⬜ | — | [§3.M2](#m2--provider-claude-code--discovery-manual) |
| **M3** | Flujo e2e `propose → apply → archive` (**DoD del MVP**) | ⬜ | — | [§3.M3](#m3--flujo-e2e-propose--apply--archive) |
| **M4** | Validación mínima + endurecer + piloto | ⬜ | — | [§3.M4](#m4--validación-mínima--endurecer--piloto) |

**Estado global del MVP:** ⬜ No iniciado · **Go/no-go siguiente capa:** pendiente (ver [§7](#7-resumen-ejecutivo-final)).

---

## 1. Entorno de referencia (para reproducibilidad)

Rellenar al iniciar la implementación — la evidencia solo es reproducible si el entorno es conocido.

| Elemento | Valor |
|---|---|
| SO | _(p. ej. Windows 11)_ |
| Node / npm | _(versiones)_ |
| `openspec` (versión **pinneada**) | _(x.y.z)_ |
| `mazspec` (versión) | _(x.y.z)_ |
| Agente/Provider | Claude Code _(versión)_ |
| Repo piloto | _(nombre / stack / greenfield-brownfield)_ |

---

## 2. Convención de evidencia

Cada milestone adjunta **al menos una** de estas pruebas, siempre con el comando que la produce:

- **Salida de comando** — pegar el comando y su salida real en un bloque ```` ``` ````.
- **`mazspec doctor`** — resultado del smoke test de la superficie OpenSpec.
- **Estado de ficheros** — árbol de `openspec/` relevante antes/después.
- **Link de PR / commit** — para lo que llega a la rama.
- **Captura** — solo si la salida de texto no basta.

---

## 3. Milestones

### M0 — Spike de verificación de OpenSpec
_Ver detalle de la ejecución en [§4](#4-verificación-de-supuestos-openspec-spike-m0)._

- **Qué se implementó:** _(nada de MazSpec; es exploración de `openspec` a mano)_
- **Cómo se probó:** _(comandos `openspec` ejecutados — ver §4)_
- **Evidencia:** _(→ §4, tabla del §5 verificada por ejecución)_
- **Criterio de aceptación (literal de `MAZSPEC_MVP.md` M0):**
  > cada fila del §5 marcada ✅/⚠️/❌ **por observación real**; decisión **go / no-go** y ajustes documentados en el §5.
  - **Resultado:** ⬜ _PENDIENTE_
- **Desviaciones y decisiones:** _(—)_

### M1 — Esqueleto CLI + schema built-in + `init`
- **Qué se implementó:** _(paquetes: `cli`, `core`, `openspec`, `schemas` — ficheros tocados)_
- **Cómo se probó:** _(comandos: `mazspec init`, `openspec schema which`, re-run de `init`, `mazspec doctor`)_
- **Evidencia:** _(pegar salidas + árbol de `openspec/`)_
- **Criterio de aceptación (literal M1):**
  > en un repo vacío, `mazspec init` crea `openspec/` con `config.yaml → schema: mazspec-flow`; `openspec schema which` resuelve al built-in del paquete (no a `openspec/schemas/`); re-ejecutar `init` no pisa ficheros.
  - **Resultado:** ⬜ _PENDIENTE_
- **Desviaciones y decisiones:** _(—)_

#### M1 · Runbook de verificación (cuando `mazspec init` exista)

Correr en un repo **vacío de usar y tirar**. El criterio de M1 tiene **3 cláusulas** + el
`doctor`; cada bloque prueba una. ⚠️ *confirmar* = depende de cómo se empaquete `mazspec` (se
fija durante la implementación de M1).

**A. Disponer del binario `mazspec`**
```bash
# desde el repo de mazspec (⚠️ confirmar mecanismo: build + link vs install global)
npm run build && npm link          # o: npm install -g .
mazspec --version                  # anotar en §1
mazspec --help                     # confirmar comandos del MVP: init, doctor, propose, apply, archive, validate, status, discovery
```

**B. `init` crea `openspec/` con `config.yaml → schema: mazspec-flow`**  *(cláusula 1)*
```bash
mkdir repo-m1 && cd repo-m1 && git init
mazspec init
cat openspec/config.yaml           # esperado: 'schema: mazspec-flow'
ls -R openspec/                    # esperado: specs/ y changes/ creados
ls -a .claude/                     # esperado: stubs del Provider Claude Code
```
> Observar: `config.yaml` con `schema: mazspec-flow`; `openspec/{specs,changes}` presentes;
> stubs `.claude/` que apuntan al método. → cláusula 1 del criterio + inicio de M2.

**C. El schema resuelve al built-in, NO a `openspec/schemas/`**  *(cláusula 2, la de ADR-019)*
```bash
openspec schema which              # esperado: resuelve a mazspec-flow built-in (ruta dentro del paquete)
ls openspec/schemas/ 2>/dev/null   # esperado: NO existe mazspec-flow aquí (no se copió al repo)
```
> Observar: la ruta del schema apunta al paquete `mazspec` (built-in), no a `openspec/schemas/`.
> Si aparece copiado en el repo → **falla ADR-019**, revisar cómo se distribuye. → cláusula 2.

**D. `init` es idempotente (no pisa ficheros)**  *(cláusula 3)*
```bash
git add -A && git commit -m "base tras init"
mazspec init                       # segunda ejecución
git status --porcelain             # esperado: SIN cambios (salida vacía)
```
> Observar: `git status` limpio tras el segundo `init`. Cualquier fichero modificado/borrado →
> no es idempotente. → cláusula 3.

**E. Smoke test**
```bash
mazspec doctor                     # esperado: verde; valida superficie OpenSpec + schema resuelto + carpetas
```
> Observar: `doctor` en verde reproduce (automatizado) lo confirmado a mano en M0 (§4). → base de
> confianza para M2/M3.

**Qué convierte M1 en ✅:** las 3 cláusulas del criterio tienen evidencia pegada (config con
`schema: mazspec-flow`; `schema which` = built-in y no en repo; segundo `init` con `git status`
limpio) **y** `mazspec doctor` en verde. Pegar salidas en la sección M1 de arriba.

### M2 — Provider Claude Code + Discovery manual
- **Qué se implementó:** _(paquete `providers/claude-code`; plantilla `discovery.md`; comando `mazspec discovery`)_
- **Cómo se probó:** _(tras `init`, inspeccionar `.claude/`; rellenar un `discovery.md`)_
- **Evidencia:** _(contenido de stubs `.claude/`; `discovery.md` de ejemplo)_
- **Criterio de aceptación (literal M2):**
  > tras `init`, Claude Code ve las instrucciones del flujo; un `discovery.md` rellenado a mano queda como entrada del siguiente paso.
  - **Resultado:** ⬜ _PENDIENTE_
- **Desviaciones y decisiones:** _(—)_

#### M2 · Runbook de verificación (cuando el Provider Claude Code y `discovery` existan)

Parte sobre el `repo-m1` ya inicializado (M1 en ✅). El criterio tiene **2 cláusulas**: (1)
Claude Code ve las instrucciones del flujo; (2) un `discovery.md` rellenado a mano sirve de
entrada al siguiente paso. Aquí hay verificación **semi-manual** (lanzar el agente y observar):
la evidencia es contenido de ficheros **+** un fragmento de sesión/captura.

**A. Inspeccionar lo que dejó `init` para Claude Code**  *(objetivo, sin lanzar el agente)*
```bash
ls -R .claude/                     # árbol de stubs (⚠️ confirmar si vienen de openspec update o del Provider MazSpec)
cat .claude/**/*.md 2>/dev/null    # ¿el stub apunta al método del flujo (propose/apply/archive) y a las skills?
```
> Observar: los stubs **referencian el flujo** (no son genéricos): mencionan los workflows y el
> método SDD. → base de la cláusula 1.

**B. Cláusula 1 — Claude Code realmente ve el flujo**  *(semi-manual)*
```bash
claude            # abrir Claude Code en la raíz del repo-m1
```
> Dentro de la sesión, comprobar que **surgen los comandos/skills del flujo** (p. ej. los
> slash-commands `propose/explore/apply/sync/archive`, o que al preguntar "¿cómo propongo un
> cambio?" responde con el método, no genéricamente). **Evidencia:** pegar el listado de
> slash-commands disponibles o un fragmento de la respuesta. → cláusula 1.

**C. `mazspec discovery` genera la plantilla**
```bash
mazspec discovery mfa              # ⚠️ confirmar sintaxis del argumento (iniciativa/slug)
cat docs/discovery/mfa-discovery.md
```
> Observar: se crea `docs/discovery/<iniciativa>-discovery.md` con los apartados del §22
> (contexto, fuentes revisadas, tipo de proyecto, épica/PBIs candidatas, riesgos/supuestos).

**D. Cláusula 2 — un `discovery.md` rellenado sirve de entrada**
```bash
# rellenar a mano docs/discovery/mfa-discovery.md con un AF de ejemplo (objetivo, actores, criterios)
```
> Comprobar que el documento queda **bien formado y localizable** como entrada del siguiente
> paso (en modo manual del MVP, el agente lo lee como contexto en `propose`, que se prueba en
> M3). **Evidencia:** el `discovery.md` relleno + confirmar que `mazspec propose` lo toma como
> contexto (aunque el ciclo completo sea M3). → cláusula 2.

**Qué convierte M2 en ✅:** (1) evidencia de que Claude Code surface el flujo (stubs que lo
referencian + fragmento de sesión) y (2) un `discovery.md` generado por `mazspec discovery`,
rellenado a mano y aceptado como entrada. Pegar ambas en la sección M2 de arriba.

> **Ojo con el alcance:** M2 **no** ejecuta `propose/apply/archive` (eso es M3). Aquí solo se
> prueba que el agente *conoce* el flujo y que Discovery produce una entrada válida.

### M3 — Flujo e2e `propose → apply → archive`
**Este es el corazón del MVP: su criterio ES la _Definition of Done_.**
- **Qué se implementó:** _(comandos `mazspec propose/apply/archive` que conducen los workflows de OpenSpec; gates HITL 3 y K del §31)_
- **Cómo se probó:** _(recorrido completo — ver también §5 e2e)_
- **Evidencia:** _(proposal/spec delta/design/tasks generados; diff del spec vivo tras archive; link del PR)_
- **Criterio de aceptación (literal M3 / DoD):**
  > en el **repo piloto**, partiendo de una necesidad pequeña, se genera `proposal.md` + spec delta + `design.md` + `tasks.md`; tras 👤 se implementa con Claude Code; tras 👤 se `archive` en la rama (delta fundido en `openspec/specs/<cap>/spec.md`, change movido a `changes/archive/`); el PR contiene **código + spec vivo actualizado + change archivado**.
  - **Resultado:** ⬜ _PENDIENTE_
- **Desviaciones y decisiones:** _(—)_

#### M3 · Runbook de verificación (el e2e — Definition of Done del MVP)

Se ejecuta en el **repo piloto real** (no el de usar y tirar), partiendo de una **necesidad
pequeña**. El criterio tiene **4 cláusulas**; cada bloque prueba una y **rellena en paralelo la
tabla del [§5](#5-prueba-e2e-completa)**. Recordatorio: MVP = **un change a la vez** (sin
concurrencia C3/C4) y **modo manual** (sin AB#/DevOps).

**A. Preparar el cambio**
```bash
cd <repo-piloto>
git checkout develop && git pull
git checkout -b feature/mfa        # rama del change (git es requisito, I3)
# el docs/discovery/mfa-discovery.md de M2 sirve de contexto
```

**B. Cláusula 1 — `propose` genera los 4 artefactos**
```bash
mazspec propose add-mfa            # ⚠️ confirmar: conduce /opsx:propose vía Claude Code
ls -R openspec/changes/add-mfa/    # esperado: proposal.md, design.md, tasks.md, specs/<cap>/spec.md (delta)
sed -n '1,40p' openspec/changes/add-mfa/specs/*/spec.md   # delta con ADDED/MODIFIED + SHALL/WHEN…THEN
```
> Observar: existen los 4 artefactos y el delta usa el formato de requisitos. → cláusula 1 + §5 paso 4.

**C. Gate HITL 3 — revisar proposal + spec delta (👤)**
> Revisión humana de la interpretación de la necesidad. Parar de iterar cuando las preguntas
> restantes sean técnicas (van a `design.md`), §24. **Evidencia:** nota de aprobación (quién/cuándo).
> → §5 paso 5.

**D. Cláusula 2 — `apply` implementa con Claude Code y marca tareas**
```bash
mazspec apply add-mfa              # ⚠️ confirmar: conduce /opsx:apply vía Claude Code
git status                         # esperado: código/tests creados o modificados
grep -c "\[x\]" openspec/changes/add-mfa/tasks.md   # esperado: tareas marcadas conforme se completan
<comando-de-tests-del-repo>        # p. ej. dotnet test / npm test — deben pasar
```
> Observar: código + tests + `tasks.md` con casillas marcadas. → cláusula 2 + §5 paso 6.

**E. Gate HITL K — validar implementación (👤)**
> Ejecutar tests y pruebas locales; el humano valida. Un `validate`/tests en rojo **no** avanza
> (§28 modos de fallo). **Evidencia:** salida de tests en verde + nota de validación. → §5 paso 7.

**F. Cláusula 3 — `archive` en la rama funde el delta**
```bash
# capturar el spec vivo ANTES
cp openspec/specs/<cap>/spec.md /tmp/spec-antes.md 2>/dev/null || true
mazspec archive add-mfa            # ⚠️ confirmar flag no interactivo (--yes) y wrapping de openspec archive
diff /tmp/spec-antes.md openspec/specs/<cap>/spec.md   # esperado: el requisito del delta aparece fundido
ls openspec/changes/archive/       # esperado: add-mfa movido con prefijo de fecha
test -f openspec/specs/<cap>/spec.md && echo "spec vivo NO borrado"   # esperado: sigue existiendo
```
> Observar: delta fundido en el spec vivo; change movido a `archive/`; spec vivo intacto. → cláusula
> 3 + §5 paso 8.

**G. Cláusula 4 — el PR contiene código + spec vivo + change archivado**
```bash
git add -A && git commit -m "feat: add-mfa"    # (MVP manual: sin AB#, no hay PBI)
git push -u origin feature/mfa
# abrir PR feature/mfa → develop
```
> Observar en el diff del PR: **(a)** código + tests, **(b)** `openspec/specs/<cap>/spec.md`
> actualizado, **(c)** el change bajo `openspec/changes/archive/`. **Evidencia:** link del PR.
> → cláusula 4 + §5 pasos 9-10.

**Qué convierte M3 en ✅ (= MVP funciona e2e):** las 4 cláusulas con evidencia + la tabla del §5
completa en verde + el schema **nunca** copiado al repo (comprobación §5 paso 10). Este es el
milestone que demuestra que **OpenSpec funciona debajo** de principio a fin.

> **Desviación esperada del flujo completo (documentar, no es fallo):** en modo manual del MVP no
> hay `AB#`/PBI ni estimación ni Test Plans; los commits no referencian PBI. Eso llega con la capa
> DevOps (post-MVP), no con M3.

### M4 — Validación mínima + endurecer + piloto
- **Qué se implementó:** _(`mazspec validate` passthrough; `mazspec status`; manejo de `apply` parcial y `validate` rojo, §28)_
- **Cómo se probó:** _(2-3 pilotos reales, uno brownfield)_
- **Evidencia:** _(links de PR de los pilotos; salida de `validate`/`status`)_
- **Criterio de aceptación (literal M4):**
  > 2-3 features piloto reales (§48), una de ellas brownfield, completadas e2e; lista de fricciones para priorizar la siguiente capa.
  - **Resultado:** ⬜ _PENDIENTE_
- **Desviaciones y decisiones:** _(—)_

#### M4 · Runbook de verificación (endurecer + pilotos)

Cierra el MVP: que no sea una demo frágil. El criterio tiene **2 partes**: (1) 2-3 pilotos
reales e2e, uno brownfield; (2) lista de fricciones para priorizar la siguiente capa. Antes,
se prueban los comandos de apoyo y los modos de fallo del §28.

**A. Comandos de validación y estado**
```bash
mazspec validate add-mfa           # passthrough a 'openspec validate'; esperado: estructura OK
mazspec status                     # esperado: estado del change (artefactos, tareas)
```
> Observar: `validate` detecta un delta malformado (probar rompiendo el spec a propósito y viendo
> que falla) y `status` refleja el progreso real. → comandos de apoyo del MVP.

**B. Modos de fallo (§28) — provocarlos, no esperarlos**
```bash
# (b1) validate en rojo bloquea avanzar
#   romper a propósito el spec delta → mazspec validate → debe fallar → no se debe poder archive
# (b2) apply parcial se retoma
#   interrumpir un apply a media tarea → reejecutar → debe continuar desde la primera tarea no marcada,
#   sin rehacer las [x] ya hechas
```
> Observar: rojo **bloquea**; el reintento de `apply` **no** duplica trabajo. **Evidencia:** salida
> de los dos escenarios. → robustez.

**C. Pilotos reales (repetir el e2e de M3)**  *(parte 1 del criterio)*

Ejecutar el runbook de **M3** completo sobre 2-3 features reales, **al menos una brownfield**
(§48). Trackear aquí:

| Piloto | Tipo | Feature | e2e completo | PR | Notas |
|---|---|---|---|---|---|
| P1 | greenfield/brownfield | _(—)_ | ⬜ | _(link)_ | _(—)_ |
| P2 | **brownfield** | _(—)_ | ⬜ | _(link)_ | _(—)_ |
| P3 | _(opcional)_ | _(—)_ | ⬜ | _(link)_ | _(—)_ |

> Regla: cada piloto es ✅ solo si pasó las 4 cláusulas de M3 con evidencia (su PR).

**D. Fricciones y siguiente capa**  *(parte 2 del criterio)*
> Anotar en [§6](#6-fricciones-deuda-y-siguiente-capa) lo que costó (Discovery pesado en repos
> maduros, sintaxis confusa, pasos manuales que duelen…) y priorizar el post-MVP (§46:
> Extensiones → Skills → MCP DevOps + `REQ-`/trazabilidad + gates).

**Qué convierte M4 en ✅ (= MVP cerrado):** `validate`/`status` funcionan; los dos modos de fallo
se comportan como el §28; 2-3 pilotos e2e con PR (uno brownfield); §6 con fricciones y §7 con el
**go/no-go a la siguiente capa** escrito. Actualizar el dashboard (§0) y el resumen ejecutivo (§7).

---

## 4. Verificación de supuestos OpenSpec (spike M0)

Objetivo: pasar la tabla del §5 de `MAZSPEC_ARCHITECTURE_FLUJO.md` de "verificado por **docs**"
a "verificado por **ejecución**". Pegar el comando y lo observado en cada fila.

| Supuesto (§5) | Esperado | Observado (real) | Veredicto | Evidencia/comando |
|---|---|---|---|---|
| Dos carpetas `specs/` vivo + `changes/<slug>/` | ✅ | _(—)_ | ⬜ | _(—)_ |
| Delta ADDED/MODIFIED/REMOVED + fusión en `archive` | ✅ | _(—)_ | ⬜ | `openspec archive …` |
| `openspec/config.yaml` nativo (`schema:` + `references:`) | ✅ | _(—)_ | ⬜ | _(—)_ |
| Custom Schemas + estructura `schemas/<name>/schema.yaml` + `templates/` | ✅ | _(—)_ | ⬜ | `openspec schema which` |
| Profile con workflows `propose/explore/apply/sync/archive` | ✅ | _(—)_ | ⬜ | `openspec config profile` |
| Schema built-in gana sin copiarse al repo (y project-local lo sobreescribe) | ⚠️ | _(—)_ | ⬜ | `openspec schema which` |
| `project.md` / `AGENTS.md` generados/gestionados | ⚠️ | _(—)_ | ⬜ | inspeccionar tras `init` |
| `REQ-` **no** nativo (archive solo funde texto) | ❌ nativo | _(—)_ | ⬜ | _(—)_ |

**Decisión go / no-go:** ⬜ _PENDIENTE_ · **Ajustes al §5 de la arquitectura:** _(—)_

### 4.1 Runbook ejecutable del spike M0

Correr en un **directorio de usar y tirar** (no el repo real). Cada paso trae el comando, **qué
observar** y a qué fila del §4/§5 alimenta. Donde ponga ⚠️ *confirmar*, la sintaxis exacta es
justo lo que el spike debe verificar (por eso es un spike). Pegar la salida real en las tablas
de arriba.

**A. Preparación**
```bash
npm install -g @fission-ai/openspec@latest
openspec --version          # anotar versión en §1 (pinnear luego en config)
openspec --help             # confirmar comandos disponibles
```
> Observar: lista de comandos reales. Alimenta la fila "superficie CLII" y el `doctor` de M1.

**B. Init y estructura de carpetas**
```bash
mkdir spike-openspec && cd spike-openspec
git init                    # archive/PR asumen git (I3 de la arquitectura)
openspec init
```
> Observar: ¿crea `openspec/specs/`, `openspec/changes/`, `openspec/config.yaml`? ¿genera algo
> en `.claude/` / `AGENTS.md`? → filas "dos carpetas", "config.yaml nativo", "project.md/AGENTS.md".

**C. Schemas y precedencia (clave para la decisión ADR-019)**
```bash
openspec schemas            # ¿qué schemas built-in trae?
openspec schema which       # ¿a qué resuelve el schema activo? ¿built-in del paquete?
cat openspec/config.yaml    # ¿aparece 'schema:' y 'references:'?
```
> Observar: que el schema activo resuelve a un **built-in del paquete** sin ficheros en
> `openspec/schemas/`. Luego probar la sobreescritura:
```bash
openspec schema init prueba-local   # crea openspec/schemas/prueba-local/
openspec schema which               # ¿un project-local gana al built-in?
```
> → fila "schema built-in gana sin copiarse / project-local lo sobreescribe" (⚠️ este resultado
> valida o mata la premisa de "forzar siempre": si el project-local gana, el *flow enforcement*
> de MazSpec es obligatorio, no opcional).

**D. Profile y workflows**
```bash
openspec config list        # ver profile y workflows activos por defecto
openspec config profile      # (interactivo) ¿ofrece propose/explore/apply/sync/archive?
```
> Observar: que existen los workflows con esos nombres y cómo se activan. → fila "profile con
> workflows".

**E. Ciclo de un change (el núcleo del spike)**
```bash
openspec new change add-demo   # ⚠️ confirmar sintaxis; alternativa real: slash-command /opsx:propose add-demo
openspec list                  # ver el change creado
# editar a mano el delta: openspec/changes/add-demo/specs/<cap>/spec.md
#   añadir un requisito bajo '## ADDED Requirements'
openspec validate add-demo     # ¿valida estructura del delta?
openspec show add-demo         # inspeccionar el change
openspec archive add-demo      # ⚠️ confirmar flag --yes para modo no interactivo
```
> Observar tras `archive`:
> - ¿el delta se **funde** en `openspec/specs/<cap>/spec.md`? (diff antes/después)
> - ¿el change se **mueve** a `openspec/changes/archive/…` con prefijo de fecha?
> - ¿el spec vivo **NO** se borra?
> → filas "delta + fusión en archive" y confirma el corazón del modelo de datos.

**F. Comprobación de `REQ-` (confirmar ausencia)**
```bash
grep -R "REQ-" openspec/specs/   # esperado: sin resultados
```
> Observar: OpenSpec no inyecta IDs de requisito; `archive` solo funde texto. → fila "`REQ-` no
> nativo" (confirma que esa lógica la pone MazSpec, C3/C4).

**G. Cierre del spike**
- Rellenar la tabla del §4 con lo observado (✅/⚠️/❌ + comando en "Evidencia").
- Escribir la **decisión go / no-go** y cualquier **ajuste al §5** de la arquitectura.
- Anotar sorpresas en [§6](#6-fricciones-deuda-y-siguiente-capa).

**Qué convierte M0 en ✅:** las 8 filas del §4 tienen columna "Observado" rellena con evidencia
real y hay un veredicto go/no-go escrito. Si algo sale ❌ inesperado (p. ej. no hay schemas
built-in, o `archive` no funde), **parar** y decidir antes de M1.

---

## 5. Prueba e2e completa

Recorrido del `MAZSPEC_MVP.md` §5, con evidencia real de principio a fin. Se cierra al superar M3.

| # | Paso | Comando | Resultado esperado | Evidencia | Estado |
|---|---|---|---|---|---|
| 1 | Init | `mazspec init` | `openspec/` + `config.yaml` + schema=built-in | _(—)_ | ⬜ |
| 2 | Smoke test | `mazspec doctor` | superficie OpenSpec en verde | _(—)_ | ⬜ |
| 3 | Discovery | (rellenar `discovery.md`) | AF resumido como entrada | _(—)_ | ⬜ |
| 4 | Propose | `mazspec propose <slug>` | proposal + spec delta + design + tasks | _(—)_ | ⬜ |
| 5 | HITL proposal | 👤 | revisado/aprobado | _(—)_ | ⬜ |
| 6 | Apply | `mazspec apply` | código + tests + tasks marcadas | _(—)_ | ⬜ |
| 7 | HITL implementación | 👤 | validado local | _(—)_ | ⬜ |
| 8 | Archive | `mazspec archive` | delta fundido en spec vivo; change a `archive/` | _(—)_ | ⬜ |
| 9 | PR | (abrir PR) | código + spec vivo + change archivado | _(link PR)_ | ⬜ |
| 10 | Comprobación | inspeccionar repo | schema **nunca** copiado al repo | _(—)_ | ⬜ |

---

## 6. Fricciones, deuda y siguiente capa

_(Se rellena según aparecen. Prioriza el post-MVP según §46: Extensiones → Skills → MCP DevOps + `REQ-`/trazabilidad + gates.)_

- _(—)_

**Recordatorio de límite del MVP:** asume **un change a la vez**. La concurrencia (C3/C4 de la
arquitectura) y la fusión `MODIFIED`/`MODIFIED` **no** se prueban aquí; entran con la capa de
trazabilidad `REQ-`.

---

## 7. Resumen ejecutivo final

_(Se actualiza en cada cierre de milestone; versión final al completar M4.)_

- **Qué funciona probado:** _(—)_
- **Qué no / con reservas:** _(—)_
- **Supuestos de OpenSpec confirmados por ejecución:** _(→ §4)_
- **Go / no-go a la siguiente capa (Extensiones/Skills):** ⬜ _PENDIENTE_
