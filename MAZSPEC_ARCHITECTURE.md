# MAZSPEC Architecture

**Versión:** 1.1 (Draft — reestructurado)

MazSpec es una plataforma corporativa construida **sobre** OpenSpec. Su objetivo
es estandarizar el desarrollo dirigido por especificaciones (SDD) dentro de una
organización, distribuyendo estándares, conocimiento, configuración y extensiones
versionadas **sin modificar el motor oficial**.

> Regla que resume todo el documento:
> **OpenSpec define el proceso · MazSpec aporta conocimiento y gobierno · las
> extensiones aportan capacidades · los Providers adaptan herramientas · los
> agentes ejecutan.**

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

**Parte II — Componentes**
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

**Parte III — Flujo de trabajo**
19. [CLI y comandos](#19-cli-y-comandos)
20. [Workflow SDD completo](#20-workflow-sdd-completo)
21. [Validación y Quality Gates](#21-validación-y-quality-gates)
22. [Metadatos y auditoría](#22-metadatos-y-auditoría)
23. [Ejemplo end-to-end](#23-ejemplo-end-to-end)

**Parte IV — Operación corporativa**
24. [Configuración](#24-configuración)
25. [Instalación y ciclo de vida](#25-instalación-y-ciclo-de-vida)
26. [Gobierno corporativo](#26-gobierno-corporativo)
27. [Seguridad y modelo de confianza](#27-seguridad-y-modelo-de-confianza)
28. [Distribución del ecosistema](#28-distribución-del-ecosistema)

**Parte V — Evolución**
29. [Roadmap](#29-roadmap)
30. [Decisiones arquitectónicas (ADRs)](#30-decisiones-arquitectónicas-adrs)

> **Nota de convenciones.** En este documento:
> - El archivo de configuración del proyecto es `openspec/config.yaml`.
> - Las referencias a extensiones usan la forma corta `nombre@versión` (p. ej.
>   `dotnet@1.2.0`); la forma estructurada (`id:` / `version:`) se usa solo en
>   los manifiestos.
> - *Pendiente de decisión:* unificar definitivamente el nombre del archivo de
>   config (`openspec/config.yaml` vs. `mazspec.yaml`) y el formato de
>   declaración de packs. Ver [§24](#24-configuración).

---

# Parte I — Visión y fundamentos

## 1. Introducción y propósito

Este documento describe la arquitectura funcional de **MazSpec** y sirve como
referencia para su diseño, implementación y evolución.

MazSpec **no pretende sustituir OpenSpec**. Proporciona una capa corporativa
reutilizable que permite distribuir estándares, conocimiento, configuraciones y
extensiones sin tocar el motor oficial. OpenSpec sigue siendo responsable del
workflow SDD; MazSpec prepara el entorno para que OpenSpec lo ejecute.

---

## 2. Visión y objetivos

**Visión.** MazSpec debe convertirse en la plataforma corporativa que usan los
equipos para trabajar con OpenSpec. El desarrollador no debería preocuparse por
instalar/configurar OpenSpec, mantener estándares, conocer la estructura
interna, instalar herramientas auxiliares ni localizar documentación técnica:
todo eso es responsabilidad de MazSpec. El desarrollador únicamente describe el
cambio que desea y usa el workflow estándar de OpenSpec.

**Objetivos.**

- **Mantener OpenSpec como motor.** OpenSpec es el único responsable del workflow
  SDD. MazSpec nunca implementará un motor alternativo ni hará un fork salvo
  necesidad extrema.
- **Distribución corporativa.** Distribuir una configuración común a todos los
  proyectos: configuración, Schemas, Packs, instrucciones, plantillas, Providers
  y futuras extensiones.
- **Reutilización.** El conocimiento no se duplica entre proyectos; se distribuye
  mediante Packs versionados. Los proyectos solo declaran qué Packs necesitan.
- **Compatibilidad.** Mantenerse compatible con futuras versiones de OpenSpec;
  adoptar sus nuevas capacidades antes de desarrollar soluciones propias.
- **Agnosticismo.** No depender de ningún proveedor de IA concreto (Claude,
  Codex, GitHub, Gemini, Cursor…). Toda integración con proveedores se implementa
  mediante extensiones.

---

## 3. Principios de diseño

Toda decisión técnica debe respetar estos principios:

- **OpenSpec First** — usar OpenSpec antes de implementar funcionalidad propia.
- **No Fork** — nunca modificar el Core de OpenSpec.
- **Plugin First** — toda funcionalidad nueva se implementa como extensión; no se
  modifica el núcleo si puede resolverse con un plugin.
- **Configuration over Code** — si un problema puede resolverse con configuración,
  Schemas, Templates o instrucciones, no se resuelve con código.
- **Version Everything** — todo versionado, especialmente Packs, Providers,
  Schemas y configuración.
- **Keep Core Small** — el núcleo contiene la mínima lógica posible; la
  inteligencia reside en las extensiones.

---

## 4. Qué es y qué NO es MazSpec

**Qué es.** Una plataforma corporativa sobre OpenSpec cuyas responsabilidades
son: instalar OpenSpec, preparar el entorno, distribuir configuración, instalar
extensiones, validar instalaciones, resolver dependencias, actualizar componentes
y ofrecer una CLI unificada.

MazSpec **no ejecuta** SDD: prepara el entorno para que OpenSpec lo haga.

**Qué NO es.** No es un sustituto ni un fork de OpenSpec, ni un motor SDD, ni un
framework de IA, ni un proveedor de LLM, ni un sistema de prompting. Tampoco
implementa Proposal, Apply ni Archive — esas responsabilidades son
exclusivamente de OpenSpec.

---

## 5. Relación con OpenSpec

La relación debe mantenerse claramente separada.

| OpenSpec es responsable de | MazSpec es responsable de |
|---|---|
| Workflow, Proposal, Review, Apply, Archive | CLI corporativa |
| Changes, Specs | Instalación y configuración |
| Custom Schemas | Resolución de Packs |
| Gestión y trazabilidad del cambio | Gestión de Providers y extensiones |
| | Validación, actualización, integración corporativa |

Toda llamada a Proposal, Apply o Archive se **delega** en OpenSpec. MazSpec nunca
sustituye estas operaciones.

---

## 6. Casos de uso y roles

- **Arquitecto** — configura la plataforma corporativa; publica Packs, Providers
  y nuevas versiones.
- **Desarrollador** — inicializa un proyecto; usa Proposal y Apply; actualiza
  componentes; no modifica la configuración corporativa.
- **Organización** — publica estándares comunes, versiona conocimiento, mantiene
  una única distribución corporativa y garantiza consistencia entre proyectos.

---

## 7. Conceptos fundamentales

Glosario único de los términos que se usan en el resto del documento.

| Concepto | Definición breve |
|---|---|
| **Extension** | Unidad de distribución del sistema. Modelo interno común a Packs, Providers, Schemas y MCPs. El Core solo conoce Extensiones (ver [§9](#9-modelo-de-extensiones)). |
| **Pack** | Paquete de conocimiento reutilizable (reglas, instrucciones, plantillas, docs, Skills) para un contexto concreto: .NET, DDD, seguridad, testing… ([§12](#12-packs)). |
| **Skill** | Unidad de conocimiento especializado consumible por un agente IA. Un Pack contiene varias Skills ([§13](#13-skills)). |
| **Provider** | Integración con una herramienta/agente externo (Claude Code, Codex CLI, GitHub…). Vive en el entorno local, nunca en el proyecto ([§14](#14-providers-y-adapters)). |
| **Schema** | Definición de estructura y validación de los documentos de OpenSpec. MazSpec usa el mecanismo de Custom Schemas de OpenSpec ([§15](#15-schemas)). |
| **MCP** | Integración con herramientas externas que amplían las capacidades de los agentes; se distribuye como extensión ([§16](#16-mcps)). |
| **Registry** | Catálogo lógico desde el que se obtienen extensiones (npm, GitHub Packages, registry corporativo…) ([§10](#10-registry-y-cache)). |
| **Cache Local** | Almacén local (`~/.mazspec/cache`) de extensiones descargadas; evita descargas repetidas ([§10](#10-registry-y-cache)). |
| **Resolver** | Núcleo operativo: lee la config, resuelve dependencias, carga extensiones, construye el contexto e invoca OpenSpec ([§11](#11-resolver)). |
| **Context** | Información preparada por MazSpec (conocimiento + reglas + Schema + recursos) que se entrega a OpenSpec/al agente ([§17](#17-construcción-y-resolución-de-contexto)). |

**Modelo público vs. modelo interno.** El desarrollador trabaja con conceptos
funcionales (Packs, Providers, Schemas, MCPs); internamente **todos** son
Extensiones con un campo `type`. El Core solo trabaja con Extensiones y nunca
implementa lógica específica por tipo. Esto mantiene una API pública sencilla y
un Core desacoplado.

---

## 8. Arquitectura general

MazSpec se organiza en **tres capas**:

```text
┌───────────────────────────────────────────────┐
│  Configuración de uso                          │
│  (proyecto: openspec/config.yaml · usuario ·   │
│   políticas corporativas)                      │
└───────────────────────────────────────────────┘
                     ↓ declara "qué necesita"
┌───────────────────────────────────────────────┐
│  Extensiones                                   │
│  Packs · Providers · Schemas · MCPs            │
│  (conocimiento versionado, fuera del proyecto) │
└───────────────────────────────────────────────┘
                     ↓ resueltas y cargadas por
┌───────────────────────────────────────────────┐
│  Core MazSpec                                  │
│  CLI · Resolver · Registry · Cache · Loader ·  │
│  OpenSpec Adapter · Provider Adapter           │
└───────────────────────────────────────────────┘
                     ↓ prepara entorno e invoca
                  OpenSpec  →  Provider  →  Agente IA
```

**Componentes del Core** (detalle técnico en [§18](#18-diseño-técnico-del-core)):

```text
CLI ──► Resolver ──► Registry ──► Cache ──► Extension Loader
                         │
                         ├──► OpenSpec Adapter ──► OpenSpec
                         └──► Provider Adapter ──► Agente IA
```

**Idea clave:** el proyecto declara **qué** necesita; MazSpec resuelve **cómo**
obtenerlo y prepara el entorno; OpenSpec ejecuta el workflow; el agente
implementa. El Core permanece pequeño y sin conocimiento de tecnologías
concretas.

---

# Parte II — Componentes

## 9. Modelo de extensiones

El sistema de extensiones es el principal mecanismo de ampliación. El Core nunca
implementa funcionalidad específica de un lenguaje, framework, proveedor o
herramienta: **toda** capacidad adicional se incorpora como extensión.

**Principios:** el Core no conoce tecnologías concretas; toda funcionalidad se
distribuye como extensión versionada; las extensiones son reutilizables entre
proyectos; el proyecto solo declara qué necesita; el conocimiento reside fuera del
proyecto; el Core solo resuelve y carga extensiones.

**Tipos iniciales:** Pack, Provider, Schema, MCP. Se pueden añadir nuevos tipos
sin modificar el Core.

### Estructura física de una extensión

```text
mazspec-extension/
    extension.yaml     # manifiesto (contrato)
    README.md
    LICENSE
    resources/         # knowledge/, rules/, instructions/, config/, docs/
    templates/
    scripts/           # opcionales; nunca se ejecutan de forma implícita
    docs/
```

No todas las carpetas son obligatorias; cada tipo usa solo lo que necesita.

### Manifiesto `extension.yaml`

Es el contrato entre la extensión y MazSpec:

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
  - ddd>=1.1.0
```

MazSpec nunca carga una extensión incompatible y resuelve automáticamente las
dependencias (`requires`) antes de preparar el entorno.

### Recursos y tipos de contenido

Una extensión puede aportar:

- **Knowledge** (`resources/knowledge/`) — información para construir el contexto.
- **Rules** (`resources/rules/`) — reglas de comportamiento del agente.
- **Instructions** (`resources/instructions/`) — forma de trabajar, restricciones,
  patrones recomendados.
- **Templates** (`templates/`) — plantillas reutilizables.
- **Docs** (`resources/docs/`) — documentación de referencia.
- **Config** (`resources/config/`) — configuración usada por MazSpec.
- **Scripts** (`scripts/`) — automatizaciones opcionales.

### Ejemplo de Pack

```text
@mazspec/pack-dotnet
pack-dotnet/
    extension.yaml
    resources/
        knowledge/  dotnet10.md, efcore.md
        rules/      coding-style.md, security.md
        templates/  feature.md
```

Al ejecutar `mazspec install dotnet`, MazSpec descarga el Pack, lo almacena en la
Cache Local, lo registra como disponible y el Resolver podrá cargarlo cuando sea
necesario.

**Principio final:** una extensión no es código del sistema; es conocimiento,
configuración o integración distribuida de forma versionada. El Core solo sabe
encontrarla, validarla, cargarla y proporcionarla al flujo. La inteligencia
permanece fuera del Core, y debe poder añadirse nuevos tipos de recursos sin
romper extensiones existentes.

---

## 10. Registry y Cache

Distribución y almacenamiento son responsabilidades **separadas** (ADR-006).

### Registry

Catálogo lógico desde el que se obtienen extensiones. Es un servicio lógico cuya
única responsabilidad es localizar y proporcionar una extensión; el Core no
depende de una implementación concreta.

- **Implementación inicial:** npm. Futuras: GitHub Packages, registry corporativo,
  servidor privado.
- Solo el **Resolver** interactúa con el Registry.
- La resolución de nombres es transparente: `mazspec install dotnet` resuelve
  internamente `@mazspec/pack-dotnet` sin que el usuario conozca el nombre real
  del paquete.

### Cache Local

Almacena las extensiones descargadas para evitar descargas repetidas. Nunca forma
parte del proyecto.

```text
~/.mazspec/cache/
    dotnet/1.2.0/
    security/2.0.0/
    provider-codex/1.0.0/
```

**Principios:** almacenar solo extensiones descargadas; mantener varias versiones
cuando haga falta; ser reutilizable entre proyectos; no depender del proyecto
actual. MazSpec descarga, reutiliza versiones existentes y elimina versiones
obsoletas cuando el usuario lo solicita.

---

## 11. Resolver

El Resolver es el **núcleo operativo** de MazSpec. Su responsabilidad es preparar
completamente el entorno antes de delegar en OpenSpec. Es el **único** componente
autorizado a acceder al Registry y a la Cache Local.

### Responsabilidades

Leer la configuración del proyecto · localizar los Packs declarados · resolver
dependencias · validar compatibilidad · consultar el Registry cuando sea
necesario · usar la Cache Local · cargar el Schema seleccionado · detectar
Providers · construir el contexto final · invocar OpenSpec.

### Proceso de resolución

```text
1. Leer configuración del proyecto (openspec/config.yaml)
2. Resolver las dependencias declaradas (packs + requires)
3. Buscar cada extensión en la Cache Local
4. Si no existe → solicitarla al Registry y almacenarla en Cache
5. Cargar la extensión (Extension Loader)
6. Resolver el Schema (mecanismo oficial de Custom Schemas de OpenSpec)
7. Detectar Providers instalados en el entorno local
8. Preparar el entorno temporal necesario para OpenSpec
9. Construir el contexto
10. Invocar OpenSpec
```

Si una dependencia no existe, el Resolver informa, ofrece instalarla
automáticamente o detiene la ejecución. Si hay varios Providers disponibles,
puede seleccionar el predeterminado, preguntar al usuario y recordar la elección.

**Principio de resolución:** el proyecto declara **qué necesita**; MazSpec
resuelve **cómo obtenerlo**. Toda la inteligencia de resolución reside en MazSpec
y en los Packs, nunca en el repositorio del proyecto. El Resolver nunca implementa
SDD: solo prepara el entorno.

---

## 12. Packs

Los Packs son paquetes de conocimiento reutilizable que adaptan el comportamiento
de MazSpec y OpenSpec a un contexto concreto (Desarrollo .NET, DDD, Seguridad,
Frontend Angular, Testing, DevOps…).

**Un Pack puede proporcionar:** conocimiento técnico, instrucciones para agentes,
convenciones de desarrollo, buenas prácticas, documentación de referencia,
plantillas y recursos auxiliares. Un Pack **nunca** ejecuta el workflow de
OpenSpec.

**Instalación** — vía CLI o vía configuración del proyecto:

```bash
mazspec install dotnet
```
```yaml
packs:
  - dotnet@1.2.0
  - security@2.0.0
```

**Ubicación** — en la Cache Local del usuario (`~/.mazspec/cache/dotnet/1.2.0/`),
nunca en el repositorio.

**Uso en el workflow** — al ejecutar `mazspec proposal` o `mazspec apply`, el
Resolver carga los Packs necesarios y prepara el contexto antes de invocar
OpenSpec.

**Versionado** — semántico (`dotnet@1.2.0`). Una versión concreta debe producir
siempre el mismo comportamiento (reproducibilidad).

---

## 13. Skills

Las Skills son conocimiento especializado reutilizable para agentes IA
(desarrollo .NET, DDD, seguridad, testing, frontend, bases de datos, DevOps…).

**Relación con Packs:** un Pack contiene varias Skills. Una Skill es una unidad de
conocimiento; un Pack distribuye varias capacidades relacionadas.

```text
pack-dotnet/
    skills/
        backend-dotnet
        efcore
        api-rest
        testing
```

**Principios:** reutilizables, versionadas, distribuibles mediante extensiones,
independientes del proveedor IA, sin depender de una herramienta concreta, y
evolucionables sin modificar el Core.

### Estructura recomendada

```text
skill/
    SKILL.md            # punto de entrada
    resources/
        examples/
        templates/
        references/
    scripts/
```

`SKILL.md` contiene objetivo, instrucciones, restricciones, conocimiento
necesario y comportamiento esperado:

```markdown
# Skill: development-dotnet
## Objetivo
Implementación backend .NET siguiendo arquitectura DDD.
## Reglas
- Usar CQRS
- Mantener dominio rico
- Aplicar convenciones corporativas
## Validaciones
Antes de implementar: analizar código existente, revisar arquitectura,
validar compatibilidad.
```

**Skills abiertas.** MazSpec no impone un formato propietario (ADR-004). Puede
consumir Skills de Packs oficiales, corporativos, extensiones externas o
repositorios internos. MazSpec no interpreta la inteligencia de una Skill; solo
proporciona ubicación, contenido, metadatos y versión. Cada Provider decide cómo
presentarla al agente (archivo de instrucciones, contexto inicial, system prompt,
carpeta de conocimiento, recurso MCP…). La Skill permanece igual; el Provider
adapta la presentación.

**Versionado y resolución.** Las Skills se versionan (`development-dotnet@1.2.0`).
El proyecto declara los Packs que las contienen; MazSpec resuelve
`Pack → Skills → Contexto del agente`.

**Restricciones.** Una Skill no debe modificar el Core, instalar software sin
autorización, contener secretos, depender de un agente concreto ni asumir una
estructura de proyecto concreta.

---

## 14. Providers y adapters

Los Providers son integraciones con herramientas o agentes externos (Claude Code,
Codex CLI, GitHub Coding Agent, futuros agentes IA). Adaptan MazSpec al entorno
donde se usa.

**Principios.** Son completamente independientes del Core; MazSpec nunca tiene
código específico de un proveedor (ADR-005, ADR-008). Pertenecen exclusivamente
al entorno local del usuario, nunca al proyecto:

```text
~/.mazspec/providers/
    claude/
    codex/
    github/
```

**Configuración.** Durante `mazspec init` el usuario selecciona qué Providers
configurar. MazSpec debe funcionar aunque no haya ningún Provider instalado, y
debe poder añadir nuevos Providers sin modificar el Core.

**Responsabilidad del Provider.** Adaptar la comunicación con la herramienta
externa, preparar sus archivos específicos si son necesarios y resolver
particularidades de integración. El Provider **nunca** modifica el workflow de
OpenSpec.

### Provider Adapter

Aísla a MazSpec del agente concreto. MazSpec no conoce cómo funciona cada agente;
usa un adapter que traduce contexto, configuración e instrucciones al formato
requerido por cada herramienta:

```text
MazSpec ──► Provider Adapter ──► Claude Code
MazSpec ──► Provider Adapter ──► Codex CLI
```

Añadir un nuevo agente nunca debe requerir modificar Core, Resolver, Workflow ni
CLI: solo crear un nuevo Provider.

---

## 15. Schemas

Los Schemas definen cómo se estructura y valida la información usada por OpenSpec.
MazSpec usa el sistema de Custom Schemas de OpenSpec; **no crea un sistema
paralelo**. OpenSpec sigue siendo la autoridad del workflow y no se reemplazan
`proposal.md`, `design.md` ni `tasks.md`.

**Un Schema define:** estructura de documentos, formato de cambios, reglas de
validación y plantillas. No contiene lógica de implementación.

### Estructura y manifiesto

```text
schema-enterprise/
    schema.yaml
    templates/     # proposal.md, design.md, tasks.md
    validators/    # architecture-validator, security-validator
    rules/
    examples/
```

```yaml
schema:
  id: enterprise
  version: 1.0.0
extends:
  - openspec-default
requirements:
  proposal: { required: true }
  design:   { required: true }
  tasks:    { required: true }
compatibility:
  openspec: ">=1.0"
```

### Herencia y campos adicionales

Un Schema puede **extender** otro para no duplicar definiciones:

```text
OpenSpec Schema  +  Reglas corporativas  =  Enterprise Schema
```

Y añadir campos obligatorios:

```yaml
proposal:
  required_fields:
    - business_owner
    - impact_analysis
```

→ obliga a que `proposal.md` incluya secciones `## Business Owner` y
`## Impact Analysis`.

**Validadores personalizados** (nomenclatura, estructura, reglas técnicas,
compliance) pueden distribuirse como extensión (`@empresa/security-validator`).

**Templates.** Un Schema puede aportar plantillas de documentos; no sustituyen a
OpenSpec, solo ayudan a generar documentación consistente.

**Versionado, distribución y resolución.** Los Schemas se versionan
(`enterprise-schema@1.2.0`) y se distribuyen como extensiones
(`@empresa/schema-enterprise`) desde npm, registry corporativo o repositorio
interno. Al resolver, MazSpec busca el Schema, valida compatibilidad, carga reglas
y aplica validadores. Si no hay compatibilidad → *Schema incompatible*.

**Regla:** OpenSpec define el estándar; la empresa define sus extensiones;
MazSpec las aplica.

---

## 16. MCPs

Los MCPs son integraciones con herramientas externas que amplían las capacidades
de los agentes (Playwright, bases de datos, APIs internas, herramientas
corporativas, sistemas de documentación…).

Se incorporan con el **mismo mecanismo de extensiones**:

```bash
mazspec install playwright
```

Un MCP solo proporciona una integración externa; MazSpec no implementa lógica
específica para ninguno. El sistema debe permitir añadir nuevos MCPs sin modificar
Core, CLI, Resolver ni Workflow.

---

## 17. Construcción y resolución de contexto

Define cómo MazSpec prepara la información que estará disponible para OpenSpec y
los agentes. **MazSpec no sustituye el modelo de contexto de OpenSpec**: solo
prepara los recursos necesarios antes de delegar, y no toma decisiones técnicas
(las toma el agente usando OpenSpec).

### Flujo

Al ejecutar `mazspec proposal`, MazSpec: (1) lee la configuración; (2) resuelve
los Packs; (3) carga los recursos necesarios; (4) prepara el contexto; (5) invoca
OpenSpec.

Cuando se carga un Pack (`dotnet@1.2.0`), MazSpec localiza
`~/.mazspec/cache/dotnet/1.2.0`, carga sus recursos (`knowledge/`, `rules/`,
`templates/`) y los incorpora al contexto disponible.

### Fuentes de contexto

Configuración del proyecto · Schema de OpenSpec · Packs instalados · Provider ·
documentación del proyecto · configuración local.

### Orden de carga y prioridad

Para evitar conflictos se establece un orden determinista (las fuentes superiores
prevalecen):

```text
1. Reglas del sistema / configuración del sistema
2. Configuración del proyecto
3. Schema OpenSpec
4. Packs MazSpec
5. Recursos del Provider
6. Contexto específico del cambio
7. Conocimiento general del agente
```

Cuando varias Skills aportan información, la prioridad es:

```text
Reglas corporativas → Skills obligatorias → Skills del proyecto →
Skills personales → Conocimiento general del agente
```

> **Pendiente (fuera de alcance de esta reestructuración):** especificar el
> formato concreto del contexto y la **semántica de mezcla** cuando dos fuentes
> del mismo nivel entran en conflicto (aquí solo se define el *orden*, no cómo se
> combinan reglas contradictorias).

---

## 18. Diseño técnico del Core

Arquitectura interna orientada a bajo acoplamiento, extensibilidad, testabilidad,
independencia tecnológica y evolución a largo plazo.

**Lenguaje:** TypeScript + Node.js (ADR-009) — ecosistema npm, distribución
sencilla, buen soporte para CLI y plugins, multiplataforma (Windows, Linux,
macOS).

### Estructura del repositorio

```text
mazspec/
    packages/
        cli/         core/       resolver/    registry/
        cache/       extensions/ providers/   openspec/   schemas/
    tests/
    docs/
    package.json
```

### Paquetes y responsabilidades

| Paquete | Responsabilidad | No debe conocer |
|---|---|---|
| **CLI** | Interpretar comandos, validar argumentos, invocar servicios del Core. Sin lógica de negocio. | — |
| **Core** | Modelos y contratos: `Extension`, `Pack`, `Provider`, `Schema`, `MCP`, `Configuration`, `Context`. Trabaja con interfaces. | Implementaciones concretas |
| **Resolver** | Cerebro operativo (ver [§11](#11-resolver)). | Claude, Codex, GitHub, tecnologías concretas |
| **Registry** | Abstraer el origen de extensiones. | — |
| **Cache** | Almacenamiento local (`~/.mazspec/cache`). | — |
| **Extension Loader** | Leer `extension.yaml`, validar manifiesto y compatibilidad, registrar recursos. No interpreta contenido. | — |
| **OpenSpec Adapter** | Convertir *Contexto MazSpec* → *Entrada OpenSpec*. Aísla la integración. | — |
| **Provider Adapter** | Adaptar la ejecución a Claude/Codex/GitHub/futuros. | — |

Interfaces conceptuales:

```typescript
interface Extension {
  id: string;
  version: string;
  type: ExtensionType;
}

interface ExtensionRegistry {
  find(id: string): Promise<Extension>;
  download(id: string, version: string): Promise<void>;
}
```

Implementaciones futuras del Registry: `NpmRegistry`, `GitRegistry`,
`CorporateRegistry`. Cambiar el origen no debe afectar al Core; si OpenSpec cambia
internamente, solo debe cambiar el OpenSpec Adapter.

### Flujo interno de una ejecución (`mazspec proposal`)

```text
1. CLI recibe comando
2. Carga configuración
3. Resolver analiza dependencias
4. Registry proporciona extensiones
5. Cache almacena/recupera recursos
6. Extension Loader carga recursos
7. Context Builder prepara información
8. OpenSpec Adapter ejecuta Proposal
9. Provider comunica con el agente
```

### Testing

- **Unitarias:** Resolver, Cache, Registry, Loader.
- **Integración:** instalación completa, resolución de extensiones, ejecución
  OpenSpec.
- **End-to-end:** `mazspec init` → `mazspec install` → `mazspec proposal`.

**Principios técnicos finales:** Core pequeño, estable, extensible, independiente
de proveedores, basado en contratos y sin conocimiento específico de tecnologías.
La evolución se produce mediante extensiones, no modificando el Core.

---

# Parte III — Flujo de trabajo

## 19. CLI y comandos

MazSpec ofrece una **única** interfaz de línea de comandos. El desarrollador
nunca ejecuta OpenSpec directamente: MazSpec es el punto de entrada oficial para
inicializar proyectos, preparar el entorno, gestionar dependencias, instalar
conocimiento, ejecutar el workflow SDD y delegar la ejecución en OpenSpec.

**Principios:** un único punto de entrada; una única responsabilidad por comando;
compatibilidad con OpenSpec; ocultar la complejidad interna; evitar
configuraciones manuales innecesarias; extensible sin modificar el Core. Toda
nueva funcionalidad se implementa como extensión antes que como nuevo comando, y
la compatibilidad con OpenSpec siempre tiene prioridad. Internamente MazSpec
decide cuándo invocar OpenSpec y cuándo ejecutar funcionalidad propia; el usuario
nunca necesita conocer la diferencia.

### Comandos

```bash
mazspec init        # inicializar proyecto (una vez por proyecto)
mazspec install     # instalar/resolver componentes
mazspec proposal    # fase Proposal (delega en OpenSpec)
mazspec apply       # fase Apply (delega en OpenSpec)
mazspec archive     # fase Archive (delega en OpenSpec)
mazspec doctor      # diagnosticar el entorno (solo lectura)
mazspec explore     # analizar un proyecto existente (solo lectura)
mazspec update      # actualizar componentes (requiere confirmación)
mazspec list        # mostrar componentes instalados (solo lectura)
```

Todos disponen de ayuda integrada (`mazspec --help`, `mazspec proposal --help`…).

| Comando | Qué hace |
|---|---|
| **init** | Comprueba/instala OpenSpec, crea la estructura oficial y `openspec/config.yaml`, detecta y permite seleccionar Providers, ejecuta su scaffolding y deja el proyecto listo. |
| **install** | Único mecanismo para instalar cualquier extensible (Packs, Providers, Schemas, MCPs). Modo automático (lee la config e instala lo declarado, resolviendo dependencias) o explícito (`mazspec install dotnet`). No modifica el proyecto sin conocimiento del usuario. |
| **proposal / apply / archive** | Preparan el entorno y delegan la fase correspondiente en OpenSpec (ver [§20](#20-workflow-sdd-completo)). |
| **doctor** | Comprueba instalación/versión de OpenSpec, estructura, `config.yaml`, Schema, Packs, compatibilidad, Providers y dependencias. Nunca instala ni modifica. |
| **explore** | Detecta lenguaje, framework, arquitectura, estructura, gestor de dependencias y tecnologías; recomienda Packs compatibles. Nunca instala automáticamente ni modifica el proyecto. |
| **update** | Comprueba versiones compatibles más recientes. Nunca automático; requiere confirmación; nunca instala versiones incompatibles. |
| **list** | Muestra nombre, versión, origen y estado (`list packs\|schemas\|providers\|mcps`, `--verbose`). Solo lectura. |

### Estructura inicial generada por `init`

```text
proyecto/
    openspec/
        config.yaml
        schemas/
    changes/
    specs/
    AGENTS.md
```

Los Providers pueden generar archivos adicionales (scaffolding propio); MazSpec no
los conoce. Su configuración pertenece exclusivamente al entorno local.

---

## 20. Workflow SDD completo

MazSpec mantiene **exactamente** el workflow oficial de OpenSpec. El Core nunca lo
modifica; solo prepara el entorno antes de delegar.

### Fases

```text
Explore → Proposal → Review → Apply → Validation → Archive
```

Workflow oficial de OpenSpec (nunca alterado):

```text
Proposal → Review → Apply → Archive
```

### Flujo completo

```text
Usuario
  → mazspec proposal
      → Leer configuración → Resolver Packs → Resolver Schema
      → Resolver dependencias → Detectar Provider → Preparar entorno
      → Invocar OpenSpec Proposal → Generar documentación
  → Review (equipo)
  → mazspec apply
      → Preparar entorno → Invocar OpenSpec Apply → Implementación → Validación
  → mazspec archive
      → Invocar OpenSpec Archive
```

### Principios del workflow

Las especificaciones son la fuente de verdad · no se escribe código antes de
revisar el cambio · las decisiones técnicas quedan documentadas · la
implementación deriva de una propuesta aprobada · el conocimiento usado es
trazable.

### Fases en detalle

- **Explore.** Entender el estado actual antes de proponer: estructura del
  proyecto, especificaciones existentes, código, conocimiento disponible y
  restricciones corporativas. Resultado: información suficiente para una propuesta
  consistente.

- **Proposal.** A partir de una intención funcional (p. ej. *"Añadir
  autenticación multifactor"*), MazSpec carga configuración, resuelve Skills/Packs,
  prepara el contexto e invoca OpenSpec, que genera la documentación del cambio.
  Nunca se modifica código en esta fase.

  ```text
  changes/add-mfa/
      proposal.md   # qué se quiere cambiar, por qué, alcance. Sin código.
      design.md     # decisiones técnicas, alternativas, impacto.
      tasks.md      # descomposición ejecutable de la implementación.
      specs/        # spec deltas: cómo cambian los requisitos.
  ```

  *Spec delta* — antes: "Usuario inicia sesión"; después: "Usuario puede mantener
  sesión activa durante 30 días".

- **Review.** Revisión **humana**. El equipo revisa/modifica propuesta, diseño,
  tareas y especificaciones, o pide una nueva propuesta. MazSpec no interviene; la
  decisión de continuar es exclusiva del equipo.

- **Apply.** Requiere una propuesta generada, revisada y aprobada (MazSpec nunca
  valida automáticamente el contenido funcional; la aprobación pertenece a
  Review). MazSpec valida config, resuelve Packs/Schema/dependencias, detecta
  Provider, prepara entorno y contexto, y ejecuta `openspec apply`. OpenSpec y el
  agente implementan el cambio, modifican código, siguen las tareas y mantienen la
  trazabilidad. **MazSpec nunca escribe código, decide arquitectura ni sustituye
  al agente.**

- **Validation.** Comprueba que la implementación cumple la especificación:
  compilación, tests, validaciones arquitectónicas, revisión de reglas. Se deriva
  de Specs, Tasks y Skills aplicables (ver [§21](#21-validación-y-quality-gates)).

- **Archive.** MazSpec prepara el entorno e invoca OpenSpec Archive, que archiva
  el cambio, actualiza las especificaciones y conserva la trazabilidad.

**Trazabilidad completa.** Cada cambio permite conocer qué se pidió, qué
decisiones se tomaron, qué tareas se realizaron, qué conocimiento y qué versiones
de Skills participaron y qué agente ejecutó la implementación (ver
[§22](#22-metadatos-y-auditoría)).

**Regla fundamental:** *Primero especificar · después diseñar · después
implementar · finalmente archivar.* MazSpec añade conocimiento y gobierno;
OpenSpec mantiene el ciclo SDD; el agente ejecuta.

---

## 21. Validación y Quality Gates

Los Quality Gates garantizan que un cambio cumple las condiciones necesarias antes
de avanzar: detectan errores antes de implementar, mantienen consistencia,
aplican políticas corporativas y aseguran trazabilidad.

**Principios:** ejecutarse antes de fases críticas, ser reproducibles, estar
versionados, derivarse de reglas conocidas y no depender de decisiones manuales.

### Gates a lo largo del flujo

```text
Proposal → [Validation Gate] → Apply → [Implementation Validation] → Archive → [Archive Gate]
```

- **Proposal Validation Gate** (antes de `apply`). Comprueba: existen
  `proposal.md`, `design.md`, `tasks.md`; los spec deltas son válidos; el Schema
  es compatible; las dependencias están resueltas. Estados posibles: `VALID` /
  `WARNING` / `BLOCKED`.

- **Validación de Schema.** Los documentos cumplen el Schema activo (estructura,
  campos obligatorios, formato, reglas). El Schema es la autoridad; no se crea una
  validación paralela.

- **Validación de Skills.** El conocimiento requerido está disponible (existencia,
  versión, compatibilidad). Si falta una Skill crítica → `BLOCKED · Missing skill:
  security@2.0.0`.

- **Validación de políticas corporativas.** Bloquea Providers no autorizados,
  Schemas no aprobados, Packs externos, versiones antiguas:

  ```yaml
  policy:
    required:  { provider: claude }
    forbidden: { packs: [experimental-pack] }
  ```

- **Implementation Gate** (antes de Apply). Debe existir: Proposal aprobada,
  Design revisado, Tasks completas, contexto resuelto, Provider disponible →
  `Ready to Apply`.

- **Validación durante Apply.** Compilación, tests, validaciones arquitectónicas,
  análisis estático. Se deriva de Tasks, Rules, Skills y configuración del
  proyecto.

- **Archive Gate.** Antes de archivar: implementación terminada, validaciones
  ejecutadas, tareas completadas, estado correcto.

### Sistema de reglas y validadores

Las reglas forman parte del **conocimiento versionado** (p. ej.
`security/rules/no-secrets.md`), no están ocultas en el Core. Se pueden añadir
validadores como extensión (`@empresa/security-validator`) para seguridad,
arquitectura, compliance, calidad o rendimiento.

Toda validación produce un resultado estructurado:

```yaml
validation:
  status: success
  checks:
    - { name: schema,   result: passed }
    - { name: security, result: passed }
```

**Principio:** un cambio solo avanza cuando el conocimiento está disponible, la
propuesta es correcta, las políticas se cumplen y el entorno está preparado.

---

## 22. Metadatos y auditoría

Cada cambio lleva metadatos que garantizan trazabilidad, reproducibilidad,
auditoría, análisis histórico y control corporativo. Deben permitir responder:
quién creó el cambio, cuándo, con qué versión de MazSpec y OpenSpec, qué Skills
estaban activas, qué Provider lo ejecutó y qué extensiones se usaron.

### Archivo `metadata.yaml`

Ubicado junto al cambio:

```text
changes/change-id/
    proposal.md  design.md  tasks.md  specs/  metadata.yaml
```

```yaml
change:
  id: add-remember-me
  created: 2026-07-09T10:30:00
  status: proposed
mazspec:  { version: 1.0.0 }
openspec: { version: 1.2.0 }
provider: { name: claude, version: 1.0.0 }
skills:
  - { id: development-dotnet, version: 1.2.0 }
  - { id: security,           version: 2.0.1 }
schema:   { id: enterprise, version: 1.0.0 }
project:
  name: Inventario
  technology: [dotnet, sqlserver]
```

### Estados y transiciones

```text
proposed → approved → applying → completed → archived
```

### Información de ejecución y métricas

```yaml
execution:
  started:  2026-07-09T11:00:00
  finished: 2026-07-09T11:25:00
  duration: 25m
metrics:
  tokens: { input: 50000, output: 12000 }   # dependen del Provider
```

MazSpec define el contrato; las métricas dependen del Provider.

### Auditoría de Skills y extensiones

```yaml
skills:
  loaded: [development-dotnet@1.2.0, clean-architecture@1.1.0]
extensions:
  - pack-dotnet@1.2.0
  - schema-enterprise@1.0.0
  - provider-claude@1.0.0
```

Permite reproducir *"¿por qué el agente tomó esta decisión?"*.

### Integración con Git y auditoría corporativa

MazSpec **no depende de Git** (puede funcionar sin él). Cuando Git existe,
complementa la auditoría con commit, branch, autor y diff; cuando no, el metadata
sigue dando trazabilidad básica. En entornos empresariales puede existir un
registro centralizado (*MazSpec Audit Registry*) que reciba cambios, versiones,
extensiones y métricas.

**Privacidad.** Los metadatos nunca almacenan código fuente, secretos ni
información sensible; solo lo necesario para trazabilidad.

**Principio:** cada cambio debe ser explicable — qué cambió, por qué, cómo se
diseñó, qué conocimiento se usó, quién lo ejecutó y con qué versión. MazSpec
convierte el desarrollo asistido por IA en un proceso auditable y reproducible.

---

## 23. Ejemplo end-to-end

Equipo que desarrolla con conocimiento corporativo versionado.

**1. Estándares corporativos publicados.** La empresa mantiene en su Registry:

```text
@empresa/dotnet-pack@2.0.0          # arquitectura, convenciones .NET, patrones, testing
@empresa/security-pack@1.5.0        # reglas de seguridad, validadores, restricciones
@empresa/architecture-schema@1.0.0  # estructura documental, requisitos de diseño
```

**2. Inicialización.** El repositorio contiene solo `openspec/config.yaml`:

```yaml
packs:
  - "@empresa/dotnet-pack@2.0.0"
  - "@empresa/security-pack@1.5.0"
schema: "@empresa/architecture-schema@1.0.0"
```

Sin Skills copiadas, sin Providers, sin herramientas IA, sin configuración
personal.

**3. Preparación del entorno.** MazSpec lee la config, resuelve dependencias,
consulta el Registry, descarga extensiones, las guarda en Cache y carga las Skills
disponibles → `~/.mazspec/cache/{dotnet-pack@2.0.0, security-pack@1.5.0}`.

**4. Propuesta** (*"Añadir autenticación multifactor"*). MazSpec prepara contexto,
Skills aplicables, reglas corporativas y Schema activo; OpenSpec genera
`changes/add-mfa/{proposal,design,tasks}.md` + `specs/`. El agente recibe
**contexto gobernado**, no conocimiento genérico.

**5. Quality Gates antes de implementar.**

```text
✓ Proposal válida  ✓ Design completo  ✓ Tasks definidas
✓ Schema correcto  ✓ Security Pack disponible   → READY TO APPLY
```

**6. Implementación.** `MazSpec → OpenSpec → Provider → Agente IA`. El agente
modifica código, implementa tareas y aplica el diseño. MazSpec no toca código.

**7. Validación posterior.** Compilación, tests, reglas de seguridad, validaciones
arquitectónicas → *Implementation completed*.

**8. Auditoría.** Se genera `metadata.yaml` (skills, provider, estado) → se sabe
qué se hizo, con qué conocimiento, con qué agente y versiones.

**9. Archive.** OpenSpec Archive almacena el cambio en `changes/archive/add-mfa/`.

**10. Nuevo desarrollador.** Se incorpora, obtiene el proyecto y ejecuta la
preparación del entorno; MazSpec reconstruye el contexto correcto sin
configuración manual de Skills, reglas, herramientas ni estándares.

**Resultado:** `Empresa → Conocimiento versionado → Proyecto → MazSpec →
OpenSpec → Agente IA → Código`. El objetivo no es sustituir al agente, sino
garantizar que **cualquier** agente trabaje con el conocimiento, las reglas, la
versión y el contexto correctos, permitiendo desarrollo asistido por IA a escala
empresarial.

---

# Parte IV — Operación corporativa

## 24. Configuración

La configuración debe ser **declarativa, versionable, sencilla**, sin secretos,
sin configuración personal y sin depender del Provider. Su única responsabilidad
es declarar las **dependencias funcionales** del desarrollo; no declara cómo
construir el contexto (eso es responsabilidad del Resolver).

> **Decisión pendiente de unificar.** El documento original usa dos ubicaciones
> (`openspec/config.yaml` y `mazspec.yaml`) y dos formas de declarar packs (corta
> `dotnet@1.2.0` y estructurada `id:`/`version:`). Aquí se adopta como **canónico**
> `openspec/config.yaml` + forma corta, pero conviene cerrar esta decisión
> formalmente en un ADR.

### Niveles de configuración

| Nivel | Ubicación | Contiene | ¿Versionado? |
|---|---|---|---|
| **Corporativo** | Registry corporativo | Packs obligatorios, políticas, Schemas aprobados | Sí (central) |
| **Proyecto** | `openspec/config.yaml` | Packs requeridos, Schema, referencias de versiones | Sí |
| **Usuario** | `~/.mazspec/config.yaml` | Preferencias, Cache, Providers, config local | No |

### Archivo de proyecto (canónico)

```yaml
project:
  name: inventario
schema: enterprise            # o "@empresa/architecture-schema@1.0.0"
packs:
  - dotnet@2.0.0
  - security@1.5.0
```

La config del proyecto **nunca** contiene referencias a proveedores de IA, IDEs,
herramientas locales, instrucciones individuales, templates, prompts ni rutas
físicas: eso pertenece a la implementación de los Packs y al entorno local. El
objetivo es un archivo pequeño, estable y fácil de mantener.

Las Skills **no se copian** al proyecto: el proyecto declara los Packs que las
contienen y MazSpec resuelve `Pack → Skills → Contexto`.

### Versionado y reproducibilidad

Versión exacta (recomendado en proyectos críticos) o rango:

```yaml
packs:
  - dotnet@1.2.0      # exacta
  - dotnet:^1.2       # rango
```

Dos desarrolladores con la misma config obtienen el mismo conocimiento, versión y
comportamiento.

### Políticas, Registry, Schemas y Providers

```yaml
policies:
  security:            { required: true }
  external_extensions: { allowed: false }
registries:
  - { name: corporate, type: npm, scope: "@empresa" }
schemas:
  default: { id: enterprise, version: 1.0.0 }
providers:
  allowed: [claude, codex]     # los Providers NO pertenecen al proyecto;
                               # solo se declaran restricciones. Instalación en
                               # ~/.mazspec/providers
mcps:
  allowed: [github, database, documentation]   # futuro: solo declara capacidades
```

### Resolución de configuración

```text
Configuración corporativa → Configuración proyecto →
Configuración usuario → Valores por defecto
```

Las capas superiores pueden **restringir** las inferiores. Ejemplo de conflicto:
si el proyecto pone `security.required: false` pero la empresa exige
`security.required: true` → `BLOCKED · Corporate policy overrides project
configuration`.

**Principio:** la configuración define qué conocimiento y versiones usar, qué
reglas aplicar y qué restricciones existen; **nunca** define cómo trabaja un
agente concreto. El proyecto declara intención; MazSpec resuelve el entorno.

---

## 25. Instalación y ciclo de vida

Define cómo se instalan, actualizan y mantienen los componentes durante toda la
vida del proyecto, garantizando reproducibilidad, trazabilidad, control de
versiones e independencia del proveedor IA.

### Separación Proyecto vs. Usuario

| Proyecto (repositorio, versionado) | Usuario (entorno local) |
|---|---|
| `openspec/config.yaml` | `~/.mazspec/cache/` |
| `specs/`, `changes/` | `~/.mazspec/providers/` |
| Referencias de versiones | `~/.mazspec/config/` |

**Principio:** un desarrollador nuevo debe poder clonar el proyecto y ejecutar
`mazspec install` sin configuración manual.

### Ciclo de instalación (`mazspec install`)

```text
Leer config.yaml → Detectar Packs requeridos → Consultar Registry →
Resolver versiones → Descargar extensiones → Guardar en Cache Local →
Marcar como disponibles
```

### Actualización (`mazspec update`)

Nunca automática; requiere confirmación; respeta compatibilidad; mantiene
trazabilidad. MazSpec nunca instala una versión incompatible.

```text
Nueva versión disponible · dotnet · 1.2.0 → 1.3.0 · ¿Actualizar? [y/N]
```

### Actualización de conocimiento

Un Pack puede evolucionar (`security@2.0.0 → 2.1.0`) añadiendo reglas, patrones o
documentación. Los equipos mejoran sus estándares actualizando Packs **sin
cambiar el código** del proyecto.

### Migraciones

Un cambio incompatible (`security 2.x → 3.x`) exige una nueva versión mayor y la
extensión debe documentar cambios incompatibles, migraciones necesarias y pasos
recomendados.

### Limpieza del entorno

Un futuro `mazspec clean` podrá eliminar versiones antiguas, cache no utilizada y
extensiones obsoletas. La limpieza nunca debe afectar a proyectos existentes.

---

## 26. Gobierno corporativo

Mecanismos para usar MazSpec en organizaciones con múltiples equipos, proyectos y
estándares comunes: centralizar conocimiento técnico, reglas de desarrollo,
estándares de arquitectura, configuraciones comunes e integraciones aprobadas.

**Principios de gobierno.** Los estándares no dependen del desarrollador; las
reglas críticas están versionadas; el conocimiento se distribuye como extensiones;
los proyectos consumen configuración aprobada; los equipos evolucionan de forma
controlada; se evitan configuraciones manuales inconsistentes.

### Distribución y Registry corporativos

Una organización mantiene sus extensiones internas
(`@empresa/pack-dotnet`, `@empresa/pack-security`, `@empresa/schema-enterprise`)
con estándares internos, arquitectura recomendada, reglas de seguridad,
convenciones, patrones aprobados y documentación. MazSpec puede usar Registry
público, privado o corporativo; el proyecto no conoce la infraestructura del
Registry (lo resuelve el Resolver).

### Packs obligatorios y políticas

```yaml
mandatory:
  packs: [security@2.0.0, coding-standard@1.5.0]
policy:
  schema: { required: enterprise }
  packs:  { required: [security, architecture] }
providers:
  allowed: [codex, claude]
```

Al ejecutar `mazspec install`, MazSpec comprueba que los Packs obligatorios están
disponibles. Estos no los gestiona cada desarrollador: son política corporativa.

### Control de versiones y auditoría

Cada proyecto controla su evolución (un proyecto puede fijar `security@2.0.1` y
otro `security@3.0.0`); la empresa controla las versiones disponibles. MazSpec
puede registrar extensión, versión, fecha, usuario, proyecto y cambios aplicados.

### Niveles de configuración corporativa

- **Empresa** — políticas, Packs/Schemas corporativos, Registry privado.
- **Proyecto** — configuración OpenSpec, referencias de versiones,
  especificaciones.
- **Usuario** — Cache Local, Providers instalados, preferencias personales.

**Principio:** la empresa controla los estándares sin impedir que los proyectos
evolucionen.

---

## 27. Seguridad y modelo de confianza

MazSpec debe garantizar que las extensiones son confiables, las configuraciones
están controladas, el conocimiento aplicado es trazable y las integraciones
externas son seguras.

**Principios.** Ninguna extensión se asume confiable por defecto; toda extensión
está identificada y versionada; su origen debe poder verificarse; las acciones
sensibles requieren autorización; la configuración corporativa prevalece sobre las
preferencias individuales; la seguridad está integrada en la arquitectura.

### Modelo de confianza

Niveles: **Oficial** (`@mazspec/*`), **Corporativa** (`@empresa/*`), **Externa**
(`@community/*`). La organización decide qué niveles acepta:

```yaml
security:
  allowed_sources: [official, corporate]
```

### Firmas de extensiones (futuro)

Una extensión podrá incluir `signature.json` junto a `extension.yaml` para validar
autor, origen e integridad. MazSpec debe poder validar firmas sin depender de un
Registry concreto.

### Ejecución de scripts

Las extensiones pueden contener scripts (`scripts/setup.sh`), pero su ejecución
**nunca** es implícita:

```yaml
security:
  allow_scripts: false
```

```text
La extensión dotnet requiere ejecutar: scripts/install-tools.sh · ¿Autorizar? [y/N]
```

### Protección de secretos y del contexto

MazSpec nunca almacena secretos, incluye credenciales en el contexto, genera
archivos con información sensible ni envía secretos a proveedores IA. Debe permitir
limitar la información enviada al agente y excluir archivos sensibles:

```yaml
context:
  exclude:
    - secrets/
    - "*.key"
    - appsettings.production.json
```

Las políticas de seguridad pueden distribuirse como Packs corporativos
(`security-pack/rules/secrets.md`).

### Seguridad de Providers y aislamiento del Core

Un Provider no debe tener acceso ilimitado por defecto; una política puede limitar
Providers permitidos, herramientas, permisos y configuración obligatoria. Una
extensión **nunca** puede modificar el Core, la configuración global ni otras
extensiones: aporta recursos, configuración e integración, pero no modifica la
plataforma.

### Auditoría de seguridad

Se pueden registrar eventos relevantes (instalación/actualización de extensiones,
ejecución de scripts, cambios de configuración, Provider usado):

```yaml
Evento: Extension installed
Extension: security@2.0.1
Origen: company-registry
Usuario: developer
Fecha: 2026-07-09
```

**Regla final de seguridad:** *nada se ejecuta sin ser conocido · nada se
distribuye sin estar versionado · nada crítico depende de configuración manual.*
MazSpec permite velocidad de desarrollo manteniendo control corporativo.

---

## 28. Distribución del ecosistema

Cómo se distribuye MazSpec y dónde vive cada elemento, para permitir instalación
sencilla, evolución independiente, distribución corporativa y separación de
responsabilidades. Tres niveles: **Core → Extensiones → Configuración de uso**.

### Distribución del Core

```bash
npm install -g mazspec
```

La instalación global contiene CLI, Core, Resolver, Registry adapters, Cache
manager e integración OpenSpec. El Core evoluciona independientemente de las
extensiones.

### Paquetes npm

```text
mazspec                          # paquete principal (CLI + Core)
@mazspec/pack-dotnet             # oficiales
@mazspec/schema-enterprise
@mazspec/provider-claude
@empresa/security-pack           # corporativos
@empresa/architecture-pack
```

### Estructura del entorno de usuario

```text
~/.mazspec/
    cache/       # extensiones descargadas
    providers/   # integraciones instaladas localmente
    config/      # configuración personal
    logs/        # ejecución y auditoría
    registry/    # orígenes disponibles
```

### Estructura del proyecto

```text
proyecto/
    openspec/
        config.yaml
        specs/
        changes/
```

Contiene especificaciones, cambios, referencias de versiones y configuración
mínima. **No** contiene Packs, Skills instaladas, Providers, Cache ni
configuración personal.

### Estructura corporativa

Un Registry corporativo mantiene packs, skills, schemas y providers: los
estándares, reglas y conocimiento aprobado de la empresa.

### Sincronización de equipos

El repositorio versiona `openspec/config.yaml` con las versiones; un nuevo
desarrollador ejecuta `mazspec install` y obtiene el mismo conocimiento, versión y
comportamiento.

### Evolución y compatibilidad

Core, Extensiones, Schemas y Providers evolucionan de forma independiente
(`mazspec@version`, `pack@version`, `schema@version`, `provider@version`). Cada
extensión declara compatibilidad (`compatibility.mazspec: ">=1.0"`) y MazSpec
valida antes de cargar.

**Principio:** *Core estable · conocimiento externo · proyecto versionado ·
usuario configurable · empresa gobernable.* MazSpec debe evolucionar durante años
sin convertir el repositorio del proyecto en un almacén de configuración o
conocimiento.

---

# Parte V — Evolución

## 29. Roadmap

Evolución progresiva desde una primera versión funcional hasta una plataforma
corporativa completa, priorizando valor temprano, bajo riesgo, arquitectura
preparada para el futuro y validación progresiva.

| Fase | Objetivo | Alcance principal |
|---|---|---|
| **1. Core inicial** | Núcleo mínimo funcional | CLI básica, config de proyecto, Extension Manifest + Loader, Cache Local, integración básica OpenSpec. Comandos `init`, `proposal`, `apply`. |
| **2. Sistema de extensiones** | Distribuir conocimiento externamente | Extension Model, Registry Adapter, instalación, versionado, dependencias. `mazspec install dotnet`. |
| **3. Sistema de Skills** | Conocimiento especializado para agentes | Carga de Skills, resolución de versiones, integración con Packs, construcción de contexto. |
| **4. Integración completa OpenSpec** | Cubrir todo el workflow | Proposal, Design, Tasks, Validation, Apply, Archive. |
| **5. Providers** | Independencia de herramientas IA | Provider Interface + Loader, adapters iniciales (Claude, Codex, GitHub). Mismo proyecto con distintos agentes. |
| **6. Gobierno corporativo** | Uso empresarial | Registry corporativo, políticas, Packs obligatorios, validaciones, auditoría. |
| **7. Seguridad avanzada** | Confianza empresarial | Firmas, validación de origen, permisos, aislamiento, control de scripts. Entornos regulados. |
| **8. Ecosistema** | Plataforma extensible | Marketplace privado, extensiones comunitarias, validadores externos, MCPs distribuidos, automatización avanzada. |

**Orden recomendado:** Core → Extensions → Skills → OpenSpec Integration →
Providers → Governance → Security → Ecosystem.

### MVP

Incluir solo: CLI, Resolver, Extension Loader, Cache Local, OpenSpec Adapter y
soporte básico de Skills. **No** incluir inicialmente: Marketplace, firmas,
auditoría avanzada, múltiples Registry ni automatizaciones complejas.

**Principios de evolución.** MazSpec debe evolucionar sin romper proyectos
existentes, extensiones publicadas, configuraciones ni workflows. Las nuevas
capacidades se añaden mediante **extensiones**, no mediante cambios constantes en
el Core.

**Resultado final esperado:** `Empresa → Knowledge Registry → MazSpec → OpenSpec
→ Agentes IA → Desarrollo software`, con trazabilidad, gobernanza, conocimiento
reutilizable e independencia tecnológica.

---

## 30. Decisiones arquitectónicas (ADRs)

Cada ADR documenta la decisión, el contexto, las alternativas y las consecuencias.

| ADR | Decisión | Estado |
|---|---|---|
| **001** | **OpenSpec como motor SDD.** MazSpec no implementa Proposal/Design/Tasks/Apply/Archive. Reutiliza una metodología existente y evita duplicar lógica. *Consecuencia negativa:* dependencia de la evolución de OpenSpec; los cambios internos requerirán adaptadores. | Aceptado |
| **002** | **MazSpec como capa de conocimiento y gobierno.** Resuelve conocimiento, gestiona extensiones, aplica políticas y prepara contexto. OpenSpec queda especializado en SDD; MazSpec en conocimiento y gobierno. | Aceptado |
| **003** | **Extensiones fuera del Core.** Toda capacidad adicional (Packs, Skills, Providers, Schemas, MCPs) se distribuye como extensión. El Core permanece pequeño y estable. | Aceptado |
| **004** | **Skills abiertas.** No se impone un formato propietario; son recursos abiertos que cada Provider adapta para su agente. | Aceptado |
| **005** | **Providers desacoplados.** Existen como extensiones independientes; añadir un agente requiere crear un Provider, no modificar el Core. | Aceptado |
| **006** | **Registry separado de Cache Local.** Registry encuentra/distribuye; Cache almacena. Se pueden cambiar fuentes sin tocar el almacenamiento local. | Aceptado |
| **007** | **El proyecto contiene referencias, no conocimiento.** El proyecto solo declara dependencias (`packs: [dotnet@1.2.0]`); el conocimiento evoluciona centralizadamente. | Aceptado |
| **008** | **Los Providers no forman parte del proyecto.** Viven en `~/.mazspec/providers`; el proyecto no queda ligado a Claude, Codex u otra herramienta. | Aceptado |
| **009** | **TypeScript como lenguaje del Core.** CLI multiplataforma, distribución npm, sistema de extensiones sencillo. | Aceptado |
| **010** | **Versionado obligatorio.** Todas las extensiones tienen versión (`security@2.0.1`); un cambio puede reconstruirse con el mismo contexto original. | Aceptado |
| **011** | **Validación antes de Apply.** Debe existir una fase de validación previa a Apply → *diseñar antes de implementar*. | Aceptado |
| **012** | **Agnosticismo de agentes IA.** MazSpec no depende de ningún agente concreto; los agentes son intercambiables. | Aceptado |

**Principio final de arquitectura:** *OpenSpec define el proceso · MazSpec
proporciona conocimiento · las extensiones proporcionan capacidades · los
Providers adaptan herramientas · los agentes ejecutan.* Estas decisiones deben
mantenerse como referencia antes de realizar cambios arquitectónicos importantes.
