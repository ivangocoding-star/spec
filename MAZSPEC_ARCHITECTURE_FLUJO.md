# MazSpec — Arquitectura + Flujo SDD

**Versión:** 2.1 (Draft — arquitectura de plataforma + flujo SDD integrados)

> **Consideraciones técnicas verificadas durante la implementación del MVP (openspec 1.5.0).**
> Los supuestos sobre OpenSpec se contrastaron por ejecución y se incorporaron a este documento;
> el resumen accionable está en el apéndice [§49](#49-consideraciones-técnicas-de-implementación).
> En síntesis: **(1) ADR-019** — el schema del flujo se empaqueta en el npm `mazspec` pero se
> resuelve a **nivel *usuario*** de OpenSpec (lo sincroniza `mazspec init`), no desde el paquete
> de MazSpec ([§5](#5-relación-con-openspec), [§15](#15-schemas), [§35](#35-configuración),
> [§39](#39-distribución-del-ecosistema-y-empaquetado), [§47](#47-decisiones-arquitectónicas-adrs));
> **(2)** `openspec init` no genera `project.md`/`AGENTS.md` ni las carpetas `specs/`/`changes/`
> → los gestiona MazSpec; **(3)** `mazspec doctor` es smoke test propio (el nativo es
> insuficiente); **(4)** `propose`/`apply` "orquestan+instruyen" y `archive` aplica un gate
> determinista; **(5)** build = monorepo npm workspaces + `tsc`.

MazSpec es una plataforma corporativa construida **sobre** OpenSpec. Estandariza el
desarrollo dirigido por especificaciones (SDD) distribuyendo estándares,
conocimiento, configuración y extensiones versionadas **sin modificar el motor
oficial**, y materializa un **flujo SDD gobernado** (Discovery → Propuesta →
Diseño → Planificación → Implementación → Revisión/Archive) con puntos
human-in-the-loop (HITL), trazabilidad a Azure DevOps e integración con MCPs
internos.

> **Regla que resume el documento:**
> **OpenSpec define el proceso · MazSpec aporta conocimiento, gobierno y flujo ·
> las extensiones aportan capacidades · los Providers adaptan herramientas · los
> agentes ejecutan · el humano decide en los gates.**

Este documento combina dos fuentes:
- La **arquitectura de la plataforma** MazSpec (Core, extensiones, resolución).
- El **flujo SDD con OpenSpec (v2)**, que es la metodología operativa concreta que
  MazSpec empaqueta y fuerza (antes descrito como plugin `maz-core-sdd`).

---

## Nota de convenciones y reconciliación

Al unir ambos documentos se han tomado estas decisiones:

- **CLI única `mazspec`.** El flujo original usaba el prefijo `maz` (plugin
  `maz-core-sdd`); aquí **todo se unifica a `mazspec`**. El verbo de propuesta es
  `mazspec propose` (alineado con OpenSpec y con el flujo). El "núcleo SDD" es la
  distribución de referencia de MazSpec que fuerza el schema del flujo + skills.
- **Plataforma agnóstica + flujo concreto.** La plataforma no depende de ninguna
  herramienta. La integración con **Azure DevOps / PMO** es el *flujo corporativo
  de referencia*, implementado mediante **MCPs** (que son extensiones). Otro
  backlog organizacional se soportaría con otro MCP sin tocar el Core.
- **Configuración.** Conviven `openspec/project.md` + `openspec/AGENTS.md`
  (contexto y reglas del repo — gestionados por MazSpec; `openspec init` 1.5.0 no los emite,
  ver [§5](#5-relación-con-openspec)) y `openspec/config.yaml` (fichero **nativo de OpenSpec**;
  MazSpec reutiliza sus claves `schema:`/`references:` y añade `packs:`). Ver [§35](#35-configuración).
- **Dos fuentes de verdad de spec.** `openspec/specs/` = verdad viva por
  capacidad; `openspec/changes/` = propuestas en curso. El *delta spec* de cada
  change se funde en el spec vivo al archivar.
- Los diagramas usan bloques ` ```mermaid `. Los pasos con 👤 son gates HITL.

---

## Índice

**Parte I — Visión y fundamentos**
1. [Introducción y propósito](#1-introducción-y-propósito)
2. [Visión y objetivos](#2-visión-y-objetivos)
3. [Principios de diseño](#3-principios-de-diseño)
4. [Qué es y qué NO es MazSpec](#4-qué-es-y-qué-no-es-mazspec)
5. [Relación con OpenSpec](#5-relación-con-openspec)
6. [Casos de uso y roles](#6-casos-de-uso-y-roles)
7. [Conceptos fundamentales](#7-conceptos-fundamentales)
8. [Arquitectura general](#8-arquitectura-general)

**Parte II — Componentes de la plataforma**
9. [Modelo de extensiones](#9-modelo-de-extensiones)
10. [Registry y Cache](#10-registry-y-cache)
11. [Resolver](#11-resolver)
12. [Packs](#12-packs)
13. [Skills](#13-skills)
14. [Providers y adapters](#14-providers-y-adapters)
15. [Schemas](#15-schemas)
16. [MCPs](#16-mcps)
17. [Construcción y resolución de contexto](#17-construcción-y-resolución-de-contexto)
18. [Diseño técnico del Core](#18-diseño-técnico-del-core)

**Parte III — Flujo SDD operativo**
19. [CLI unificada `mazspec`](#19-cli-unificada-mazspec)
20. [Visión general del flujo](#20-visión-general-del-flujo)
21. [Fase 0 — Preparación del repo](#21-fase-0--preparación-del-repo)
22. [Fase 1 — Discovery](#22-fase-1--discovery)
23. [Fase 2 — Backlog funcional (PMO + DevOps)](#23-fase-2--backlog-funcional-pmo--devops)
24. [Fase 3 — Propuesta (el "qué")](#24-fase-3--propuesta-el-qué)
25. [Fase 4 — Diseño técnico (el "cómo")](#25-fase-4--diseño-técnico-el-cómo)
26. [Fase 5 — Planificación organizacional](#26-fase-5--planificación-organizacional)
27. [Fase 6 — Tareas ejecutables](#27-fase-6--tareas-ejecutables)
28. [Fase 7 — Implementación (agnóstica de herramienta)](#28-fase-7--implementación-agnóstica-de-herramienta)
29. [Fase 8 — Revisión, archive y merge](#29-fase-8--revisión-archive-y-merge)

**Parte IV — Gobierno, calidad y trazabilidad**
30. [Validación y Quality Gates](#30-validación-y-quality-gates)
31. [Puntos human-in-the-loop críticos](#31-puntos-human-in-the-loop-críticos)
32. [Metadatos, auditoría y trazabilidad](#32-metadatos-auditoría-y-trazabilidad)
33. [Pasos transversales y de apoyo](#33-pasos-transversales-y-de-apoyo)
34. [Ejemplo end-to-end](#34-ejemplo-end-to-end)

**Parte V — Operación corporativa**
35. [Configuración](#35-configuración)
36. [Instalación y ciclo de vida](#36-instalación-y-ciclo-de-vida)
37. [Gobierno corporativo](#37-gobierno-corporativo)
38. [Seguridad y modelo de confianza](#38-seguridad-y-modelo-de-confianza)
39. [Distribución del ecosistema y empaquetado](#39-distribución-del-ecosistema-y-empaquetado)

**Parte VI — Metodología de equipo y evolución**
40. [Metodología de uso en equipo](#40-metodología-de-uso-en-equipo)
41. [Decisiones caso por caso](#41-decisiones-caso-por-caso)
42. [Qué queda fuera de SDD](#42-qué-queda-fuera-de-sdd)
43. [Reglas para el agente](#43-reglas-para-el-agente)
44. [Mapa de artefactos](#44-mapa-de-artefactos)
45. [Migración desde spec-kit (v1 → v2)](#45-migración-desde-spec-kit-v1--v2)
46. [Roadmap](#46-roadmap)
47. [Decisiones arquitectónicas (ADRs)](#47-decisiones-arquitectónicas-adrs)
48. [Notas de adopción](#48-notas-de-adopción)
49. [Consideraciones técnicas de implementación](#49-consideraciones-técnicas-de-implementación)

---

# Parte I — Visión y fundamentos

## 1. Introducción y propósito

Este documento describe la arquitectura funcional de **MazSpec** y el **flujo SDD**
que empaqueta, y sirve como referencia para su diseño, implementación y evolución.

MazSpec **no sustituye OpenSpec**. Proporciona (a) una **capa corporativa** que
distribuye estándares, conocimiento, configuración y extensiones sin tocar el
motor oficial, y (b) un **flujo SDD gobernado** de extremo a extremo, desde el
análisis del contexto (Discovery) hasta el archivado del cambio, con gates
human-in-the-loop y trazabilidad a la gestión organizacional (Azure DevOps).

OpenSpec sigue siendo responsable del workflow SDD (`explore` → `propose` →
`apply` → `archive`) y del modelo de dos carpetas (`specs/` vivo, `changes/`
propuestas). MazSpec prepara el entorno, aporta el conocimiento y orquesta el
proceso alrededor.

---

## 2. Visión y objetivos

**Visión.** MazSpec debe convertirse en la plataforma corporativa que usan los
equipos para trabajar con OpenSpec. El desarrollador no debería preocuparse por
instalar/configurar OpenSpec, mantener estándares, conocer la estructura interna
ni localizar documentación: describe el cambio que desea y sigue el flujo estándar.

**Objetivos.**

- **Mantener OpenSpec como motor.** MazSpec nunca implementa un motor alternativo
  ni hace fork salvo necesidad extrema.
- **Distribución corporativa.** Distribuir configuración, Schemas, Packs, Skills,
  instrucciones, plantillas y Providers comunes a todos los proyectos.
- **Reutilización.** El conocimiento no se duplica; se distribuye como Packs/Skills
  versionados. Los proyectos solo declaran qué necesitan.
- **Flujo gobernado y trazable.** Un ciclo SDD con Discovery, HITL, validación,
  estimación y trazabilidad bidireccional repo ↔ Azure DevOps.
- **Compatibilidad.** Mantenerse compatible con futuras versiones de OpenSpec.
- **Agnosticismo.** No depender de ningún proveedor de IA ni herramienta concreta;
  toda integración se implementa como extensión/Provider/MCP.

---

## 3. Principios de diseño

Principios de la **plataforma**:

- **OpenSpec First** — usar OpenSpec antes de implementar funcionalidad propia.
- **No Fork** — nunca modificar el Core de OpenSpec.
- **Plugin First** — toda funcionalidad nueva se implementa como extensión.
- **Configuration over Code** — resolver con configuración/Schemas/Templates/
  instrucciones antes que con código.
- **Version Everything** — todo versionado (Packs, Providers, Schemas, Skills,
  configuración).
- **Keep Core Small** — el Core no conoce **tecnologías** (lenguajes, frameworks,
  proveedores IA): ese conocimiento vive en extensiones. El Core **sí** contiene la
  orquestación del flujo (resolución, gates deterministas, sincronización, trazabilidad):
  esa lógica es genérica y agnóstica de stack, no "inteligencia de dominio". Ver la
  clasificación de comandos en [§18](#18-diseño-técnico-del-core).

Principios del **flujo SDD**:

- **Las especificaciones son la fuente de verdad** del comportamiento; el **código
  es la fuente de verdad ejecutable** ante discrepancias.
- **No se escribe código antes de revisar el cambio**; la implementación deriva de
  una propuesta aprobada.
- **El código lo modifica el agente**, no se edita manualmente salvo excepción
  declarada (para conservar contexto y trazabilidad).
- **Human-in-the-loop en los gates críticos**: el agente propone, el humano decide.
- **Brownfield-first**: pensado para sistemas existentes; Discovery audita antes de
  proponer.
- **Nada se inventa**: cualquier ambigüedad funcional vuelve a negocio/PMO.

---

## 4. Qué es y qué NO es MazSpec

**Qué es.** Una plataforma corporativa sobre OpenSpec que: instala/prepara
OpenSpec, distribuye configuración y conocimiento, instala y resuelve extensiones,
valida instalaciones, ofrece una CLI unificada (`mazspec`) y **orquesta el flujo
SDD** con gates HITL y trazabilidad organizacional.

MazSpec **no implementa el motor SDD** (`propose`/`apply`/`archive` son de OpenSpec) ni
escribe código (lo hace el agente), pero **sí orquesta** el flujo alrededor: prepara el
entorno, aplica gates deterministas y sincroniza con la gestión organizacional. Esa
orquestación es lógica genérica y agnóstica de stack; la clasificación exacta de qué
comando delega, orquesta o vive en extensión/MCP está en [§18](#18-diseño-técnico-del-core).

**Qué NO es.** No es un sustituto ni un fork de OpenSpec, ni un motor SDD, ni un
framework de IA, ni un proveedor de LLM, ni un sistema de prompting. No implementa
`propose`/`apply`/`archive` (son de OpenSpec) ni escribe código directamente (lo
hace el agente).

---

## 5. Relación con OpenSpec

La relación se mantiene claramente separada.

| OpenSpec es responsable de | MazSpec es responsable de |
|---|---|
| Workflow SDD: `explore`/`propose`/`apply`/`archive` | CLI corporativa unificada (`mazspec`) |
| Modelo de dos carpetas `specs/` (vivo) y `changes/` | Instalación, configuración, resolución de extensiones |
| Custom Schemas | Gestión de Packs, Skills, Providers, MCPs |
| Generación de `proposal.md`/`design.md`/`tasks.md`/spec delta | Flujo (Discovery, HITL, validación, estimación, trazabilidad) |
| Fusión del delta al spec vivo y archivado | Integración corporativa (Azure DevOps, PMO, wiki) |

**Modelo de dos carpetas.** `openspec/specs/<capability>/spec.md` es la verdad viva
por capacidad; `openspec/changes/<slug>/` son las propuestas en curso. Al
**archivar**, el *delta spec* del change se **funde** en el spec vivo (no se
archiva una colección de documentos históricos: el spec vivo se mantiene
actualizado de forma continua). El `archive` se **delega** en OpenSpec; `propose`/`apply`/
`explore`, en cambio, **no son comandos CLI de OpenSpec** sino *slash-commands de IA*
(`/opsx:*`) — MazSpec los envuelve vía los slash-commands + `openspec instructions`/
`templates`, no reimplementándolos (ver tabla de verificación abajo).

### Supuestos sobre OpenSpec — verificado por ejecución (openspec 1.5.0, 2026-07-09)

Toda la arquitectura descansa en capacidades concretas de OpenSpec. Estado real contrastado
**por ejecución** durante la implementación del MVP (resumen accionable en
[§49](#49-consideraciones-técnicas-de-implementación)):

| Capacidad asumida | Estado | Nota / fallback |
|---|---|---|
| Modelo dos carpetas `specs/<cap>/spec.md` vivo + `changes/<slug>/` (proposal/design/tasks + delta) | ✅ **Exacto** | Coincide literalmente, incluido `.openspec.yaml` por change |
| Delta `ADDED`/`MODIFIED`/`REMOVED` + fusión en `archive`; spec vivo nunca se archiva | ✅ **Exacto** | `archive` mueve el change a `changes/archive/` con prefijo de fecha |
| `openspec/config.yaml` como config **nativa** de proyecto (declara `schema:` + `references:`) | ✅ **Nativo de OpenSpec** | **No** es un fichero de MazSpec: MazSpec lo **reutiliza** y añade sus claves ahí mismo (§35), sin config paralela. Matiz: el template por defecto de `openspec init` trae `schema:` (+ `context:`/`rules:` comentados); `references:` es opcional (stores) y **no** aparece por defecto |
| Custom Schemas (estructura + plantillas + validadores) | ✅ **Sí** | `schema init/fork/validate/which`; estructura `openspec/schemas/<name>/schema.yaml` + `templates/{proposal,specs,design,tasks}.md`; precedencia **Project `openspec/schemas/` > User `~/.local/share/openspec/schemas/` > Package built-in** |
| Profile con workflows `propose`/`explore`/`apply`/`sync`/`archive` | ✅ **Sí (como workflows)** | `openspec config profile`; `openspec update` los materializa en slash-commands + instrucciones por herramienta (`.claude/`, `.cursor/`). **No** son subcomandos CLI (salvo `archive`/`validate`). Los nombres del doc eran correctos |
| Schema "global, no copiado al repo" | ✅ **Resuelto (con matiz de mecanismo)** | El schema viaja **empaquetado dentro del npm `mazspec`** (fuente de verdad, versionado, ADR-019), pero OpenSpec **no puede resolver schemas desde el paquete de MazSpec**: solo resuelve `project > user > SU PROPIO package built-in`. Por eso `mazspec init` **sincroniza** el schema al **dir de schemas *usuario*** de OpenSpec (`getGlobalDataDir()/schemas`; `%LOCALAPPDATA%/openspec/schemas` en Windows, `~/.local/share/openspec` en Unix) → resuelve como `Source: user`, fuera del repo. Un schema project-local (`openspec/schemas/`) aún lo sobreescribe → lo detecta `mazspec doctor` y lo previene el *flow enforcement* ([§15](#15-schemas)) |
| `openspec/project.md` / `AGENTS.md` generados por `init` | ⚠️ **`openspec init` NO los emite** | Verificado en 1.5.0: `openspec init --tools claude` crea solo `config.yaml` + `.claude/commands/opsx/`; **ni `project.md` ni `AGENTS.md`**. Tratar ambos como **gestionados por MazSpec** (`project.md` = añadido de MazSpec; `AGENTS.md` podría venir de un `openspec update` posterior) |
| `REQ-<cap>-NNN` (IDs de requisito) | ❌ **No nativo** | OpenSpec no tiene IDs de requisito; `archive` **solo funde texto**. La asignación/colisión ([§32](#32-metadatos-auditoría-y-trazabilidad) C3) y la fusión por `REQ-` ([§29](#29-fase-8--revisión-archive-y-merge) C4) las implementa MazSpec envolviendo `archive` |

**Implicaciones — el motor OpenSpec queda debajo con su config y schemas propios.** El flujo
de MazSpec **no reimplementa** nada: se materializa como **(a)** un `openspec config profile`
con los workflows `propose/explore/apply/sync/archive`, **(b)** un **custom schema de
OpenSpec** (`schema.yaml` + `templates/`) **empaquetado en el npm `mazspec`** y **sincronizado
por `mazspec init` al nivel *usuario* de OpenSpec** (ADR-019) para no copiarse al repo, **(c)**
seleccionado en el **`openspec/config.yaml` nativo** (`schema:`), y **(d)** el *flow
enforcement* + packs de MazSpec sobre ese mismo fichero. Lo único puramente de MazSpec encima
del motor: `REQ-`, `project.md`, la trazabilidad a DevOps/PBI y los gates. (Nota: renombrar el
schema "OPSX" — colisiona con el *profile* `opsx` de OpenSpec.)

**Pinning + smoke test.** `openspec` se fija por rango de compatibilidad en `config.yaml`
(§35) y `mazspec doctor` ejecuta un **smoke test propio**. El `openspec doctor` nativo es
**insuficiente** (solo reporta salud de "root" y "references"), así que MazSpec **no lo
envuelve**: valida por su cuenta la superficie esperada — openspec instalado + versión en
rango, resolución del schema del flujo (a nivel usuario, no a `openspec/schemas/`), estructura
de carpetas, y que ningún schema project-local lo sombree — antes de correr el flujo. Un cambio
incompatible de OpenSpec **falla en `doctor`**, no a mitad de un `apply`.

---

## 6. Casos de uso y roles

- **Arquitecto** — configura la plataforma; publica Packs, Providers, Schemas y
  Skills; valida `design.md` y coherencia con skills/`project.md`.
- **Desarrollador** — inicializa el proyecto, ejecuta el flujo por PBI, revisa y
  aprueba; no modifica la configuración corporativa.
- **PMO** — origen o validador de los requisitos funcionales (épicas/PBIs en Azure
  DevOps); resuelve dudas de negocio.
- **QA** — define y ejecuta Test Cases; valida Test Plans y suites.
- **Organización** — publica estándares comunes, versiona conocimiento, mantiene
  una única distribución corporativa y garantiza consistencia y trazabilidad.

---

## 7. Conceptos fundamentales

Glosario único de los términos del documento.

**Plataforma**

| Concepto | Definición breve |
|---|---|
| **Extension** | Unidad de distribución. Modelo interno común a Packs, Providers, Schemas y MCPs. El Core solo conoce Extensiones ([§9](#9-modelo-de-extensiones)). |
| **Pack** | Paquete de conocimiento reutilizable (reglas, instrucciones, plantillas, docs, Skills) para un contexto: .NET, DDD, seguridad… ([§12](#12-packs)). |
| **Skill** | Unidad de conocimiento especializado para un agente IA; un Pack contiene varias Skills. En el flujo pueden ser **obligatorias** ([§13](#13-skills)). |
| **Provider** | Integración con una herramienta/agente externo (Claude Code, Codex, Copilot, Cursor…). Vive en el entorno local ([§14](#14-providers-y-adapters)). |
| **Schema** | Definición de estructura/validación de los documentos OpenSpec (Custom Schemas). El flujo fuerza su schema OPSX ([§15](#15-schemas)). |
| **MCP** | Integración externa que amplía a los agentes (Azure DevOps, estimación, skills, wiki…); se distribuye como extensión ([§16](#16-mcps)). |
| **Registry / Cache / Resolver** | Catálogo de extensiones / almacén local / núcleo operativo que resuelve y prepara el contexto ([§10](#10-registry-y-cache), [§11](#11-resolver)). |
| **Context** | Información preparada por MazSpec (conocimiento + reglas + Schema + recursos) entregada a OpenSpec/al agente ([§17](#17-construcción-y-resolución-de-contexto)). |

**Flujo SDD**

| Concepto | Definición breve |
|---|---|
| **Discovery** | Fase cero de auditoría (AF, código, docs) antes de tocar DevOps; produce `discovery.md` ([§22](#22-fase-1--discovery)). |
| **spec vivo** | `openspec/specs/<capability>/spec.md`: verdad actual por capacidad; nunca se archiva mientras la capacidad exista. |
| **delta spec** | Requisitos `ADDED`/`MODIFIED`/`REMOVED` de un change; se funde en el spec vivo al archivar. |
| **change** | `openspec/changes/<slug>/`: `proposal.md` + spec delta + `design.md` + `tasks.md`. Unidad normal = una PBI. |
| **REQ-** | ID estable de requisito `REQ-<capacidad>-NNN`; asignado al archivar, nunca cambia ni se reutiliza ([§32](#32-metadatos-auditoría-y-trazabilidad)). |
| **Épica / PBI / Task** | Jerarquía en Azure DevOps. PBI = unidad organizacional y unidad normal de change. Task = reflejo de `tasks.md`. |
| **Test Plan / Test Suite** | Plan de pruebas por feature (épica) con suites por PBI + suite E2E. |
| **HITL** | *Human-in-the-loop*: gate donde el humano valida/decide. |
| **project.md / AGENTS.md** | Reglas locales y hand-off agnóstico de agente (**gestionados por MazSpec**; `openspec init` 1.5.0 no los emite, ver [§5](#5-relación-con-openspec)). |

**Modelo público vs. interno.** El desarrollador trabaja con conceptos funcionales
(Packs, Providers, Schemas, MCPs, Skills); internamente **todos** son Extensiones
con un campo `type`. El Core solo trabaja con Extensiones.

---

## 8. Arquitectura general

MazSpec se organiza en **tres capas**, y sobre ellas orquesta el **flujo SDD**:

```text
┌───────────────────────────────────────────────┐
│  Configuración de uso                          │
│  proyecto (project.md · AGENTS.md · config.yaml)│
│  usuario · políticas corporativas              │
└───────────────────────────────────────────────┘
                     ↓ declara "qué necesita"
┌───────────────────────────────────────────────┐
│  Extensiones                                   │
│  Packs · Skills · Providers · Schemas · MCPs   │
│  (conocimiento versionado, fuera del proyecto) │
└───────────────────────────────────────────────┘
                     ↓ resueltas y cargadas por
┌───────────────────────────────────────────────┐
│  Core MazSpec                                  │
│  CLI (mazspec) · Resolver · Registry · Cache · │
│  Loader · OpenSpec Adapter · Provider Adapter  │
└───────────────────────────────────────────────┘
      ↓ prepara entorno, aplica schema del flujo e invoca
   OpenSpec  →  Provider  →  Agente IA        (con gates 👤 HITL)
      ↕ MCPs: Azure DevOps · estimación · skills · wiki
```

**Componentes del Core** (detalle en [§18](#18-diseño-técnico-del-core)):

```text
CLI ──► Resolver ──► Registry ──► Cache ──► Extension Loader
                         │
                         ├──► OpenSpec Adapter ──► OpenSpec (specs/ + changes/)
                         └──► Provider Adapter ──► Agente IA
```

**Dónde vive cada cosa.** El repo versiona `openspec/` (project.md, AGENTS.md,
config.yaml, specs/ vivo, changes/) y `docs/discovery/`, `tests/`, `src/`. El
entorno del usuario (`~/.mazspec/`) tiene cache, providers, config y logs. La
gestión organizacional (épicas, PBIs, Tasks, Test Plans, estimaciones) vive en
Azure DevOps y se enlaza bidireccionalmente (ver [§32](#32-metadatos-auditoría-y-trazabilidad)
y [§44](#44-mapa-de-artefactos)).

**Idea clave:** el proyecto declara **qué** necesita; MazSpec resuelve **cómo**,
prepara el entorno y **fuerza el flujo**; OpenSpec ejecuta el ciclo; el agente
implementa; el humano decide en los gates.

---

# Parte II — Componentes de la plataforma

## 9. Modelo de extensiones

El sistema de extensiones es el principal mecanismo de ampliación. El Core nunca
implementa funcionalidad específica de un lenguaje, framework, proveedor o
herramienta: **toda** capacidad adicional se incorpora como extensión.

**Principios:** el Core no conoce tecnologías concretas; toda funcionalidad se
distribuye como extensión versionada, reutilizable entre proyectos; el proyecto
solo declara qué necesita; el conocimiento reside fuera del proyecto; el Core solo
resuelve y carga extensiones.

**Tipos iniciales:** Pack, Provider, Schema, MCP (las Skills viajan dentro de
Packs). Se pueden añadir nuevos tipos sin modificar el Core.

### Estructura física y manifiesto

```text
mazspec-extension/
    extension.yaml     # manifiesto (contrato)
    README.md  LICENSE
    resources/         # knowledge/, rules/, instructions/, config/, docs/
    templates/  scripts/   # scripts opcionales; nunca se ejecutan implícitamente
```

```yaml
id: dotnet
name: .NET Development Pack
type: pack
version: 1.2.0
description: Desarrollo corporativo .NET
author: MazSpec
compatibility:
  mazspec: ">=1.0.0"
  openspec: ">=1.2.0"
requires:
  - security>=2.0.0
```

MazSpec nunca carga una extensión incompatible y resuelve automáticamente las
dependencias (`requires`) antes de preparar el entorno.

**Principio final:** una extensión no es código del sistema; es conocimiento,
configuración o integración distribuida de forma versionada. El Core solo sabe
encontrarla, validarla, cargarla y proporcionarla al flujo.

---

## 10. Registry y Cache

Distribución y almacenamiento son responsabilidades **separadas** (ADR-006).

- **Registry** — catálogo lógico desde el que se obtienen extensiones.
  Implementación inicial: npm; futuras: GitHub Packages, registry corporativo,
  servidor privado. Solo el **Resolver** lo consulta. La resolución de nombres es
  transparente: `mazspec install dotnet` → `@mazspec/pack-dotnet`.
  **Convención de nombres (única en todo el documento):** forma corta `<nombre>@<versión>`
  (`dotnet@2.0.0`) en config y CLI; forma completa `@<scope>/pack-<nombre>@<versión>`
  (`@mazspec/pack-dotnet@2.0.0`, `@empresa/pack-security@1.5.0`) en el Registry. El scope
  es `@mazspec` (oficial) o `@empresa` (corporativo). Siempre `pack-<nombre>`, nunca
  `<nombre>-pack`.
- **Cache Local** (`~/.mazspec/cache/`) — almacena extensiones descargadas para
  evitar descargas repetidas; mantiene varias versiones; es reutilizable entre
  proyectos; nunca forma parte del proyecto.

```text
~/.mazspec/cache/
    dotnet/1.2.0/
    security/2.0.0/
```

---

## 11. Resolver

El Resolver es el **núcleo operativo**: prepara completamente el entorno antes de
delegar en OpenSpec. Es el **único** componente autorizado a acceder al Registry y
a la Cache.

**Proceso de resolución:**

```text
1. Leer configuración del proyecto (project.md + config.yaml)
2. Resolver dependencias declaradas (packs + requires)
3. Buscar cada extensión en la Cache Local
4. Si no existe → solicitarla al Registry y almacenarla en Cache
5. Cargar la extensión (Extension Loader)
6. Resolver el Schema (Custom Schemas de OpenSpec; schema del flujo forzado)
7. Detectar Providers instalados en el entorno local
8. Resolver Skills y skills obligatorias (MCP de skills del cliente)
9. Preparar el entorno temporal para OpenSpec y construir el contexto
10. Invocar OpenSpec
```

**Principio:** el proyecto declara **qué necesita**; MazSpec resuelve **cómo
obtenerlo**. El Resolver nunca implementa SDD: solo prepara el entorno.

---

## 12. Packs

Los Packs son paquetes de conocimiento reutilizable que adaptan MazSpec y OpenSpec
a un contexto concreto (Desarrollo .NET, DDD, Seguridad, Frontend, Testing,
DevOps…). Pueden aportar conocimiento técnico, instrucciones para agentes,
convenciones, buenas prácticas, documentación, plantillas, Skills y recursos. Un
Pack **nunca** ejecuta el workflow de OpenSpec.

**Instalación** (CLI o config):

```bash
mazspec install dotnet
```
```yaml
packs:
  - dotnet@1.2.0
  - security@2.0.0
```

Se almacenan en la Cache Local (`~/.mazspec/cache/…`), nunca en el repo. Versionado
semántico (`dotnet@1.2.0`): una versión concreta produce siempre el mismo
comportamiento.

---

## 13. Skills

Las Skills son conocimiento especializado reutilizable para agentes IA. Un Pack
contiene varias Skills. Son reutilizables, versionadas, distribuibles como
extensiones e independientes del proveedor IA.

```text
skill/
    SKILL.md            # objetivo, instrucciones, restricciones, validaciones
    resources/ { examples/, templates/, references/ }
    scripts/
```

**Skills abiertas (ADR-004).** MazSpec no impone un formato propietario; solo
proporciona ubicación, contenido, metadatos y versión. Cada Provider decide cómo
presentarla al agente (instrucciones, contexto inicial, system prompt, carpeta de
conocimiento, recurso MCP…).

### Metadatos de `SKILL.md` (front-matter)

Cada `SKILL.md` empieza por un bloque de metadatos que MazSpec **sí** interpreta
(no interpreta el *cuerpo* de la skill; solo estos campos para poder indexarla y
seleccionarla). Es la pieza que habilita el **índice ligero** y la **selección por
relevancia** de [§17](#17-construcción-y-resolución-de-contexto):

```yaml
---
id: efcore
name: EF Core — acceso a datos
version: 1.2.0
pack: dotnet@2.0.0
level: on-demand          # always | on-demand | reference
when_to_use: >            # de qué trata y CUÁNDO aplicarla (una-dos frases)
  Modelado de entidades, mapping, migraciones y consultas con EF Core.
  Usar cuando el cambio toca persistencia o el modelo de datos .NET.
triggers: [efcore, migration, dbcontext, persistencia, modelo de datos]
mandatory: false          # true = skill obligatoria del cliente (gate, ver arriba)
tokens_estimate: 4200     # coste aproximado del cuerpo completo
---
```

| Campo | Uso |
|---|---|
| `when_to_use` | Texto corto que va **al índice** (Nivel 1); permite decidir sin leer el cuerpo. |
| `level` | Clasifica el recurso en los tres niveles de contexto ([§17](#17-construcción-y-resolución-de-contexto)). |
| `triggers` | Palabras/temas que ayudan al Resolver a activar la skill según la intención del cambio. |
| `mandatory` | Fuerza la carga completa (Nivel 1) y participa en el gate de skills del cliente. |
| `tokens_estimate` | Alimenta el presupuesto de contexto ([§17](#17-construcción-y-resolución-de-contexto)). |

El **cuerpo** del `SKILL.md` (objetivo, instrucciones, restricciones, validaciones)
solo se carga cuando la skill se activa; nunca por el mero hecho de que su Pack esté
declarado.

**Skills obligatorias del cliente (gate).** En el flujo SDD, antes de diseñar,
implementar, documentar o revisar, se consulta el **MCP de skills del cliente**
para identificar arquitectura, patrones, librerías permitidas, convenciones,
testing y documentación aplicables. **Si falta una skill aplicable, no se usa
conocimiento propio ni plantillas como sustituto: se bloquea el flujo** hasta
publicar o corregir la skill (ver `mazspec skills-check`, [§33](#33-pasos-transversales-y-de-apoyo)).

**Restricciones.** Una Skill no debe modificar el Core, instalar software sin
autorización, contener secretos, depender de un agente concreto ni asumir una
estructura de proyecto concreta.

---

## 14. Providers y adapters

Los Providers integran MazSpec con herramientas/agentes externos (Claude Code,
Codex, Copilot, Cursor, futuros agentes). Son independientes del Core (ADR-005,
ADR-008), viven en el entorno local (`~/.mazspec/providers/`) y **nunca** forman
parte del proyecto ni modifican el workflow de OpenSpec.

```text
MazSpec ──► Provider Adapter ──► Claude Code | Codex | Copilot | Cursor
```

El Provider Adapter traduce contexto, configuración e instrucciones al formato de
cada herramienta. Añadir un agente nunca requiere modificar Core/Resolver/Workflow/
CLI: solo crear un Provider. MazSpec debe funcionar aunque no haya ningún Provider.
**La herramienta/agente de implementación se define por repo/equipo/sesión/rama, no
por tipo de tarea**; cambiar de herramienta es una decisión HITL con handoff previo
(ver [§28](#28-fase-7--implementación-agnóstica-de-herramienta)).

---

## 15. Schemas

Los Schemas definen cómo se estructura y valida la información de OpenSpec. MazSpec
usa los **Custom Schemas de OpenSpec**; no crea un sistema paralelo. OpenSpec sigue
siendo la autoridad y no se reemplazan `proposal.md`/`design.md`/`tasks.md`.

Estructura real de un custom schema de OpenSpec (`openspec/schemas/<name>/`, o distribuido
built-in/user-level):

```text
openspec/schemas/enterprise/
    schema.yaml
    templates/ { proposal.md, specs.md, design.md, tasks.md }
```

```yaml
# openspec/schemas/enterprise/schema.yaml
name: enterprise
artifacts:                    # secuencia de artefactos del flujo (nativo OpenSpec)
  - { id: proposal, generates: proposal.md, requires: [] }
  - { id: specs,    generates: specs.md,    requires: [proposal] }
  - { id: design,   generates: design.md,   requires: [specs] }
  - { id: tasks,    generates: tasks.md,    requires: [design] }
```

Un Schema aporta la **secuencia de artefactos** y sus **plantillas** (con trazabilidad a PBI,
campos como `business_owner`/`impact_analysis`, y convenciones de nomenclatura). Se
selecciona en `openspec/config.yaml` (`schema: enterprise`) y se resuelve por la precedencia
nativa (Project > User > Package built-in). Los workflows (`propose/explore/apply/sync/
archive`) que consumen ese schema se activan vía `openspec config profile`.

**Schema del flujo (OPSX) — qué fuerza y qué NO.** (Nota: "OPSX" colisiona con el *profile*
`opsx` de OpenSpec, ver [§5](#5-relación-con-openspec); conviene renombrar.) Conviene no
confundir dos mecanismos distintos que el documento a veces junta:

- **El Schema** solo fuerza *estructura*: qué documentos existen, qué campos son
  obligatorios, qué plantillas y validadores de nomenclatura se aplican (p. ej. exigir la
  referencia `AB#` en `proposal.md`). Un schema **no puede** garantizar que ocurrió un
  HITL ni que la trazabilidad a DevOps es real: solo valida la forma del documento.
- **El *flow enforcement*** (que sí garantiza el proceso) son dos piezas de Core, no el
  schema: (a) la **allowlist de comandos** con gate por skill de procedimiento
  ([§19](#19-cli-unificada-mazspec)), que obliga a pasar por el método; y (b) los **gates
  deterministas por evidencia** (`mazspec gate`, [§18](#18-diseño-técnico-del-core) y
  [§30](#30-validación-y-quality-gates)), que comprueban que las evidencias de cada HITL
  están aprobadas antes de avanzar.

El schema **se aplica siempre y no se copia al repo**: viaja **empaquetado dentro del npm
`mazspec`** (fuente de verdad, versionado, ADR-019). Como OpenSpec **no resuelve schemas desde
el paquete de MazSpec** (solo `project > user > su propio package`), `mazspec init` lo
**sincroniza al nivel *usuario* de OpenSpec** (`getGlobalDataDir()/schemas`), donde OpenSpec lo
resuelve por precedencia **User** sin materializarlo en `openspec/schemas/` del repo
(verificado durante la implementación del MVP: `openspec schema which mazspec-flow` → `Source: user`). Que "el flujo se
cumple" es responsabilidad de la allowlist + los gates, no del schema. Un schema project-local
en `openspec/schemas/` **sí** sombrearía al de usuario (precedencia Project); por eso `mazspec
doctor` lo detecta. (Una organización puede publicar variantes corporativas — p. ej.
`@empresa/schema-enterprise` — que forkeen el built-in; se sincronizarían igual al nivel usuario.)

---

## 16. MCPs

Los MCPs son integraciones externas que amplían a los agentes; se incorporan con el
mismo mecanismo de extensiones (`mazspec install <mcp>`). **El cliente de los MCPs
es el agente, no la CLI**: MazSpec deja la configuración para que el agente los
conecte.

MCPs del flujo de referencia:

- **MCP Azure DevOps** — leer/crear/actualizar épicas, PBIs, Tasks, Test Plans y
  Test Suites; leer AF adjuntos y descripciones de work items.
- **MCP de estimación** — recibe las tareas de `tasks.md` y devuelve estimación
  granular por task en **UV (1 UV = 12h)** basada en histórico; la PBI suma sus
  tasks.
- **MCP de skills del cliente** — catálogo de skills corporativas obligatorias.
- **MCP/publicación wiki** — publicar documentación del repo al wiki de Azure
  DevOps (paso HITL).

MazSpec no implementa lógica específica de ningún MCP; añadir uno nuevo no modifica
Core/CLI/Resolver/Workflow.

---

## 17. Construcción y resolución de contexto

MazSpec prepara la información disponible para OpenSpec y el agente. **No sustituye
el modelo de contexto de OpenSpec**: prepara los recursos y no toma decisiones
técnicas (las toma el agente).

### Orden de carga (las fuentes superiores prevalecen)

```text
1. Reglas / configuración del sistema
2. Configuración del proyecto (project.md / config.yaml)
3. Schema OpenSpec (schema del flujo)
4. Packs / Skills MazSpec
5. Recursos del Provider
6. Contexto específico del cambio
7. Conocimiento general del agente
```

### Precedencia de fuentes para decisiones (regla del flujo)

Cuando varias fuentes aplican a una decisión, se respeta este orden:

1. **Código existente** para comportamiento ejecutable.
2. **Azure DevOps** para backlog aprobado.
3. **OpenSpec** para intención del cambio y specs vivos.
4. **Skills MCP del cliente** para arquitectura, convenciones, librerías, testing y
   documentación.
5. **`project.md` / `AGENTS.md`** para reglas locales del repo.
6. **Plantillas operativas del flujo** solo como apoyo, nunca como sustituto de
   skills obligatorias.
7. **Conocimiento general del agente** solo para lo no cubierto por skills/estándares.

### Niveles de contexto y carga progresiva

El agente **no recibe un prompt con todo el contenido dentro**. Volcar todos los
`SKILL.md`, reglas, plantillas y ejemplos de todos los Packs declarados produciría
un contexto enorme e inviable (ver riesgos abajo). En su lugar, MazSpec aplica
**carga progresiva** (*progressive disclosure*): entrega un **índice ligero** y el
contenido pesado se resuelve **solo cuando se necesita**. Cada recurso se clasifica
(campo `level` de la skill / tipo de recurso) en uno de tres niveles:

```text
NIVEL 1 — SIEMPRE en el contexto (ligero: reglas críticas + índices)
   · Reglas corporativas y skills obligatorias (mandatory: true) → completas
   · Índice de skills disponibles: id + when_to_use (1-2 líneas c/u)
   · Schema activo (estructura, no contenido) · reglas de project.md/AGENTS.md

NIVEL 2 — BAJO DEMANDA (se carga el cuerpo de UNA skill cuando aplica)
   · Cuerpo completo de SKILL.md de las skills activadas por la intención del cambio
   · Activación por: mandatory, triggers/when_to_use, o petición explícita

NIVEL 3 — SOLO REFERENCIA (nunca en el prompt; se abre si se referencia)
   · templates/ · resources/examples/ · resources/references/ · docs/
   · El agente los abre al generar/consultar ese artefacto concreto
```

**Distinción clave:** *cargar en el contexto* ≠ *poner a disposición*. Una skill
puede estar **disponible** (indexada, Nivel 1) sin que su cuerpo esté **cargado**
(Nivel 2). Un template está **accesible** (Nivel 3) sin ocupar contexto hasta que se
usa. Así, un proyecto con 5 Packs y ~25 skills tiene un índice de ~1–1.5k tokens (no
cientos de miles); solo se expande el cuerpo de las 2-3 skills que aplican al cambio.

**Quién decide qué se activa.** La selección la hace el **Resolver** (no el agente,
ADR-012): a partir de la intención del cambio y de los `triggers`/`when_to_use` de
cada skill, promueve del Nivel 2 al contexto solo lo relevante. Las skills
`mandatory` siempre entran. El agente puede pedir explícitamente una skill del índice
si la necesita, pero no tiene que "saber" de antemano cuáles cargar.

### Presupuesto de contexto (budget determinista)

Para garantizar reproducibilidad (ADR-010) y evitar que el contexto rebase la
ventana del modelo, MazSpec aplica un **presupuesto de tokens** por fase:

```yaml
context:
  budget:
    max_tokens: 120000        # límite duro por fase
    reserve_for_change: 40000 # reserva para specs/código del cambio
  on_overflow: prioritize     # recortar según el orden de carga (arriba), de forma determinista
```

Cuando la suma de `tokens_estimate` de las skills candidatas supera el presupuesto,
el Resolver **recorta de abajo hacia arriba** siguiendo el orden de carga y la
precedencia de fuentes (las obligatorias y las de mayor prioridad nunca se recortan),
y **registra en `metadata.yaml`** qué skills se cargaron y cuáles se omitieron por
presupuesto.

**Alcance real del "determinismo" (no sobrevender).** Lo reproducible es la **selección y
el recorte** dado un par (config, intención) idéntico: el orden de carga y la precedencia
son fijos, así que no hay truncado silencioso. Pero conviene ser honesto en dos frentes:
(a) la "intención del cambio" se deriva de lenguaje natural y del *matching* de `triggers`,
que **no es idéntico entre versiones de modelo**; y (b) `tokens_estimate` es una estimación
estática que **puede desviarse** del tokenizado real. Por tanto: la *selección* es
reproducible bajo entradas iguales, pero la **salida del agente no lo es** —el determinismo
de ADR-010 aplica a *qué contexto se arma*, no a *qué genera el agente con él*.

**Riesgos que esto mitiga:** superar la ventana del modelo; *lost-in-the-middle*
(reglas importantes perdidas en medio de un contexto gigante); dilución por reglas
redundantes/contradictorias; coste y latencia por fase (§32 registra `tokens`); y
pérdida de reproducibilidad por truncado no determinista.

**Principio.** El objetivo no es *más* contexto, sino el contexto **correcto**: un
agente con las reglas precisas y relevantes gobierna mejor que uno saturado donde lo
importante se diluye.

**Higiene de contexto.** OpenSpec recomienda limpiar el contexto entre diseño/
planificación e implementación: no arrastrar la conversación completa de `propose`
hasta `apply` (ver `mazspec handoff`, [§33](#33-pasos-transversales-y-de-apoyo)).

> **Pendiente:** queda por especificar la **semántica de mezcla** cuando dos fuentes
> del *mismo nivel* aportan reglas contradictorias (aquí se definen el *orden* de
> carga, los *niveles* de contexto y el *presupuesto*, pero no cómo se combinan dos
> reglas del mismo rango que se contradicen). El formato de índice y niveles queda
> resuelto por los metadatos de `SKILL.md` ([§13](#13-skills)).

---

## 18. Diseño técnico del Core

Arquitectura interna orientada a bajo acoplamiento, extensibilidad, testabilidad,
independencia tecnológica y evolución a largo plazo. **Lenguaje:** TypeScript +
Node.js (ADR-009), multiplataforma (Windows, Linux, macOS).

```text
mazspec/
    packages/ { cli, core, resolver, registry, cache, extensions, providers, openspec, schemas }
    tests/  docs/  package.json
```

> **Build en el MVP (verificado):** monorepo **npm workspaces + `tsc -b`** (TypeScript ESM /
> NodeNext); binario `mazspec` expuesto vía `npm link`. Paquetes construidos en el MVP:
> `cli, core, openspec, providers, schemas`; `resolver, registry, cache, extensions` quedan
> **diferidos** (llegan con Packs/Skills). Ver [§49](#49-consideraciones-técnicas-de-implementación).

| Paquete | Responsabilidad | No debe conocer |
|---|---|---|
| **CLI** | Interpretar comandos, validar argumentos, invocar el Core. Sin lógica de negocio. | — |
| **Core** | Contratos: `Extension`, `Pack`, `Provider`, `Schema`, `MCP`, `Configuration`, `Context`. | Implementaciones concretas |
| **Resolver** | Cerebro operativo ([§11](#11-resolver)). | Claude, Codex, tecnologías concretas |
| **Registry / Cache** | Origen y almacenamiento de extensiones. | — |
| **Extension Loader** | Leer/validar `extension.yaml`, registrar recursos. No interpreta contenido. | — |
| **OpenSpec Adapter** | *Contexto MazSpec* → *Entrada OpenSpec*. Aísla la integración. | — |
| **Provider Adapter** | Adaptar la ejecución a cada agente. | — |

```typescript
interface Extension { id: string; version: string; type: ExtensionType; }
interface ExtensionRegistry {
  find(id: string): Promise<Extension>;
  download(id: string, version: string): Promise<void>;
}
```

### Dónde vive la lógica de cada comando

El principio "Keep Core Small" no significa que el Core sea un simple relay: significa
que **no conoce tecnologías**. La orquestación del flujo (genérica, agnóstica de stack)
**sí** es Core. Esta tabla resuelve la ambigüedad de qué implementa cada comando de
[§19](#19-cli-unificada-mazspec):

| Categoría | Qué hace | Comandos |
|---|---|---|
| **Delega en OpenSpec** | El Core solo adapta contexto e invoca; la lógica es de OpenSpec | `propose`, `apply`, `archive`, `validate` |
| **Orquestación Core (determinista, sin IA)** | Lógica genérica: resolución, gates por evidencia, matrices, sincronización | `init`, `install`/`update`/`list`, `gate`, `trace`, `validate-change`, `sync`, `hitl-check`, `status`/`doctor`/`config`, `handoff` |
| **Orquestación Core + agente/IA** | El Core estructura la fase; el razonamiento lo aporta el agente | `discovery`, `explore`, `bugfix`, `risk-review` (revisión IA del PR) |
| **Delegado a MCP (extensión)** | El Core reenvía a un MCP; no implementa la lógica | `estimate` (MCP estimación), `sync-backlog`/parte de `test-plan`/`closeout` (MCP DevOps), `skills-check` (MCP skills), `docs` (MCP wiki) |

**Regla:** si un comando necesita conocer una tecnología, un backlog concreto o un
histórico de estimación, **no vive en el Core**: vive en un MCP o extensión. El Core solo
aporta el andamiaje determinista (resolución, gates, trazabilidad) y la integración con
OpenSpec y con los Providers.

**Gate de CI determinista (sin IA).** El Core ofrece `mazspec gate`, que materializa
el "gate mínimo antes de merge" ([§30](#30-validación-y-quality-gates)): verifica
que el change valida, que las tareas están completas y que las evidencias de los
gates HITL están aprobadas. No rehace el razonamiento; comprueba evidencias.

**Principios técnicos finales:** Core pequeño, estable, extensible, basado en
contratos, sin conocimiento específico de tecnologías. La evolución se produce
mediante extensiones, no modificando el Core.

---

# Parte III — Flujo SDD operativo

## 19. CLI unificada `mazspec`

MazSpec ofrece una **única** CLI. El desarrollador nunca ejecuta OpenSpec
directamente: `mazspec` es el punto de entrada para preparar el entorno, gestionar
extensiones, ejecutar el flujo SDD y delegar en OpenSpec. Herramientas con comandos
nativos de OpenSpec pueden usar sus slash-commands; el resto funciona con lenguaje
natural. Los comandos de workflow tienen **gate**: se bloquean hasta invocar su
skill de procedimiento (`mazspec skill <name>`), forzando pasar por el método.

| Comando `mazspec` | Fase / paso lógico | Producto |
|---|---|---|
| `init` | Fase 0 — preparación del repo | `openspec/` + `project.md` + `AGENTS.md` + stubs de agente + config MCP + pipeline (visión). **MVP:** schema a nivel usuario + `openspec init` + `config.yaml` + carpetas + stubs Claude Code; el resto diferido ([§21](#21-fase-0--preparación-del-repo)) |
| `install` / `update` / `list` | Plataforma — extensiones | Packs/Providers/Schemas/MCPs instalados/actualizados/listados |
| `discovery` | Fase 1 — Discovery | `discovery.md`: contexto, tipo de proyecto, épica/PBIs candidatas o validadas |
| `explore` | Apoyo — conversación exploratoria | Sin artefacto formal |
| `propose <change>` | Fase 3 (generación conjunta) | `proposal.md` + spec delta + `design.md` + `tasks.md` |
| `validate <change>` | Fases 3-4 | Coherencia proposal ↔ spec ↔ design contra el schema |
| `validate-change` | Fases 3-6 | Coherencia proposal ↔ spec ↔ design ↔ tasks ↔ DevOps ↔ Test Plan |
| `skills-check` | Transversal | Skills del cliente aplicadas / faltantes (bloqueo si falta obligatoria) |
| `risk-review` | Fases 4/7 | Riesgos (datos, seguridad, transacciones, migraciones, dominio) |
| `estimate` | Fases 5-6 | Estimación granular por task (MCP) y suma por PBI |
| `test-plan` | Fase 5 / pre-PR | Propuesta/validación de Test Plan, suites por PBI + E2E |
| `sync-backlog` | Transversal / a demanda | Comparar backlog DevOps vs artefactos del repo |
| `handoff` | Pre-Fase 7 | Paquete de contexto limpio para implementación |
| `apply <change>` | Fase 7 | Código, tests, doc actualizada, `tasks.md` marcado |
| `hitl-check` | Todas las fases | Checklist HITL por fase |
| `sync` | Fase 8 | Volcado del delta al spec vivo |
| `archive <change>` | Fase 8 | Funde delta en `specs/` (asigna `REQ-` + procedencia) y mueve a `archive/` |
| `trace` | Fase 8 | Matriz de trazabilidad Épica↔PBI↔Tasks↔commits + verificación `REQ-` |
| `closeout` | Fase 8 (tras merge) | Cierre organizacional y técnico |
| `bugfix` | Mantenimiento | Flujo ligero gobernado para bugs pequeños |
| `gate` | CI | Bloquea merge si faltan validación, tareas o evidencias |
| `status` / `doctor` / `config` | Cualquier fase | Estado del change / diagnóstico / configuración (solo lectura) |
| `docs check\|publish` | HITL | Publicación de documentación al wiki de Azure DevOps |

Todos disponen de ayuda integrada (`mazspec --help`, `mazspec propose --help`…).
Solo se ejecutan los comandos y subcomandos permitidos (**allowlist**).

> **Cómo conducen `propose`/`apply` al agente (verificado en el MVP — "orquestar + instruir").**
> `mazspec propose`/`apply` **no invocan IA por su cuenta**: preparan el estado (crean el change
> con `openspec new change`, emiten las instrucciones del schema con `openspec instructions`) y
> **guían** al agente para que ejecute los slash-commands `/opsx:propose` / `/opsx:apply`; el
> agente escribe los artefactos e implementa, y el humano decide en los gates. `archive` es un
> **passthrough a `openspec archive`** precedido de un **gate determinista** (`validate` + gate K
> por evidencia en `tasks.md`). Coherente con [§18](#18-diseño-técnico-del-core) ("Delega en
> OpenSpec": `propose/apply/archive/validate`) y [§5](#5-relación-con-openspec) (son slash-commands,
> no subcomandos CLI salvo `archive`/`validate`). Ver [§49](#49-consideraciones-técnicas-de-implementación).

---

## 20. Visión general del flujo

El flujo combina seis elementos: **Discovery** (análisis previo), **PMO** (origen/
validador de requisitos en Azure DevOps), **OpenSpec** (ciclo de cambio), **Skills
MCP** (arquitectura y convenciones), **`project.md`/`AGENTS.md`** (reglas locales) y
**MCPs internos** (DevOps + estimación). El código y los specs viven en el repo; la
gestión organizacional en Azure DevOps; ambos se enlazan bidireccionalmente.

```mermaid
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
```

> Los pasos 👤 son gates HITL. El detalle está en las Fases 0-8 y en
> [§31](#31-puntos-human-in-the-loop-críticos).

---

## 21. Fase 0 — Preparación del repo

Se ejecuta una sola vez por repo (`mazspec init`). No se repite por feature. Un
solo comando deja el repo listo: sincroniza el schema del flujo al nivel usuario de
OpenSpec, inicializa OpenSpec, crea las carpetas del modelo de dos carpetas, genera
por cada IA seleccionada un *stub* ligero que apunta a las skills, y deja la
configuración de los MCPs y una plantilla de pipeline. Es **idempotente** y no pisa
ficheros ajenos.

> **Estado en el MVP (verificado):** `mazspec init` materializa **schema (a nivel usuario) +
> `openspec init` + `config.yaml → schema: mazspec-flow` + carpetas `specs/`/`changes/`
> (creadas explícitamente, porque `openspec init` las crea perezosamente) + stubs de Claude
> Code**. `project.md`/`AGENTS.md`, config de MCPs y pipeline son de la **visión completa** y
> quedan **diferidos** (no se generan aún). Ver [§49](#49-consideraciones-técnicas-de-implementación).

```mermaid
graph LR
    A["mazspec init"] --> S["schema mazspec-flow → nivel usuario de OpenSpec"]
    A --> B["openspec/ creado (config.yaml; specs/, changes/ creadas por mazspec)"]
    A --> C["stubs de agente instalados (.claude/… según herramienta)"]
    A --> C2["(visión) config de MCPs + pipeline — diferido en MVP"]
    B --> D["(visión) openspec/project.md — diferido en MVP"]
    D --> E["Contexto de proyecto, stack, convenciones"]
    F[Skills MCP existentes] --> E
    G["AGENTS.md gestionado por MazSpec — diferido en MVP"] --> E
```

**Artefactos:** `openspec/config.yaml` (con `schema: mazspec-flow`), `openspec/specs/` y
`openspec/changes/` (vacíos al inicio) y stubs de agente. En la visión completa se suman
`openspec/project.md` (stack, arquitectura, convenciones, reglas del proceso SDD; sustituye a
`constitution.md` de spec-kit) y `openspec/AGENTS.md` (hand-off agnóstico) — ambos gestionados
por MazSpec y **diferidos en el MVP**.

**Decisiones de equipo a documentar en `project.md`:** convenciones de nombrado de
changes, organización de `specs/` por capacidad, regla de actualización de doc (el
código manda), stack permitido/vetado, idioma de specs/commits, herramienta/agente
soportado (ver [§28](#28-fase-7--implementación-agnóstica-de-herramienta)).

---

## 22. Fase 1 — Discovery

Corrige la asunción de que la épica ya existe. Se ejecuta **antes** de tocar Azure
DevOps, al arrancar SDD en un repo y, de forma ligera, ante cada nueva iniciativa.
Su salida no es solo una épica candidata: también propone **PBIs funcionales
candidatas** o valida que las existentes encajan con AF, código y documentación.

```mermaid
graph TD
    A["Iniciativa / solicitud de negocio"] --> A1["Discovery: leer requisitos desde:"]
    A1 --> B["Auditoría: AF existentes (Word/PDF/work items)"]
    A1 --> C["Auditoría: código del repo"]
    A1 --> D["Auditoría: documentación (READMEs, ADRs, wikis)"]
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
    J --> K{"¿Existen épicas/PBIs en DevOps?"}
    K -- No existen --> L["Proponer épica + PBIs candidatas"]
    K -- Sí existen --> M["Contrastar épica/PBIs vs AF/código/doc"]
    M --> N{"¿Encajan?"}
    N -- Sí --> O["Validar épica/PBIs tal cual"]
    N -- No / parcialmente --> P["Señalar huecos o desalineaciones"]
    L --> Q["👤 HITL: discovery.md"]
    O --> Q
    P --> Q
    Q --> R["discovery.md APROBADO"]
    R --> S["Backlog funcional aprobado para DevOps"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class Q hitl;
```

**Contenido de `discovery.md`** (en `docs/discovery/<iniciativa>-discovery.md`,
fuera de `openspec/` por ser previo a la propuesta): resumen del contexto; fuentes
revisadas (AF, work items, código, docs); **tipo de proyecto** (Greenfield /
Brownfield / Evolutivo); **épica propuesta** o **épica/PBIs contrastadas** (veredicto
de encaje, huecos, duplicidades, riesgos); **PBIs funcionales candidatas** (título,
objetivo, alcance preliminar, dependencias, criterios de alto nivel, vínculo con la
épica); riesgos y supuestos.

**Por cada PBI en `discovery.md`** — exigibles: objetivo de negocio claro y
criterios de aceptación (definition of done). Recomendables: casos de uso,
comportamiento en casos límite, restricciones no técnicas, e interlocutor
identificado para dudas.

**Lectura de requisitos.** Discovery lee el AF desde Word/PDF, adjuntos de Azure
DevOps o texto del work item vía MCP DevOps, y produce un resumen estructurado
(objetivo, actores, criterios, restricciones, dudas, referencias) que forma parte
de `discovery.md` y alimenta después `propose`.

**Qué NO contiene `discovery.md`:** decisiones técnicas (van a `design.md`), tareas
ejecutables (`tasks.md`) ni criterios de aceptación detallados (spec, Fase 3).

**Por qué es fase separada y no `explore`.** `explore` es una conversación sobre una
idea ya acotada; Discovery audita el estado del repo/organización *antes* de que
exista una idea acotada. `explore` puede usarse como apoyo dentro de Discovery.

---

## 23. Fase 2 — Backlog funcional (PMO + DevOps)

```mermaid
graph LR
    A["discovery.md aprobado"] --> B{"¿Épica/PBIs nuevas o existentes?"}
    B -- Nuevas --> C["Crear Épica + PBIs (con descripción funcional) vía MCP DevOps"]
    B -- Existentes validadas --> D["Actualizar work items con hallazgos de discovery.md"]
    B -- Existentes con huecos --> E["Comentario señalando desalineación + reunión con PMO"]
    C --> G[Priorización por PBI]
    D --> G
    E --> G
    G --> H[Cola priorizada de PBIs]
```

**Entradas mínimas antes de crear/validar:** `discovery.md` aprobado; objetivo de
negocio claro; PBIs candidatas o existentes contrastadas; criterios de aceptación de
alto nivel; interlocutor de PMO identificado.

**Regla HITL:** el agente propone o valida, pero **la creación/actualización en
Azure DevOps requiere aprobación HITL previa** (crear una estructura funcional
equivocada queda en histórico).

**Contenido de los work items:** cada PBI lleva **obligatoriamente** en su
**descripción** los apartados de Fase 1 (entradas mínimas + recomendables +
interlocutor). La Épica lleva objetivo y alcance funcional. No se adjuntan
`discovery.md` ni el AF como ficheros; la trazabilidad se mantiene por enlace.

---

## 24. Fase 3 — Propuesta (el "qué")

```mermaid
graph TD
    A[PBI priorizada] --> B[Pasar PBI a 'En curso']
    B --> C["Crear rama feature/<num-pbi>-nombre desde develop"]
    C --> D["Definir change-name (slug de la PBI)"]
    D --> E["propose <change-name> (fuente de verdad: PBI con entradas mínimas)"]
    E --> F["proposal.md generado"]
    E --> G["specs/<capability>/spec.md (delta) generado"]
    F --> H["👤 HITL: proposal + spec delta"]
    G --> H
    H --> I{"¿Ambigüedades / dudas?"}
    I -- Sí --> J["Iterar propose: refinar proposal/spec (y design/tasks)"]
    J --> E
    I -- No --> O["proposal.md + spec delta FINAL (dudas resueltas)"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class H hitl;
```

**Convenciones:** rama `feature/<num-pbi>-<slug>`; change
`openspec/changes/<slug>/` (mismo slug para trazabilidad); unidad normal de cambio =
una PBI validada (una épica grande se divide en varios changes, normalmente uno por
PBI).

**Fuente de verdad de `propose`:** únicamente la **PBI con la descripción de
entradas mínimas** (objetivo de negocio + criterios de aceptación; recomendables si
están). `discovery.md` y el AF quedan como contexto/trazabilidad, no como entrada
que `propose` vuelva a leer. **Ningún comentario es fuente de verdad**: todo acuerdo
se traslada a la descripción de la PBI.

**Contenido de `proposal.md`:** referencia a la PBI (`AB#NNNNN`), a su épica y a
`discovery.md`; motivación de negocio; qué cambia a alto nivel; enlace a las
capacidades afectadas en `openspec/specs/`.

**Contenido del delta spec** (`changes/<slug>/specs/<capability>/spec.md`):
requisitos `ADDED`/`MODIFIED`/`REMOVED`; en `MODIFIED`/`REMOVED`/`RENAMED`,
referencia al **`REQ-` estable** (ver [§32](#32-metadatos-auditoría-y-trazabilidad));
escenarios/criterios verificables (formato `SHALL`/`WHEN...THEN`); casos de uso/
actores. Los `ADDED` reciben su `REQ-` al archivar.

**Qué NO contiene:** decisiones de arquitectura (`design.md`) ni desglose de tareas
(`tasks.md`) — aunque `propose` los genere a la vez, la revisión es secuencial.
**Criterio para parar de iterar el spec:** las preguntas restantes son técnicas
(van a `design.md`) o irrelevantes para los criterios de aceptación.

**Generación conjunta vs. revisión por fases (coste explícito).** `propose` genera
proposal + spec delta + `design.md` + `tasks.md` de una vez, pero se revisan en fases
distintas (3/4/6). Si el HITL de la Fase 3 **cambia el "qué"**, el `design.md`/`tasks.md`
ya generados quedan potencialmente obsoletos. Regla adoptada: **el spec delta es el
contrato**; al re-proponer tras un cambio de alcance, `design.md` y `tasks.md` se
**regeneran** (no se conserva su revisión previa) y vuelven a pasar por sus gates. Un
cambio de proposal que **no** altera el spec delta (solo redacción/motivación) **no**
obliga a regenerar diseño ni tareas. Esto acota el retrabajo a los cambios que de verdad
mueven el contrato, a costa de asumir que un cambio de alcance invalida el diseño posterior
—lo cual es correcto, no un defecto.

---

## 25. Fase 4 — Diseño técnico (el "cómo")

```mermaid
graph TD
    A["proposal.md + spec delta FINAL"] --> B["design.md (generado en propose, revisado aquí)"]
    B --> C["👤 HITL: revisión"]
    C --> D{"¿Coherente con skills, project.md, convenciones?"}
    D -- No --> E["Ajustar design.md o regenerar propose"]
    E --> B
    D -- Sí --> J["design.md FINAL"]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class C hitl;
```

**Contenido de `design.md`** (opcional en OpenSpec; obligatorio aquí para features no
triviales): stack y tecnologías; arquitectura de la feature; modelo de datos y
migraciones; contratos (endpoints, DTOs, eventos); decisiones técnicas y
alternativas descartadas; dependencias; estrategia de testing; consideraciones
operativas (deployment, feature flags, configuración).

> **Higiene de contexto** (fuente única: [§17](#17-construcción-y-resolución-de-contexto)):
> limpiar el contexto del agente entre diseño/planificación e implementación; no arrastrar
> la conversación de `propose` hasta `apply`. Ver `mazspec handoff`.

---

## 26. Fase 5 — Planificación organizacional

Paso no nativo de OpenSpec, para integrar con Azure DevOps. Las PBIs no nacen aquí:
se proponen en Discovery (Fase 1) y se crean/validan en Fase 2. Esta fase confirma
que la PBI del change, sus hermanas de épica y el plan de pruebas siguen encajando
tras revisar `proposal.md`, spec delta y `design.md`, y sincroniza **PBI + Tasks**
con estimación.

```mermaid
graph TD
    A["design.md final"] --> B["Recuperar épica/PBIs de Azure DevOps"]
    A --> C[Identificar Test Plan y Test Suites]
    B --> D[Confirmar/ajustar PBIs y Test Suites]
    C --> D
    D --> E["👤 HITL: revisión"]
    E --> F[Crear/actualizar vía MCP DevOps]
    F --> G[Test Plan asociado a épica]
    F --> H[PBIs funcionales como hijas de épica]
    F --> I["PBI 'Diseño plan de pruebas'"]
    G --> J[Test Suites por PBI + Suite E2E]
    H --> K[Vincular Test Suites a PBIs]
    J --> K
    I --> K
    K --> L["Enviar tasks.md al MCP de estimación"]
    L --> M["Estimación granular por task + suma por PBI"]
    M --> N["👤 HITL: estimaciones"]
    N --> O["👤 HITL: actualizar PBI (estimación total) + Tasks técnicas"]
    O --> R[Backlog organizacional listo]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class E,N,O hitl;
```

**Test Plans:** un Test Plan por feature (asociado a la épica); una Test Suite por
PBI funcional; una Test Suite E2E. Las suites pueden referenciar los `REQ-` que
cubren, permitiendo verificar cobertura mecánicamente.

**PBIs típicas:** funcionales por incremento de valor/flujo (pueden implicar
backend, frontend, integraciones y datos, pero no simples tareas técnicas) + PBI
"Diseño del plan de pruebas y Test Cases". La **ejecución** de Test Cases no es PBI
separada: es parte del Definition of Done de cada PBI.

**Estimación:** el MCP recibe las tareas de `tasks.md` y devuelve estimación
granular por task en **UV (1 UV = 12h)**; la PBI suma sus tasks. Validación HITL
obligatoria hasta consolidar confianza por tipo de feature.

> **Precisión honesta.** Estimar desde un `tasks.md` generado por IA **antes** de
> implementar, y volcarlo a DevOps como compromiso, produce precisión aparente. Para que
> el MCP sea útil y no teatro: la estimación es **orientativa** (no compromiso) hasta que
> exista histórico por tipo de feature; y el MCP necesita un **bucle de realimentación**
> —al cerrar la PBI se registran los *actuals* (UV reales vs. estimados) que alimentan el
> histórico. Sin ese bucle, el "basado en histórico" no mejora. Greenfield no tiene
> histórico: ahí la estimación es la más débil (HITL #10) y se marca como tal.

**Modo único PBI + Tasks:** tras validar `design.md` y estimaciones, un HITL aprueba
sincronizar el backlog con detalle **PBI + Tasks técnicas**. La PBI se refina con
resumen técnico, alcance/no alcance, dependencias, links a `proposal.md`/`design.md`/
spec delta, Test Suite y estimación total (UV). Las Tasks se preparan desde
`tasks.md` con descripción, módulo, orden, dependencia, estimación granular y vínculo
a la PBI. **`tasks.md` es la fuente de verdad**; las Tasks de DevOps son su reflejo.
El HITL no decide *si* se crean Tasks (siempre se crean), sino su contenido.

---

## 27. Fase 6 — Tareas ejecutables

```mermaid
graph TD
    A["PBI creada/validada en DevOps"] --> B["tasks.md (generado en propose, revisado aquí)"]
    B --> C[Tareas de implementación de la PBI]
    C --> D["👤 HITL: revisión"]
    D --> E{"¿Completas, ordenadas y trazables?"}
    E -- No --> F["Editar tasks.md o re-proponer"]
    F --> B
    E -- Sí --> G[tasks.md FINAL]
    G --> J["👤 HITL: Tasks candidatas, estimación y orden"]
    J --> K["Crear/actualizar Tasks técnicas vía MCP DevOps"]
    K --> L[Plan ejecutable listo]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class D,J hitl;
```

`tasks.md` ya salió generado en Fase 3; esta fase es de **revisión HITL del plan
ejecutable**, no de generación desde cero. Estructura: si el change cubre una PBI,
titular con esa PBI y listar tareas verificables; si cubre varias, agrupar por PBI.

```markdown
## PBI #12346: Modelo de datos
- [ ] T1: Crear entidad
- [ ] T2: Configurar mapping EF Core
- [ ] T3: Generar migración

## PBI #12347: Backend - endpoints
- [ ] T4: ...
```

Antes de sincronizar estimaciones y Tasks en DevOps, el agente presenta las tareas
con su estimación granular (MCP) y la suma de la PBI, y espera HITL que revise
granularidad, orden, dependencias, estimación y trazabilidad.

---

## 28. Fase 7 — Implementación (agnóstica de herramienta)

```mermaid
graph TD
    A["tasks.md FINAL"] --> B["Herramienta/agente activo del repo o sesión"]
    B --> H["apply por PBI (contexto limpio: solo tasks.md + design.md + spec delta)"]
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
```

**Herramienta/agente** (a documentar en `project.md`): no se elige por tipo de
tarea; el equipo define el agente activo para repo/sesión/rama y usa el mismo flujo.
Cambiar de herramienta es decisión HITL con **handoff** de contexto limpio, no
enrutamiento automático. Para PBIs paralelas, cada rama/*worktree* tiene su propio
change.

**Buenas prácticas:** commits referencian la PBI (`feat: ...\n\nAB#12347`); tests
automáticos en `tests/` (los Test Cases manuales complementan, no duplican); READMEs
del módulo se actualizan si cambia contrato público, dependencias o comportamiento
documentado (cambios internos no tocan doc).

**Cuándo NO usar `apply` sin HITL estrecho:** dominio crítico (seguros,
transacciones, datos personales); cambios multi-módulo; primeras veces con un agente
en área nueva; proyectos **brownfield** con bajo entendimiento del sistema.

**Modos de fallo y rollback.** El flujo debe definir qué pasa cuando algo se rompe, no solo
el camino feliz:
- **`apply` parcial** (falla a mitad de `tasks.md`): las tareas completadas quedan marcadas;
  el trabajo vive en la rama, así que el rollback es `git`, no un estado a mano. Se retoma
  desde la primera task no marcada; no se re-ejecutan las ya hechas.
- **Tests fallan tras `apply`:** no se avanza al HITL de implementación; se itera en la
  rama. El gate ([§30](#30-validación-y-quality-gates)) impide llegar a PR con tests rojos.
- **Tests o revisión fallan tras `archive`-en-rama** (§29): como `archive` ocurre **antes**
  del PR, deshacer es revertir el commit de archive en la rama (el spec vivo vuelve a su
  estado previo y el change sale de `archive/`); no hay que tocar develop porque aún no se
  mergeó. Este es el motivo de peso para archivar en la rama y no en develop.

---

## 29. Fase 8 — Revisión, archive y merge

`archive` se ejecuta **en la rama, antes del PR**, de modo que un **único merge**
lleva código + spec vivo actualizado + change archivado.

```mermaid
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
    H --> I[Test Suite de PBI y E2E ejecutadas]
    I --> J{"¿Pasa todo?"}
    J -- No --> K[Ajustes]
    K --> G
    J -- Sí --> L[Merge único a develop]
    classDef hitl fill:#fff3cd,stroke:#e0a800,color:#665100;
    class H hitl;
```

La **revisión IA** (severidades Alto/Medio/Bajo) es filtro previo al HITL, no
sustituto. El cierre organizacional (PBIs/épica, resumen ejecutivo) queda tras el
merge, pero son acciones en DevOps, no commits.

**Diferencia clave con spec-kit:** no hay "política de archivado a los 6-12 meses"
del spec: el spec vivo (`openspec/specs/<capability>/spec.md`) **no se archiva nunca
mientras la capacidad exista** — se actualiza con cada change. Lo que se archiva es
el *change* concreto en `openspec/changes/archive/`.

### Concurrencia sobre el spec vivo

Como `archive` se ejecuta **en la rama**, dos changes paralelos que tocan la **misma
capacidad** funden ambos su delta en el mismo `specs/<capability>/spec.md`; al mergear el
segundo a develop habrá **conflicto de git** (y se compone con la colisión de `REQ-`,
[§32](#32-metadatos-auditoría-y-trazabilidad)). Un merge textual "a ciegas" del spec vivo
es inaceptable porque es la fuente de verdad. Política:

1. **Detección temprana.** `mazspec sync-backlog`/`validate-change` avisan si otro change
   *en curso* declara la misma capacidad como afectada, antes de llegar al PR.
2. **Merge guiado por `REQ-`, no textual.** La reconciliación se hace por requisito
   (emparejando `REQ-` estables), no por líneas: `ADDED` de ambas ramas coexisten;
   `MODIFIED` sobre el mismo `REQ-` es un conflicto real que va a HITL.
3. **Gate de bloqueo.** `mazspec gate` bloquea el merge si el spec vivo resultante tiene un
   `REQ-` duplicado, un `MODIFIED` sobre un `REQ-` inexistente, o un conflicto no resuelto
   (fila "Conflicto de spec vivo", [§30](#30-validación-y-quality-gates)).
4. **Serialización opcional.** Para capacidades muy activas, el equipo puede exigir en
   `project.md` que solo un change abierto a la vez modifique una capacidad dada (lock
   lógico por capacidad), a costa de menos paralelismo.

> **Pendiente:** la reconciliación automática por `REQ-` cubre `ADDED` disjuntos; el
> `MODIFIED`/`MODIFIED` sobre el mismo requisito **siempre** requiere HITL (no se
> auto-resuelve). La semántica fina de mezcla se comparte con lo pendiente de
> [§17](#17-construcción-y-resolución-de-contexto).

### Archivado y trazabilidad

```mermaid
graph TD
    A["archive <change-name> (en la rama, antes del PR)"] --> B["spec delta se funde en openspec/specs/<capability>/spec.md"]
    A --> C["openspec/changes/<slug>/ movido a archive/"]
    B --> D["PR: código + spec vivo + change archivado"]
    C --> D
    D --> E["Merge único a develop"]
    E --> F["openspec/specs/ queda como fuente de verdad viva"]
    E --> G["Resumen ejecutivo opcional en el work item"]
    E --> H["PBIs cerradas conforme se completan"]
    G --> I["Épica cerrada cuando la feature esté en producción"]
    H --> I
```

**Asignación de `REQ-` al fundir el delta** (ver detalle en
[§32](#32-metadatos-auditoría-y-trazabilidad)): cada `ADDED` recibe su ID estable
`REQ-<capacidad>-NNN` al entrar en el spec vivo; los `MODIFIED`/`RENAMED` conservan
su ID; los `REMOVED` se retiran y su ID no se reutiliza. `mazspec trace` verifica que
ningún requisito quedó sin ID ni procedencia y que todo delta apuntaba a un `REQ-`
existente.

---

# Parte IV — Gobierno, calidad y trazabilidad

## 30. Validación y Quality Gates

Los Quality Gates garantizan que un cambio cumple las condiciones necesarias antes
de avanzar. Son reproducibles, versionados, derivados de reglas conocidas y no
dependen de decisiones manuales.

```text
Discovery → [HITL] → Proposal → [Validation Gate] → Apply → [Implementation Validation] → Archive → [Archive Gate]
```

- **Proposal Validation Gate** — existen `proposal.md`/`design.md`/`tasks.md`; deltas
  válidos; Schema compatible; dependencias resueltas. Estados: `VALID`/`WARNING`/
  `BLOCKED`.
- **Validación de Schema** — documentos conformes al Schema activo (autoridad única).
- **Validación de Skills** — conocimiento requerido disponible; si falta skill
  crítica → `BLOCKED · Missing skill: security@2.0.0`.
- **Validación de políticas** — bloquea Providers no autorizados, Schemas no
  aprobados, Packs externos, versiones antiguas.
- **Implementation Gate** — Proposal aprobada, Design revisado, Tasks completas,
  contexto resuelto, Provider disponible → `Ready to Apply`.
- **Validación durante Apply** — compilación, tests, validaciones arquitectónicas,
  análisis estático (derivado de Tasks/Rules/Skills/config).
- **Archive Gate** — implementación terminada, validaciones ejecutadas, tareas
  completadas, estado correcto.

Toda validación produce un resultado estructurado:

```yaml
validation:
  status: success
  checks:
    - { name: schema,   result: passed }
    - { name: security, result: passed }
```

### Gate mínimo antes de merge (`mazspec gate`, determinista, sin IA)

| Check | Comando | Bloquea merge si… |
|---|---|---|
| Skills resueltas | `mazspec skills-check` | Falta una skill obligatoria en el MCP del cliente |
| Coherencia del change | `mazspec validate-change` | Proposal, spec delta, design o tasks se contradicen |
| Trazabilidad | `mazspec trace` | Falta vínculo AB#, Test Suite, PR, commit o artefacto, o un requisito sin `REQ-`/procedencia |
| Concurrencia de IDs | `mazspec trace` | Dos ramas reclaman el mismo `REQ-` estable, o quedan IDs provisionales sin resolver (ver [§32](#32-metadatos-auditoría-y-trazabilidad)) |
| Conflicto de spec vivo | `mazspec validate-change` | Dos changes modifican la misma capacidad y el spec vivo no reconcilia (ver [§29](#29-fase-8--revisión-archive-y-merge)) |
| Riesgo | `mazspec risk-review` | Hay riesgo crítico sin mitigación aprobada |
| Pruebas | `mazspec test-plan` + tests automáticos | Faltan pruebas para criterios de aceptación |

**Principio:** un cambio solo avanza cuando el conocimiento está disponible, la
propuesta es correcta, las políticas se cumplen y el entorno está preparado.

---

## 31. Puntos human-in-the-loop críticos

Momentos donde **no se debe dejar decidir solo al agente**:

1. **project.md / AGENTS.md** — decisión de equipo al inicio del repo.
2. **discovery.md** — validar tipo de proyecto y épica/PBIs propuestas o el veredicto
   de encaje.
3. **proposal + spec delta tras `propose`** — validar la interpretación de la PBI
   (su descripción es la fuente de verdad).
4. **Duda compleja con PMO** — las respuestas vienen de negocio.
5. **Skills obligatorias** — si falta una skill del cliente, se bloquea hasta
   publicarla/corregirla.
6. **`design.md`** — el arquitecto valida coherencia con skills y `project.md`.
7. **PBIs antes de crearlas/actualizarlas** — crear PBIs erróneas queda en histórico.
8. **Creación de Tasks técnicas en DevOps** — validar el mapeo `tasks.md` → Tasks
   (contenido, no si se hace).
9. **`tasks.md` y desglose estimado** — granularidad, orden, dependencias, estimación.
10. **Estimaciones del MCP** — sesgos del histórico (especialmente greenfield).
11. **Definición de Test Cases por QA** — el agente borra, QA decide.
12. **Elección de agente** para dominios críticos — no delegar en el propio agente.
13. **Revisión del PR** — como cualquier código.
14. **`archive`** — el delta fusionado no contradice otras capacidades y todo
    requisito quedó con `REQ-` y procedencia.

**Regla de uso:** si un paso detecta una discrepancia que cambia alcance,
aceptación, diseño, estimación, trazabilidad o riesgo, **no aplica cambios por sí
solo**: produce informe, propuesta de resolución y espera HITL.

---

## 32. Metadatos, auditoría y trazabilidad

### Metadatos del cambio

Cada change lleva `metadata.yaml` para trazabilidad, reproducibilidad y auditoría:

```yaml
change:   { id: add-mfa, created: 2026-07-09T10:30:00, status: proposed }
mazspec:  { version: 2.0.0 }
openspec: { version: 1.2.0 }
provider: { name: claude, version: 1.0.0 }
skills:
  - { id: development-dotnet, version: 1.2.0 }
  - { id: security,           version: 2.0.1 }
schema:   { id: enterprise, version: 1.0.0 }
project:  { name: Inventario, technology: [dotnet, sqlserver] }
execution: { started: 2026-07-09T11:00:00, finished: 2026-07-09T11:25:00, duration: 25m }
metrics:   { tokens: { input: 50000, output: 12000 } }   # dependen del Provider
```

Estados: `proposed → approved → applying → completed → archived`. Los metadatos
**nunca** almacenan código, secretos ni información sensible.

### Trazabilidad bidireccional repo ↔ DevOps

```mermaid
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
    classDef devops fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef test fill:#dcfce7,stroke:#15803d,color:#14532d;
    classDef sdd fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class E,P,T devops;
    class TP,TS test;
    class DISC,CH,SPEC,ARC,C sdd;
```

**Git es requerido para el flujo de referencia.** El flujo asume rama
`feature/<pbi>`, commits `AB#`, PR a develop y merge único ([§24](#24-fase-3--propuesta-el-qué),
[§28](#28-fase-7--implementación-agnóstica-de-herramienta),
[§29](#29-fase-8--revisión-archive-y-merge)); sin git no hay archive-en-rama ni gate de
merge. El metadata da trazabilidad **mínima** solo en modos degradados (p. ej. un repo sin
PR formal), no como alternativa al flujo completo. Puede existir un *MazSpec Audit Registry*
central que reciba cambios, versiones, extensiones y métricas.

### Identificadores estables de requisito (`REQ-`)

La cadena `AB#` responde "¿por qué existe este código?"; los `REQ-` resuelven la
dirección contraria: **"¿de dónde salió esta regla del spec vivo?"**.

- **Formato:** `REQ-<capacidad>-NNN` (ej. `REQ-AUTH-003`); el prefijo es la
  capacidad; el número, secuencial por capacidad. En el spec vivo el ID va en el
  nombre del requisito (`### Requirement: REQ-AUTH-003 — <título>`).
- **Estabilidad:** el ID nunca cambia ni se reutiliza; un renombrado conserva el ID;
  el de un requisito eliminado se retira definitivamente.
- **Asignación:** en la fusión del delta al spec vivo (`archive`), **no en
  `propose`**. Asignar en `archive` evita colisión *dentro* de una rama, pero **no basta**
  bajo paralelismo: dos ramas que archivan a la vez pueden reclamar `REQ-AUTH-004` cada una
  y colisionar al mergear a develop. Estrategia obligatoria (ver abajo).
- **Concurrencia de IDs (obligatorio).** El número secuencial-por-capacidad **no es seguro
  ante ramas paralelas + merge**. Se resuelve con una de estas dos políticas, declarada en
  `project.md`:
  - **(a) Allocator monótono central** — `archive` reserva el siguiente `REQ-` contra un
    servicio/fichero central atómico (o el Audit Registry, [§32](#32-metadatos-auditoría-y-trazabilidad)),
    no contra el estado local de la rama. Elimina la colisión de raíz; requiere disponibilidad
    del allocator.
  - **(b) Renumber-on-merge** — cada rama asigna IDs *provisionales* (`REQ-AUTH-tmp-<uuid>`)
    y el número estable se fija al mergear a develop, en orden de merge. `mazspec trace`
    **bloquea el merge** si detecta dos ramas con el mismo `REQ-` estable o IDs provisionales
    sin resolver (check añadido al gate de merge, [§30](#30-validación-y-quality-gates)).
- **Procedencia:** cada requisito lista los changes que lo introdujeron/modificaron,
  con PBI (`AB#`) y PR.
- **Uso en deltas y pruebas:** `MODIFIED`/`REMOVED`/`RENAMED` referencian el `REQ-`
  (emparejamiento por ID, robusto ante renombrados); las Test Suites referencian
  `REQ-` para verificar cobertura mecánicamente.

```markdown
### Requirement: REQ-AUTH-003 — Bloqueo tras intentos fallidos
- Introducido por: `login-lockout` (AB#12347, PR #89)
- Modificado por: `lockout-config` (AB#12401, PR #112)

The system SHALL...
```

`mazspec trace` verifica, antes de dar por buena la fusión, que ningún requisito
quedó sin ID ni procedencia y que todo `MODIFIED`/`REMOVED`/`RENAMED` apuntaba a un
`REQ-` existente.

---

## 33. Pasos transversales y de apoyo

No pertenecen a una fase concreta; se ejecutan a demanda. **Regla de uso:** si un
paso detecta una discrepancia que cambia alcance/aceptación/diseño/estimación/
trazabilidad/riesgo, produce informe y propuesta y espera HITL; no aplica cambios
por sí solo.

| Paso (`mazspec …`) | Cuándo | Para qué | Salida |
|---|---|---|---|
| `hitl-check` | Antes de cerrar cualquier fase con decisión HITL | Checklist de revisión por fase | Puntos a aprobar, riesgos, preguntas abiertas |
| `skills-check` | Antes de design/apply/review | Exigir skills obligatorias del cliente | Skills aplicadas/faltantes + bloqueo |
| `validate-change` | Tras proposal/design/tasks, antes de Fase 7 | Coherencia proposal↔spec↔design↔tasks↔DevOps↔Test Plan | Huecos, contradicciones, acciones |
| `sync-backlog` | A demanda si cambia DevOps | Comparar PBIs/Tasks/Test Suites vs artefactos del repo | Informe de deriva + propuesta |
| `trace` | Validar delta y fusión (antes del PR) | Trazabilidad épica/PBI/Tasks/commits/artefactos + `REQ-` | Matriz con enlaces faltantes/inconsistentes |
| `estimate` | Tras validar `tasks.md`, antes de actualizar DevOps | Estimación granular por task + suma por PBI | Tabla por task, total PBI, supuestos |
| `test-plan` | Planificación y antes de PR | Proponer/validar Test Plan, suites por PBI + E2E | Cobertura y huecos por PBI/criterio/`REQ-` |
| `risk-review` | Antes de implementar cambios críticos/brownfield | Riesgos de datos, seguridad, transacciones, migraciones | Riesgos, mitigaciones, bloqueos HITL |
| `bugfix` | Bug acotado sin SDD completo | Reproducir/localizar causa, fix mínimo y tests | Plan breve, cambios, tests, trazabilidad AB# |
| `handoff` | Antes de `apply` o al cambiar de agente | Limpiar contexto y preparar paquete mínimo | Resumen: PBI, proposal, spec delta, design, tasks, riesgos |
| `closeout` | Tras merge | Cierre organizacional y técnico | Resumen ejecutivo, enlaces, PBIs cerrables, estado archive |

### Sincronización con backlog DevOps (detalle)

```mermaid
graph TD
    A["Change OpenSpec + IDs AB#"] --> B["Leer PBIs/Tasks/Test Suites vía MCP DevOps"]
    B --> C["Comparar DevOps vs proposal/spec/design/tasks.md"]
    C --> D{"¿Diferencias relevantes?"}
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
```

**Regla de resolución:** Azure DevOps es la fuente de verdad organizacional del
backlog aprobado; OpenSpec, la del cambio en el repo. Si DevOps cambió por decisión
funcional válida, se actualizan los artefactos; si el repo tiene la versión aprobada
y DevOps quedó atrás, se propone actualizar DevOps. En ambos sentidos, con HITL.

---

## 34. Ejemplo end-to-end

Equipo que desarrolla con conocimiento corporativo versionado.

1. **Estándares publicados** en el Registry corporativo: `@empresa/pack-dotnet@2.0.0`,
   `@empresa/pack-security@1.5.0`, `@empresa/schema-enterprise@1.0.0`.
2. **Discovery** de la iniciativa *"Añadir autenticación multifactor"*: auditoría de
   AF/código/docs → tipo Brownfield → `discovery.md` con épica y PBIs candidatas →
   👤 aprobado.
3. **Backlog** (Fase 2): se crean/validan la épica y las PBIs en Azure DevOps con su
   descripción funcional obligatoria (👤 antes de escribir en DevOps).
4. **Rama + propuesta** (Fase 3): `feature/12347-mfa`; `mazspec propose add-mfa`
   genera `proposal.md` + spec delta + `design.md` + `tasks.md` desde la PBI → 👤
   revisión de proposal + spec delta.
5. **Diseño** (Fase 4): 👤 el arquitecto valida `design.md` contra skills y
   `project.md`.
6. **Planificación** (Fase 5): confirmar PBIs + Test Plan (suite MFA + E2E),
   `mazspec estimate` → estimación por task y total PBI → 👤; sincronizar PBI + Tasks.
7. **Tareas** (Fase 6): 👤 revisión de `tasks.md` y Tasks técnicas.
8. **Gates antes de implementar:** `skills-check` ✓ · `validate-change` ✓ ·
   `test-plan` ✓ → `READY TO APPLY`.
9. **Implementación** (Fase 7): `mazspec handoff` (contexto limpio) → `mazspec apply`
   por PBI; el agente modifica código, ejecuta tests, marca tareas; commits `AB#12347`
   → 👤 validar implementación.
10. **Archive + PR** (Fase 8): `mazspec archive` en la rama funde el delta en
    `openspec/specs/auth/spec.md` (asigna `REQ-AUTH-00x` + procedencia); PR con
    código + spec vivo + change archivado → revisión IA → 👤 revisión del PR →
    **merge único** a develop.
11. **Cierre:** `mazspec closeout` — resumen ejecutivo, PBIs cerradas, épica cerrada
    al llegar a producción.

**Resultado:** `Empresa → Conocimiento versionado → Discovery → PBI → MazSpec →
OpenSpec → Agente IA → Código`, con trazabilidad `AB#`/`REQ-`, HITL en los gates y
spec vivo siempre actualizado.

---

# Parte V — Operación corporativa

## 35. Configuración

La configuración es **declarativa, versionable y sencilla**, sin secretos ni
configuración personal, e independiente del Provider.

**Archivos del proyecto (versionados):**

- `openspec/project.md` — stack, arquitectura, convenciones, reglas del proceso SDD
  (sustituye a `constitution.md`). Añadido de MazSpec (no nativo de OpenSpec, ver
  [§5](#5-relación-con-openspec)).
- `openspec/AGENTS.md` — hand-off agnóstico de agente. Nota (verificado en 1.5.0):
  `openspec init` **no** lo genera; podría materializarlo un `openspec update` posterior. En el
  MVP se trata como gestionado por MazSpec (aún no lo crea `mazspec init`).
- `openspec/config.yaml` — **fichero nativo de OpenSpec**, no de MazSpec. OpenSpec ya lo usa
  para `schema:` (selección del custom schema) y `references:` (stores). MazSpec **no crea
  un config paralelo**: reutiliza este mismo fichero y añade sus claves (`packs:`, políticas)
  junto a las nativas.

```yaml
# openspec/config.yaml  — nativo de OpenSpec + claves MazSpec en el mismo fichero
project: { name: inventario }
schema: mazspec-flow          # NATIVO OpenSpec — resuelve al schema del flujo que
                              # 'mazspec init' sincroniza al nivel USUARIO de OpenSpec
                              # (getGlobalDataDir()/schemas), no a openspec/schemas/ del repo
references: [team-context]    # NATIVO OpenSpec — stores (opcional; no viene por defecto)
packs:                        # MazSpec — conocimiento versionado (§12)
  - dotnet@2.0.0
  - security@1.5.0
```

El **schema seleccionado** se resuelve por la precedencia nativa de OpenSpec (Project
`openspec/schemas/` > User `getGlobalDataDir()/schemas` > Package built-in de OpenSpec). MazSpec
empaqueta su schema en el npm `mazspec` y `mazspec init` lo **instala en el nivel *usuario***
(OpenSpec no resuelve schemas desde paquetes de terceros), para que **no se copie al repo**;
además aplica allowlist + gates + aviso de `doctor` para que **no lo sobreescriba** un schema
project-local ([§15](#15-schemas)).

### Niveles

| Nivel | Ubicación | Contiene | ¿Versionado? |
|---|---|---|---|
| **Corporativo** | Registry corporativo | Packs obligatorios, políticas, Schemas aprobados | Sí (central) |
| **Proyecto** | `openspec/` (project.md, config.yaml) | Reglas del repo, packs, schema, referencias | Sí |
| **Usuario** | `~/.mazspec/config.yaml` | Preferencias, cache, providers, config local | No |

La config del proyecto **nunca** contiene referencias a proveedores de IA, IDEs,
herramientas locales, prompts ni rutas físicas. Las Skills **no se copian** al
proyecto: se declaran los Packs que las contienen.

### Políticas, Registry, Providers, MCPs

```yaml
policies:
  security:            { required: true }
  external_extensions: { allowed: false }
registries:
  - { name: corporate, type: npm, scope: "@empresa" }
providers:
  allowed: [claude, codex]     # solo restricciones; instalación en ~/.mazspec/providers
mcps:
  allowed: [azure-devops, estimation, skills, wiki]
```

**Resolución:** `corporativa → proyecto → usuario → valores por defecto`. Las capas
superiores **restringen** las inferiores (p. ej. si la empresa exige
`security.required: true` y el proyecto lo pone en `false` → `BLOCKED · Corporate
policy overrides project configuration`).

---

## 36. Instalación y ciclo de vida

Garantiza reproducibilidad, trazabilidad, control de versiones e independencia del
proveedor IA durante toda la vida del proyecto.

| Proyecto (versionado) | Usuario (entorno local) |
|---|---|
| `openspec/` (project.md, config.yaml, specs/, changes/) | `~/.mazspec/cache/`, `providers/`, `config/`, `logs/` |

**Principio:** un desarrollador nuevo clona el repo y ejecuta `mazspec install` sin
configuración manual.

```text
mazspec install: Leer config → Detectar Packs requeridos → Consultar Registry →
Resolver versiones → Descargar → Guardar en Cache → Marcar disponibles
```

**Actualización** (`mazspec update`): nunca automática; requiere confirmación;
respeta compatibilidad; nunca instala versiones incompatibles. Un Pack puede
evolucionar (`security@2.0.0 → 2.1.0`) mejorando estándares **sin cambiar el código**
del proyecto. Un cambio incompatible (`2.x → 3.x`) exige nueva versión mayor y
documentar migraciones. Un futuro `mazspec clean` eliminará versiones obsoletas sin
afectar proyectos.

---

## 37. Gobierno corporativo

Centraliza conocimiento, reglas, estándares de arquitectura, configuraciones e
integraciones aprobadas. Los estándares no dependen del desarrollador; las reglas
críticas están versionadas; los proyectos consumen configuración aprobada.

Una organización mantiene sus extensiones internas (`@empresa/pack-dotnet`,
`@empresa/schema-enterprise`) y puede usar Registry público/privado/corporativo; el
proyecto no conoce la infraestructura (lo resuelve el Resolver).

```yaml
mandatory:
  packs: [security@2.0.0, coding-standard@1.5.0]
policy:
  schema: { required: enterprise }
  packs:  { required: [security, architecture] }
providers:
  allowed: [codex, claude]
```

`mazspec install` comprueba que los Packs obligatorios están disponibles. Cada
proyecto controla su evolución (uno puede fijar `security@2.0.1` y otro `@3.0.0`); la
empresa controla las versiones disponibles y puede registrar auditoría (extensión,
versión, fecha, usuario, proyecto, cambios). **Principio:** la empresa controla los
estándares sin impedir que los proyectos evolucionen.

---

## 38. Seguridad y modelo de confianza

MazSpec garantiza extensiones confiables, configuraciones controladas, conocimiento
trazable e integraciones seguras. Ninguna extensión se asume confiable por defecto;
toda extensión está identificada y versionada; las acciones sensibles requieren
autorización; la configuración corporativa prevalece.

- **Niveles de confianza:** Oficial (`@mazspec/*`), Corporativa (`@empresa/*`),
  Externa (`@community/*`). La organización decide qué acepta
  (`security.allowed_sources: [official, corporate]`).
- **Firmas (futuro):** `signature.json` junto a `extension.yaml` para validar autor/
  origen/integridad.
- **Ejecución de scripts:** nunca implícita (`security.allow_scripts: false`); si una
  extensión requiere ejecutar código, se pide autorización explícita.
- **Contenido de Skills/Packs como superficie de inyección (crítico).** El valor de MazSpec
  es inyectar "conocimiento" en un agente que **escribe código**. Por eso el *cuerpo* de un
  Pack/Skill es un vector de inyección de prompt: `allow_scripts: false` no protege, porque
  el payload no es un script, es el **texto** que instruye al agente. Mitigaciones: revisión
  humana y **atestación del contenido** (no solo firma de origen) antes de publicar en el
  Registry corporativo; changelog revisable por diff en cada versión; y tratar las Skills
  externas (`@community/*`) como no confiables por defecto aunque estén firmadas —la firma
  prueba *origen*, no *ausencia de instrucciones maliciosas*.
- **Protección de secretos y contexto:** MazSpec nunca almacena secretos ni los envía
  al agente; permite excluir archivos sensibles:

  ```yaml
  context:
    exclude: [secrets/, "*.key", appsettings.production.json]
  ```

- **Aislamiento del Core:** una extensión nunca modifica el Core, la config global ni
  otras extensiones.
- **Auditoría:** se registran instalación/actualización de extensiones, ejecución de
  scripts, cambios de config y Provider usado.

**Regla final:** *nada se ejecuta sin ser conocido · nada se distribuye sin estar
versionado · nada crítico depende de configuración manual.*

---

## 39. Distribución del ecosistema y empaquetado

Tres niveles: **Core → Extensiones → Configuración de uso**.

- **Core:** `npm install -g mazspec` (CLI, Core, Resolver, Registry adapters, Cache,
  integración OpenSpec). Evoluciona independientemente de las extensiones.
- **Paquetes:** `mazspec` (principal, **incluye el schema del flujo built-in**, ADR-019);
  oficiales `@mazspec/pack-dotnet`, `@mazspec/provider-claude`; corporativos `@empresa/…`
  (p. ej. `@empresa/schema-enterprise` que forkea el built-in). El schema de referencia no es
  un paquete aparte: viaja empaquetado dentro de `mazspec` y `mazspec init` lo instala al
  **nivel usuario** de OpenSpec (OpenSpec no resuelve schemas desde paquetes de terceros).
- **Entorno de usuario:** `~/.mazspec/{cache,providers,config,logs,registry}`.
- **Proyecto:** `openspec/{project.md, AGENTS.md, config.yaml, specs/, changes/}`.
- **Corporativo:** Registry con packs, skills, schemas y providers aprobados.

### Empaquetado del flujo SDD (núcleo `mazspec`)

El flujo se materializa como la **distribución de referencia de MazSpec** (antes
`maz-core-sdd`): un wrapper CLI versionado de OpenSpec que aplica siempre el **schema
del flujo** (estructura y plantillas con trazabilidad a PBI) **y** el *flow enforcement*
(allowlist de comandos + gates por evidencia que preservan HITL y trazabilidad, ver
[§15](#15-schemas)); trae OpenSpec como dependencia y no incorpora IA propia.

**Qué prepara en el repo** (`mazspec init`, idempotente): sincroniza el schema del flujo al
nivel usuario de OpenSpec; ejecuta `openspec init` y fija `schema:` en `config.yaml`; crea las
carpetas `specs/`+`changes/` (OpenSpec las crea perezosamente); genera por cada IA un *stub*
que apunta al método/skills; deja config de MCPs y plantilla de pipeline; no pisa ficheros
ajenos. (En el **MVP** solo se materializan schema + `openspec init` + carpetas + stubs de
Claude Code; `project.md`/`AGENTS.md`/config MCP/pipeline son de la visión completa, diferidos.)

**Qué garantiza:** el schema del flujo se aplica siempre y **no se copia al repo** — viaja
empaquetado en el npm `mazspec` (ADR-019) y `mazspec init` lo **sincroniza al nivel *usuario*
de OpenSpec**, que lo resuelve por precedencia User; solo se ejecutan comandos permitidos
(allowlist); los puntos HITL y la trazabilidad a Azure DevOps se conservan.

**Distribución:** paquete instalable (npm, tarball interno o git), agnóstico del
stack del repo (.NET, Python, frontend…). El detalle técnico completo (arquitectura,
versiones, MCPs, flags) vive en el `README.md` del propio paquete.

**Sincronización de equipos:** el repo versiona `openspec/config.yaml`; un nuevo
desarrollador ejecuta `mazspec install` y obtiene el mismo conocimiento, versión y
comportamiento. **Principio:** *Core estable · conocimiento externo · proyecto
versionado · usuario configurable · empresa gobernable.*

---

# Parte VI — Metodología de equipo y evolución

## 40. Metodología de uso en equipo

Regla base: **el código lo modifica el agente**; no se editan archivos manualmente
salvo ajustes documentales o decisiones HITL reflejadas en los artefactos.

| Situación | Flujo recomendado | Comandos principales | HITL obligatorio | Regla de equipo |
|---|---|---|---|---|
| Greenfield | Discovery completo + propuesta por PBI | `discovery`, `propose`, `validate-change`, `handoff`, `apply` | Discovery, proposal, design, estimación, PR | No codificar hasta validar alcance, diseño y backlog |
| Brownfield | Discovery completo/reforzado antes de proponer | `discovery`, `explore`, `risk-review`, `propose`, `sync-backlog` | Discovery, riesgos, design | No asumir que los specs reflejan el código real |
| Evolutivo | Discovery ligero sobre specs vivos y DevOps | `sync-backlog`, `propose`, `validate-change`, `trace` | Encaje con épica/PBIs y cambios de alcance | Cada incremento mantiene el spec vivo actualizado |
| Feature/PBI | Flujo SDD completo por PBI | `propose`, `estimate`, `test-plan`, `handoff`, `apply` | Proposal/spec, design, tasks, estimación, PR | Unidad normal: una PBI validada |
| Varias PBIs en paralelo | Un change/worktree/rama por PBI | `sync-backlog`, `trace`, `validate-change` | Antes de PR y merge | Revalidar contra DevOps y otras PBIs |
| Migración legacy | Brownfield reforzado + estrategia por PBIs | `discovery`, `explore`, `risk-review`, `test-plan`, `sync-backlog`, `trace` | Discovery, migración, riesgos, paridad, PR | Mapear comportamiento, deuda, datos e integraciones |
| Bug pequeño | Flujo ligero sin Discovery completo | `bugfix`, `sync-backlog`, `trace` si aplica | Causa, fix mínimo, tests | El agente modifica código y registra trazabilidad |
| Bug que revela diseño | Fix mínimo + change posterior | `bugfix`, `propose`, `risk-review` | Si el bug cambia comportamiento esperado | No meter rediseños en un hotfix |
| Hotfix urgente | Gitflow/hotfix con control mínimo | `bugfix`, `trace`, `closeout` | Fix, pruebas, cierre | Tras el hotfix, change si cambia capacidad documentada |
| Refactor menor | PR técnico ligero | `bugfix` o equivalente, tests | Si afecta contrato público o spec vivo | No tocar specs salvo cambio observable |
| Cambio crítico | SDD completo + risk review | `risk-review`, `validate-change`, `sync-backlog` | Riesgo, diseño, implementación, PR | No usar `apply` sin HITL estrecho |

**Ruta común:** greenfield, brownfield, evolutivo y migración legacy pasan por la
misma ruta de gobierno (Discovery → propuesta por PBI → HITL → design/tasks →
estimación → sync DevOps → skills → implementación → pruebas → trazabilidad → PR →
cierre/archive). Lo que cambia es la **profundidad** del Discovery.

---

## 41. Decisiones caso por caso

- **Discovery completo vs ligero:** primera vez en un repo → completo; repo maduro
  con `specs/` poblado → ligero.
- **PBI como unidad vs change multi-PBI:** por defecto un change por PBI; agrupar solo
  si son inseparables técnicamente.
- **Una rama por feature vs sub-ramas por PBI:** feature pequeña → una rama; grande
  con PBIs paralelas → sub-ramas/worktrees.
- **`design.md` obligatorio vs opcional:** obligatorio si toca arquitectura o >1
  módulo.
- **Resumen al cierre manual vs automatizado:** empezar manual.
- **Test Plan:** por defecto un Test Plan por feature con suites por PBI + E2E.
- **PBI de diseño de plan de pruebas:** sí si QA es parte del flujo.
- **Tasks en DevOps:** siempre (modo **PBI + Tasks** fijo); estimación desde
  `tasks.md`.
- **Sync backlog:** a demanda; no es gate obligatorio antes de `apply`.
- **Herramienta/agente:** por repo/equipo/sesión/rama; cambio con handoff + HITL.

---

## 42. Qué queda fuera de SDD

SDD se aplica a **features y cambios significativos**, no a todo:

- **Hotfixes:** gitflow propio sin SDD completo; si revelan diseño defectuoso, generan
  un change posterior.
- **Bugs pequeños:** PBI técnica + PR normal con `mazspec bugfix`.
- **Refactors menores:** igual, salvo que toquen una capacidad documentada (entonces
  change mínimo para alinear el spec vivo).
- **Documentación general:** en READMEs junto al código y skills MCP, no en
  `openspec/specs/` (que es comportamiento/requisitos).
- **Decisiones arquitectónicas transversales:** cubiertas por skills; ADRs solo para
  decisiones gordas no cubiertas.

---

## 43. Reglas para el agente

Contenido mínimo sugerido para `project.md` / `AGENTS.md`.

**Fuente de verdad.** Ante discrepancia doc/specs ↔ código, el **código** es la
verdad ejecutable. Ante discrepancia Azure DevOps ↔ OpenSpec, DevOps es el backlog
aprobado y OpenSpec el cambio en curso. No alinees automáticamente código/specs/
tasks/work items sin HITL: señala, clasifica (intención / planificación / ejecución)
y espera confirmación.

**Precedencia de fuentes.** Código > Azure DevOps > OpenSpec (specs vivos) > Skills
MCP del cliente > `project.md`/`AGENTS.md` > plantillas del flujo > conocimiento
general (ver [§17](#17-construcción-y-resolución-de-contexto)).

**Skills obligatorias.** Antes de diseñar/implementar/documentar/revisar, consulta el
MCP de skills del cliente. Si falta una skill aplicable, **no uses conocimiento
propio ni plantillas como sustituto**: detente, declara qué falta y pide HITL.

**Discovery antes de proponer.** Si vas a trabajar en una capacidad sin spec en
`openspec/specs/`, o el spec parece incompleto frente al código real, señálalo antes
de generar `proposal.md`. No asumas que el spec vivo está completo solo porque existe.

**Sincronización código-doc.** Si cambia contrato público, dependencias o
comportamiento documentado, actualiza el `README.md` del módulo en el mismo cambio;
si es interno, no toques doc. No edites ADRs existentes: crea uno nuevo que supersede.

**Edición gobernada por agente.** El código lo modifica el agente. Un cambio manual
excepcional debe declararse; ejecuta/propón `sync-backlog`, `validate-change` o
`trace` antes de seguir.

**Verificación de supuestos.** Antes de `apply`, si detectas ambigüedades en el spec
delta o `design.md`, detente y pide aclaración. No inventes comportamiento.

**Defensa de IP.** No introduzcas librerías no permitidas por `project.md` ni copies
código con licencia incompatible.

---

## 44. Mapa de artefactos

| Artefacto | Ubicación | Propósito |
|---|---|---|
| Análisis funcional (AF) | Azure DevOps / adjunto | Input de PMO |
| discovery.md | `docs/discovery/<iniciativa>-discovery.md` | Contexto, tipo de proyecto, épica/PBIs |
| project.md | `openspec/project.md` | Reglas globales, stack, convenciones |
| AGENTS.md | `openspec/AGENTS.md` | Hand-off agnóstico de agente |
| config.yaml | `openspec/config.yaml` | Dependencias MazSpec (schema + packs) |
| Skills / Packs | Cache local + Registry | Conocimiento y arquitectura prescriptiva |
| proposal.md | `openspec/changes/<slug>/proposal.md` | Por qué y qué cambia |
| spec delta | `openspec/changes/<slug>/specs/<capability>/spec.md` | Requisitos ADDED/MODIFIED/REMOVED (referencian `REQ-`) |
| design.md | `openspec/changes/<slug>/design.md` | Plan técnico |
| tasks.md | `openspec/changes/<slug>/tasks.md` | Tareas ejecutables |
| Informe sync backlog | `openspec/changes/<slug>/backlog-sync.md` | Diferencias DevOps ↔ repo |
| spec vivo | `openspec/specs/<capability>/spec.md` | Verdad actual; requisitos con `REQ-` y procedencia |
| Changes archivados | `openspec/changes/archive/<slug>/` | Histórico de decisiones |
| Épica / PBIs / Tasks | Azure DevOps | Gestión organizacional; PBI = unidad normal de change |
| Test Plan + Suites | Azure DevOps | Plan de pruebas formal |
| Tests automáticos | `tests/` | Verificación ejecutable |
| Código | `src/` | Verdad ejecutable |
| READMEs de módulo | `src/<area>/<modulo>/README.md` | Doc funcional viva |

---

## 45. Migración desde spec-kit (v1 → v2)

| Aspecto | spec-kit (v1) | MazSpec + OpenSpec (v2) |
|---|---|---|
| Estructura | `specs/<num>-<slug>/` por feature | `openspec/specs/<capability>/` (vivo) + `changes/<slug>/` |
| Ciclo del spec | Se archiva/borra a los 6-12 meses | Nunca se archiva mientras exista la capacidad |
| Generación | Secuencial (`/specify`→`/clarify`→`/plan`→`/tasks`) | Conjunta: `propose` genera todo; revisión secuencial |
| Constitution | `constitution.md` | `project.md` + `AGENTS.md` |
| Punto de partida | Épica ya creada en DevOps | Fase de Discovery previa (genera/valida épica y PBIs) |
| Herramienta | Ligada a la herramienta del equipo | Agnóstica; mismo flujo con el agente elegido |
| Enfoque | Fuerte en greenfield | Brownfield-first (encaja con Discovery) |

**Cobertura de v1 en v2:** PMO/AF → Discovery; `/specify` → `propose`; `/clarify` →
`explore`/iteración/PMO con HITL; `/plan` → `design.md`; `/analyze` →
`validate`+`validate-change`; `/tasks` → `tasks.md` (generado por `propose`);
`/implement` → `apply` (agnóstico + handoff); PR+QA → Fase 8; cierre → `archive`+
`closeout`; reglas de agente → `project.md`+`AGENTS.md`.

---

## 46. Roadmap

> **Seguimiento por fase.** Las 8 fases de abajo son la definición canónica. A medida que se
> **entrega** cada fase, se añade aquí un **cuadro** que apunta a su **plantilla/entregable** y
> registra su estado y siguiente paso (empezando por el MVP, abajo).

| Fase | Objetivo | Alcance principal |
|---|---|---|
| **1. Core inicial** | Núcleo mínimo | CLI, config, Extension Manifest+Loader, Cache, integración OpenSpec. `init`, `propose`, `apply` |
| **2. Extensiones** | Distribuir conocimiento | Extension Model, Registry Adapter, instalación, versionado, dependencias |
| **3. Skills** | Conocimiento para agentes | Carga de Skills, resolución de versiones, construcción de contexto |
| **4. Flujo SDD completo** | Cubrir el ciclo | Discovery, propose/design/tasks, validación, apply, archive, gates HITL |
| **5. Providers** | Independencia de IA | Provider Interface + Loader, adapters (Claude, Codex, Copilot, Cursor) |
| **6. Gobierno + DevOps** | Uso empresarial | MCP Azure DevOps, estimación, políticas, packs obligatorios, trazabilidad `REQ-`/`AB#` |
| **7. Seguridad avanzada** | Confianza empresarial | Firmas, validación de origen, permisos, aislamiento, control de scripts |
| **8. Ecosistema** | Plataforma extensible | Marketplace privado, extensiones comunitarias, validadores externos, MCPs distribuidos |

**MVP:** CLI, Resolver, Extension Loader, Cache, OpenSpec Adapter, soporte básico de
Skills y el flujo SDD con Discovery + gates. **No** al inicio: marketplace, firmas,
auditoría avanzada, múltiples Registry.

**Dependencias del MVP (evitar el orden circular).** El MVP incluye Discovery y `apply`,
pero Discovery lee el AF vía **MCP DevOps** (roadmap fase 6) y `apply` necesita un
**Provider** (fase 5). Para que el MVP no dependa de fases posteriores, arranca en **modo
manual**: Discovery acepta el AF pegado/adjunto localmente sin MCP, y `apply` funciona con
**un** Provider de referencia (el del equipo) antes de existir el modelo completo de
Providers. Los MCP y el catálogo de Providers **enriquecen** esas fases después, no las
habilitan por primera vez. **Principio:** nuevas capacidades mediante **extensiones**, no
cambios constantes en el Core.

### Cuadros por fase entregada

> **▶ MVP — ✅ entregado.** Cubre **Fase 1** (Core inicial) + una **rebanada de Fase 4** (flujo
> SDD `propose → apply → archive` con gates HITL) + **un provider de Fase 5** (Claude Code), en
> **modo manual** y **sin gobierno**.
> · **Plantilla de (re)generación e implementación/pruebas:** [`MVP_TEMPLATE.md`](./MVP_TEMPLATE.md)
> — fuente única del MVP; el plan de milestones `MAZSPEC_MVP.md` es **derivado** y se **(re)genera**
> desde ella (`MVP_TEMPLATE.md` §0), por lo que puede no existir en el repo en un momento dado.
> · **Consideraciones técnicas:** [§49](#49-consideraciones-técnicas-de-implementación).
> · **Siguiente paso:** **P3 — piloto en un repo de producción real** (brownfield); los pilotos
> P1/P2 fueron **sintéticos**. Cerraría la validación de la Fase 1 antes de invertir en Fase 2.
>
> _(Las siguientes fases añadirán aquí su propio cuadro — plantilla + estado + siguiente paso — al entregarse.)_

---

## 47. Decisiones arquitectónicas (ADRs)

| ADR | Decisión | Estado |
|---|---|---|
| **001** | **OpenSpec como motor SDD.** MazSpec no implementa propose/design/tasks/apply/archive. *Coste:* dependencia de la evolución de OpenSpec. | Aceptado |
| **002** | **MazSpec como capa de conocimiento, gobierno y flujo.** Resuelve conocimiento, gestiona extensiones, aplica políticas, prepara contexto y orquesta el flujo SDD. | Aceptado |
| **003** | **Extensiones fuera del Core.** Toda capacidad (Packs, Skills, Providers, Schemas, MCPs) se distribuye como extensión. | Aceptado |
| **004** | **Skills abiertas.** Sin formato propietario; cada Provider las adapta. | Aceptado |
| **005** | **Providers desacoplados.** Añadir un agente requiere un Provider, no tocar el Core. | Aceptado |
| **006** | **Registry separado de Cache.** Distribución vs almacenamiento. | Aceptado |
| **007** | **El proyecto contiene referencias, no conocimiento.** Solo declara dependencias. | Aceptado |
| **008** | **Providers fuera del proyecto.** Viven en `~/.mazspec/providers`. | Aceptado |
| **009** | **TypeScript como lenguaje del Core.** CLI multiplataforma, distribución npm. | Aceptado |
| **010** | **Versionado obligatorio.** Un cambio se reconstruye con el mismo contexto. | Aceptado |
| **011** | **Validación antes de Apply.** Diseñar antes de implementar. | Aceptado |
| **012** | **Agnosticismo de agentes IA.** Los agentes son intercambiables. | Aceptado |
| **013** | **Discovery como fase cero.** Auditar contexto (AF/código/docs) antes de tocar DevOps; corrige la asunción de que la épica ya existe. | Aceptado |
| **014** | **Human-in-the-loop en los gates.** El agente propone; el humano decide en Discovery, proposal, design, tasks, estimación, PBIs/Tasks, PR y archive. | Aceptado |
| **015** | **Dos fuentes de verdad de spec.** `specs/` vivo por capacidad + `changes/` propuestas; el delta se funde al archivar y nunca se archiva el spec vivo. | Aceptado |
| **016** | **Trazabilidad `REQ-` + `AB#`.** IDs estables de requisito asignados en `archive`, con procedencia (change, PBI, PR). | Aceptado |
| **017** | **Integración organizacional vía MCP.** Azure DevOps/PMO/estimación se integran como MCPs (extensiones), preservando el agnosticismo del Core. | Aceptado |
| **018** | **Modo único PBI + Tasks.** `tasks.md` es la fuente de verdad; las Tasks de DevOps son su reflejo, siempre sincronizado con HITL. | Aceptado |
| **019** | **Schema del flujo empaquetado en `mazspec`, instalado a nivel usuario.** El custom schema del flujo se distribuye **dentro del npm `mazspec`** (fuente de verdad, atado a la versión, no como paquete aparte ni copiado al repo). Como OpenSpec **solo resuelve schemas `project > user > su propio package`** y no ve el paquete de MazSpec (verificado por ejecución durante la implementación del MVP, openspec 1.5.0), **`mazspec init` sincroniza el schema al dir de schemas *usuario* de OpenSpec** (`getGlobalDataDir()/schemas`) → resuelve como `Source: user`, fuera del repo. Variantes corporativas lo forkean como extensión (se sincronizan igual). *Coste:* actualizar el schema implica publicar versión de `mazspec` y que `init` re-sincronice; un schema project-local en el repo lo sombrea (lo detecta `mazspec doctor`). | Aceptado (revisado 2026-07-09) |

**Principio final de arquitectura:** *OpenSpec define el proceso · MazSpec
proporciona conocimiento, gobierno y flujo · las extensiones proporcionan
capacidades · los Providers adaptan herramientas · los agentes ejecutan · el humano
decide en los gates.*

---

## 48. Notas de adopción

- **No aplicar SDD a todo desde el día uno.** Empezar con 2-3 features piloto de
  complejidad media, incluyendo una brownfield para probar Discovery a fondo.
- **Mantener el flujo actual en paralelo** para features pequeñas y mantenimiento.
- **Revisar a las 4-6 semanas** qué aporta valor y qué genera overhead (¿Discovery
  demasiado pesado para repos maduros?).
- **Medir, no intuir.** Antes del piloto, tomar una **línea base** (del flujo actual) y
  comparar a las 4-6 semanas contra métricas concretas: (1) **retrabajo** = % de PBIs que
  vuelven a abrirse tras merge; (2) **defectos escapados** a producción por PBI; (3)
  **overhead de proceso** = tiempo desde "PBI en curso" hasta primer commit; (4) **error de
  estimación** = desviación media UV real vs. estimado ([§26](#26-fase-5--planificación-organizacional)).
  Si SDD no mueve (1) y (2) sin disparar (3), el proceso es ceremonia y hay que podarlo.
- **Negociar con PMO progresivamente** mejoras al formato del AF, con evidencia.
- **No automatizar prematuramente** la creación de PBIs ni la estimación: validar
  manualmente hasta consolidar confianza.
- **`project.md` vivo:** revisar y actualizar cada pocas features.
- **Herramienta/agente:** empezar con uno de referencia por equipo/repo hasta tener
  soltura con OpenSpec; si se permite más de uno, documentar cuándo se cambia y exigir
  handoff.

---

## 49. Consideraciones técnicas de implementación

Checklist de las **consideraciones verificadas por ejecución** al implementar el MVP (openspec
1.5.0). Es el punto de entrada único a tener en cuenta al **(re)generar el MVP**; cada punto
enlaza a la sección donde vive el detalle. (El *cómo* implementar y probar paso a paso vive en
[`MVP_TEMPLATE.md`](./MVP_TEMPLATE.md), fuera de este documento.)

| # | Consideración | Implicación al implementar | Detalle |
|---|---|---|---|
| C1 | **El schema del flujo se resuelve a nivel *usuario*, no desde el paquete de MazSpec.** OpenSpec solo resuelve `project > user > su propio package built-in` y **no ve** el npm `mazspec`. | `mazspec init` debe **sincronizar** el schema (empaquetado en `mazspec`) al dir de schemas *usuario* de OpenSpec (`getGlobalDataDir()/schemas`: `%LOCALAPPDATA%/openspec/schemas` en Windows, `~/.local/share/openspec` en Unix). Debe resolver como `Source: user`, **fuera del repo**. | [§15](#15-schemas), [§47 ADR-019](#47-decisiones-arquitectónicas-adrs) |
| C2 | **Un `openspec/schemas/<name>/` en el repo sombrea al de usuario** (precedencia Project > User). | `mazspec doctor` debe **detectar** el shadow y avisar; el *flow enforcement* debe prevenirlo. | [§5](#5-relación-con-openspec), [§15](#15-schemas) |
| C3 | **`openspec init` es perezoso:** crea solo `config.yaml` + `.claude/commands/opsx/`; **no** crea `openspec/{specs,changes}` ni `project.md`/`AGENTS.md`. | `mazspec init` crea las carpetas **explícitamente**; `project.md`/`AGENTS.md` los gestiona MazSpec (en el MVP quedan diferidos). | [§5](#5-relación-con-openspec), [§21](#21-fase-0--preparación-del-repo), [§35](#35-configuración) |
| C4 | **`openspec doctor` nativo es insuficiente** (solo salud de "root/references"). | `mazspec doctor` implementa un **smoke test propio** (openspec instalado + versión en rango + resolución del schema a nivel usuario + carpetas + shadow); no lo envuelve. | [§5](#5-relación-con-openspec) |
| C5 | **`openspec new change` no scaffolda artefactos:** crea `dir` + `.openspec.yaml`. Los artefactos los escribe el agente siguiendo `openspec instructions <artifact> --change`. | `mazspec propose` andamia el change y **guía** al agente (no genera artefactos por sí mismo). | [§5](#5-relación-con-openspec), [§19](#19-cli-unificada-mazspec) |
| C6 | **`propose`/`apply` "orquestan + instruyen"** (no invocan IA). `archive` = passthrough a `openspec archive -y` precedido de un **gate determinista**. | Implementar `propose`/`apply` como preparación de estado + guía de los slash-commands `/opsx:*`; `archive` con gate: `openspec validate` OK **y** evidencia HITL en `tasks.md` (tareas `[x]` + `Implementation validated: Yes`), si no NO archiva. | [§18](#18-diseño-técnico-del-core), [§19](#19-cli-unificada-mazspec), [§28](#28-fase-7--implementación-agnóstica-de-herramienta) |
| C7 | **`openspec/config.yaml`:** el template por defecto trae `schema:` (+ `context:`/`rules:` comentados); `references:` es opcional (stores) y **no** aparece por defecto. | Fijar `schema: mazspec-flow` de forma **idempotente** (edición por líneas, preservando comentarios); no asumir `references:`. | [§5](#5-relación-con-openspec), [§35](#35-configuración) |
| C8 | **Flags no interactivos confirmados:** `openspec init --tools <t> --profile <core\|custom>`, `openspec archive -y` (+ `--skip-specs`, `--no-validate`, `--json`), `openspec validate <change>`, `openspec status --change <slug>`, `openspec instructions <artifact> --change <slug>`. | Envolver estos flags en el OpenSpec Adapter; aislar toda la integración con la CLI de OpenSpec en un solo paquete (`doctor` detecta drift). | [§18](#18-diseño-técnico-del-core) |
| C9 | **Build / distribución:** monorepo **npm workspaces + `tsc -b`** (TypeScript ESM/NodeNext); binario `mazspec` vía `npm link` en desarrollo. Paquetes del MVP: `cli, core, openspec, providers, schemas`. | `resolver, registry, cache, extensions` quedan **diferidos** (llegan con Packs/Skills). | [§18](#18-diseño-técnico-del-core), [§39](#39-distribución-del-ecosistema-y-empaquetado) |
| C10 | **`REQ-` no es nativo** de OpenSpec; `archive` **solo funde texto**. | La asignación/colisión de `REQ-` y la fusión por `REQ-` las implementa MazSpec envolviendo `archive` (post-MVP; el MVP asume **un change a la vez**). | [§5](#5-relación-con-openspec), [§32](#32-metadatos-auditoría-y-trazabilidad) |

**Regla al regenerar el MVP:** antes de dar por bueno un milestone, comprobar que su parte de esta
checklist se cumple (p. ej. M1 ⇒ C1–C4, C7, C9; M3 ⇒ C5, C6). El detalle de las pruebas del agente
y el manual de verificación humana están en [`MVP_TEMPLATE.md`](./MVP_TEMPLATE.md).
