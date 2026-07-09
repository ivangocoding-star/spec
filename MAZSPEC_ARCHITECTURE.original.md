# MAZSPEC Architecture

**Versión:** 1.0 (Draft)

---

# 1. Introducción

## Propósito

Este documento describe la arquitectura funcional de **MazSpec**, una plataforma corporativa construida sobre OpenSpec cuyo objetivo es estandarizar el desarrollo dirigido por especificaciones (Specification Driven Development - SDD) dentro de una organización.

MazSpec no pretende sustituir OpenSpec.

Su propósito es proporcionar una capa corporativa reutilizable que permita distribuir estándares, conocimiento, configuraciones y extensiones sin modificar el motor oficial.

Este documento servirá como referencia para el diseño, implementación y evolución del proyecto.

---

# 2. Visión

MazSpec debe convertirse en la plataforma corporativa utilizada por los equipos de desarrollo para trabajar con OpenSpec.

El desarrollador no deberá preocuparse por:

- instalar OpenSpec
- configurar OpenSpec
- mantener estándares
- conocer la estructura interna
- instalar herramientas auxiliares
- localizar documentación técnica

Todo ello será responsabilidad de MazSpec.

El objetivo es que el desarrollador únicamente describa el cambio que desea realizar y utilice el workflow estándar de OpenSpec.

---

# 3. Objetivos

MazSpec debe cumplir los siguientes objetivos.

## 3.1 Mantener OpenSpec como motor

OpenSpec seguirá siendo el único responsable del workflow SDD.

MazSpec nunca implementará un motor alternativo.

MazSpec nunca realizará un fork de OpenSpec salvo necesidad extrema.

---

## 3.2 Distribución corporativa

MazSpec permitirá distribuir una configuración corporativa común para todos los proyectos.

Esta distribución podrá incluir:

- configuración
- Schemas
- Packs
- instrucciones
- plantillas
- Providers
- futuras extensiones

---

## 3.3 Reutilización

El conocimiento no deberá duplicarse entre proyectos.

Todo el conocimiento reutilizable será distribuido mediante Packs versionados.

Los proyectos únicamente declararán qué Packs necesitan utilizar.

---

## 3.4 Compatibilidad

MazSpec deberá mantenerse compatible con futuras versiones de OpenSpec.

Siempre que OpenSpec incorpore nuevas capacidades deberán adoptarse antes de desarrollar soluciones propias.

---

## 3.5 Agnosticismo

MazSpec nunca dependerá de un proveedor concreto de IA.

No deberá contener lógica específica para:

- Claude
- Codex
- GitHub
- Gemini
- Cursor

Toda integración con proveedores deberá implementarse mediante extensiones.

---

# 4. Principios

Toda decisión técnica deberá respetar los siguientes principios.

## OpenSpec First

Siempre deberá utilizarse OpenSpec antes de implementar funcionalidad propia.

---

## No Fork

Nunca modificar el Core de OpenSpec.

---

## Plugin First

Toda nueva funcionalidad deberá implementarse mediante extensiones.

No modificar el núcleo cuando pueda resolverse mediante un plugin.

---

## Configuration over Code

Siempre que un problema pueda resolverse mediante:

- configuración
- Schemas
- Templates
- instrucciones

no deberá implementarse mediante código.

---

## Version Everything

Todo deberá estar versionado.

Especialmente:

- Packs
- Providers
- Schemas
- Configuración

---

## Keep Core Small

El núcleo de MazSpec deberá contener la menor cantidad posible de lógica.

Toda la inteligencia deberá residir en las extensiones.

---

# 5. ¿Qué es MazSpec?

MazSpec es una plataforma corporativa construida sobre OpenSpec.

Sus responsabilidades son:

- instalar OpenSpec
- preparar el entorno
- distribuir configuración
- instalar extensiones
- validar instalaciones
- resolver dependencias
- actualizar componentes
- ofrecer una CLI unificada

MazSpec no ejecuta Specification Driven Development.

MazSpec prepara el entorno para que OpenSpec lo haga.

---

# 6. ¿Qué NO es MazSpec?

MazSpec no es:

- un sustituto de OpenSpec
- un fork de OpenSpec
- un motor SDD
- un framework de IA
- un proveedor de LLM
- un sistema de prompting

MazSpec tampoco implementa:

- Proposal
- Apply
- Archive

Estas responsabilidades pertenecen exclusivamente a OpenSpec.

---

# 7. Relación con OpenSpec

La relación entre ambos proyectos debe mantenerse claramente separada.

OpenSpec es responsable de:

- Workflow
- Proposal
- Review
- Apply
- Archive
- Changes
- Specs
- Custom Schemas

MazSpec es responsable de:

- CLI corporativa
- Instalación
- Configuración
- Resolución de Packs
- Gestión de Providers
- Gestión de extensiones
- Validación
- Actualización
- Integración corporativa

Toda llamada a Proposal, Apply o Archive deberá delegarse en OpenSpec.

MazSpec nunca deberá sustituir estas operaciones.

---

# 8. Casos de uso

Los casos de uso principales son:

## Arquitecto

Configura la plataforma corporativa.

Publica Packs.

Publica Providers.

Publica nuevas versiones.

---

## Desarrollador

Inicializa un proyecto.

Utiliza Proposal.

Utiliza Apply.

Actualiza componentes.

No modifica la configuración corporativa.

---

## Organización

Publica estándares comunes.

Versiona conocimiento.

Mantiene una única distribución corporativa.

Garantiza consistencia entre proyectos.

# 17. Configuración

La configuración del proyecto deberá ser mínima.

Su única responsabilidad será declarar las dependencias funcionales necesarias para el desarrollo.

No deberá declarar cómo construir el contexto.

Esa responsabilidad pertenece al Resolver de MazSpec.

Ejemplo:

```yaml
schema: enterprise

packs:

  - dotnet@1.2.0

  - security@2.0.0

  - ddd@1.1.0
```

Cada Pack declarará internamente los recursos que aporta.

Por ejemplo:

- instrucciones
- templates
- ejemplos
- documentación
- prompts auxiliares
- buenas prácticas
- validadores
- futuras extensiones

El proyecto nunca necesitará conocer esta información.

El Resolver será el responsable de descubrir automáticamente todos los recursos incluidos en cada Pack.

La configuración del proyecto nunca deberá contener referencias a:

- proveedores de IA
- IDEs
- herramientas locales
- instrucciones individuales
- templates
- prompts
- rutas físicas

Estos elementos forman parte de la implementación interna de los Packs y del entorno del desarrollador.

El objetivo es que el archivo de configuración permanezca pequeño, estable y fácil de mantener.

---

# 18. Resolución de Dependencias

Antes de ejecutar cualquier operación, MazSpec deberá realizar el siguiente proceso.

## Paso 1

Leer la configuración del proyecto.

Ejemplo:

```yaml
schema: enterprise

packs:

  - dotnet@1.2.0

  - security@2.0.0

  - ddd@1.1.0
```

---

## Paso 2

Resolver todas las dependencias declaradas.

Para cada Pack deberá localizar la versión correspondiente instalada en el entorno local del usuario.

Si una dependencia no existe deberá:

- informar al usuario
- ofrecer instalarla automáticamente
- o detener la ejecución

---

## Paso 3

Resolver el contenido de cada Pack.

Cada Pack podrá aportar automáticamente:

- instrucciones
- templates
- ejemplos
- documentación
- prompts auxiliares
- buenas prácticas
- validadores
- recursos adicionales

MazSpec descubrirá estos recursos automáticamente.

El proyecto nunca tendrá que declararlos explícitamente.

---

## Paso 4

Resolver el Schema seleccionado.

MazSpec utilizará exclusivamente el mecanismo oficial de Custom Schemas proporcionado por OpenSpec.

---

## Paso 5

Detectar automáticamente los Providers instalados en el entorno local.

Ejemplo:

- Claude Code
- Codex CLI
- GitHub Coding Agent

Los Providers nunca forman parte del proyecto.

Únicamente preparan el entorno del desarrollador.

Si existen varios Providers disponibles, MazSpec podrá:

- seleccionar el predeterminado
- solicitar al usuario cuál desea utilizar
- recordar la elección para futuras ejecuciones

---

## Paso 6

Preparar el entorno temporal necesario para OpenSpec.

Este proceso podrá incluir:

- generación de archivos temporales
- generación de instrucciones
- resolución de rutas
- preparación del contexto
- validación de dependencias

MazSpec nunca modificará el funcionamiento interno de OpenSpec.

Únicamente preparará el entorno necesario para su ejecución.

---

## Paso 7

Invocar OpenSpec.

A partir de este momento OpenSpec será el único responsable de ejecutar el workflow correspondiente.

Por ejemplo:

- proposal
- apply
- archive

MazSpec no implementará ninguna de estas operaciones.

---

## Principio de Resolución

El proyecto únicamente declara **qué necesita**.

MazSpec resuelve automáticamente **cómo obtenerlo**.

Este principio reduce la configuración necesaria, evita duplicidades y permite que la plataforma evolucione sin modificar los proyectos existentes.

Toda la inteligencia de resolución deberá residir en MazSpec y en los Packs, nunca en el repositorio del proyecto.

# 19. Command Line Interface (CLI)

## Objetivo

MazSpec proporciona una única interfaz de línea de comandos para interactuar con la plataforma.

El desarrollador nunca necesitará ejecutar directamente comandos de OpenSpec.

MazSpec será el punto de entrada oficial para:

- inicializar proyectos
- preparar el entorno
- gestionar dependencias
- instalar conocimiento
- ejecutar el workflow Specification Driven Development
- delegar la ejecución en OpenSpec

La CLI deberá mantenerse sencilla, consistente y estable.

---

## Principios

La CLI deberá cumplir los siguientes principios:

- Un único punto de entrada para el desarrollador.
- Una única responsabilidad por comando.
- Mantener compatibilidad con OpenSpec.
- Ocultar la complejidad interna de la plataforma.
- Evitar configuraciones manuales innecesarias.
- Ser extensible sin modificar el Core.

---

## Comandos

Los comandos disponibles inicialmente serán:

```bash
mazspec init

mazspec install

mazspec proposal

mazspec apply

mazspec archive

mazspec doctor

mazspec explore

mazspec update

mazspec list
```

Todos los comandos dispondrán de ayuda integrada.

Ejemplos:

```bash
mazspec --help

mazspec proposal --help

mazspec install --help
```

---

## Filosofía

MazSpec será siempre la interfaz utilizada por el desarrollador.

Internamente decidirá cuándo debe invocar OpenSpec y cuándo debe ejecutar funcionalidades propias.

El usuario nunca necesitará conocer esta diferencia.

---

# 20. Workflow

## Objetivo

MazSpec mantiene exactamente el workflow oficial definido por OpenSpec.

El Core nunca modifica dicho workflow.

Su responsabilidad consiste únicamente en preparar el entorno necesario antes de delegar la ejecución.

---

## Workflow Oficial

```text
Proposal

↓

Review

↓

Apply

↓

Archive
```

MazSpec nunca altera este flujo.

---

## Flujo completo

```text
Usuario

↓

mazspec proposal

↓

Leer configuración

↓

Resolver Packs

↓

Resolver Schema

↓

Resolver dependencias

↓

Detectar Provider

↓

Preparar entorno

↓

Invocar OpenSpec

↓

OpenSpec Proposal

↓

Generar documentación

↓

Review (equipo)

↓

mazspec apply

↓

Preparar entorno

↓

Invocar OpenSpec Apply

↓

Implementación

↓

Validación

↓

mazspec archive

↓

OpenSpec Archive
```

---

## Proposal

Durante esta fase OpenSpec genera toda la documentación necesaria para describir el cambio.

Como mínimo generará:

- proposal.md
- design.md
- tasks.md
- spec deltas

Durante esta fase nunca se modifica código fuente.

Toda la documentación pertenece exclusivamente a OpenSpec.

MazSpec únicamente prepara el entorno antes de iniciar el proceso.

---

## Review

La fase Review representa la revisión humana de la propuesta.

Durante esta fase el equipo podrá:

- revisar la propuesta funcional
- revisar el diseño técnico
- revisar las tareas
- revisar las modificaciones sobre las especificaciones
- modificar cualquiera de los documentos generados
- solicitar una nueva propuesta

MazSpec no interviene durante esta fase.

La decisión de continuar pertenece exclusivamente al usuario.

---

## Apply

Una vez aprobada la propuesta, MazSpec preparará nuevamente el entorno.

Posteriormente delegará la implementación completa en OpenSpec.

MazSpec nunca implementará código directamente.

---

## Archive

Una vez implementado y validado el cambio, MazSpec delegará el archivado del cambio en OpenSpec.

El proceso seguirá exactamente el workflow oficial.

---

## Responsabilidades de MazSpec

MazSpec únicamente será responsable de:

- preparar el entorno
- resolver Packs
- resolver Schemas
- resolver dependencias
- detectar Providers
- construir el contexto
- invocar OpenSpec

Toda la lógica Specification Driven Development continuará perteneciendo a OpenSpec.

---

# 21. mazspec init

## Objetivo

Inicializar un proyecto para trabajar con MazSpec y OpenSpec.

Este comando normalmente se ejecutará una única vez por proyecto.

---

## Responsabilidades

El comando deberá:

- comprobar si OpenSpec está instalado
- instalar OpenSpec si fuese necesario
- crear la estructura oficial requerida por OpenSpec
- crear el archivo `openspec/config.yaml`
- crear las carpetas necesarias
- detectar automáticamente los Providers disponibles
- permitir al usuario seleccionar los Providers que desea utilizar
- ejecutar el scaffolding correspondiente de cada Provider
- dejar el proyecto preparado para comenzar a trabajar

---

## Estructura inicial

Como mínimo deberá generarse:

```text
proyecto/

    openspec/

        config.yaml

        schemas/

    changes/

    specs/

    AGENTS.md
```

Los Providers podrán generar archivos adicionales.

MazSpec nunca conocerá dichos archivos.

Cada Provider será responsable de su propio scaffolding.

---

## Detección de Providers

Durante la inicialización MazSpec detectará automáticamente los Providers disponibles.

Ejemplo:

```text
Providers detectados

✔ Claude Code

✔ Codex CLI

✔ GitHub Coding Agent
```

Si existen varios Providers el usuario podrá seleccionar cuáles desea configurar.

Los Providers nunca formarán parte del proyecto.

Toda su configuración pertenece exclusivamente al entorno local del desarrollador.

---

## Resultado

Al finalizar la ejecución:

- OpenSpec estará preparado.
- El proyecto tendrá la estructura necesaria.
- Los Providers seleccionados estarán configurados.
- El proyecto podrá comenzar a trabajar inmediatamente.


# 22. mazspec install

## Objetivo

Instalar y configurar todos los componentes necesarios para trabajar con MazSpec.

MazSpec utilizará un único mecanismo de instalación para cualquier elemento extensible de la plataforma.

Inicialmente podrán instalarse:

- Packs
- Providers
- Schemas
- MCPs
- futuras extensiones

El desarrollador nunca necesitará conocer la ubicación física ni el nombre real del paquete distribuido.

---

## Principios

El comando deberá cumplir los siguientes principios:

- Instalar únicamente los componentes solicitados.
- Resolver automáticamente las dependencias necesarias.
- Mantener compatibilidad con OpenSpec.
- Nunca modificar el proyecto sin conocimiento del usuario.
- Mantener separada la configuración del proyecto y la configuración del entorno local.

---

## Instalación automática

Cuando el usuario ejecute:

```bash
mazspec install
```

MazSpec leerá la configuración del proyecto.

Ejemplo:

```yaml
schema: enterprise

packs:

  - dotnet@1.2.0

  - security@2.0.0
```

Posteriormente comprobará:

- Packs instalados.
- Versiones.
- Dependencias.
- Compatibilidad.

Las dependencias que no existan serán instaladas automáticamente.

---

## Instalación explícita

También será posible instalar un componente concreto.

Ejemplos:

```bash
mazspec install dotnet

mazspec install security

mazspec install enterprise

mazspec install provider-codex

mazspec install playwright
```

MazSpec resolverá automáticamente el nombre solicitado y localizará la extensión correspondiente.

El desarrollador nunca necesitará conocer el nombre real del paquete npm.

---

## Instalación de Providers

Cuando el componente solicitado sea un Provider, MazSpec preguntará si desea configurarlo para el entorno local.

Ejemplo:

```text
Se ha instalado:

Codex CLI Provider

¿Desea configurarlo para este equipo?

[y/N]
```

Esta operación nunca modificará el proyecto.

---

## Instalación de MCPs

En futuras versiones el mismo mecanismo permitirá instalar integraciones MCP.

Ejemplo:

```bash
mazspec install playwright
```

MazSpec resolverá automáticamente la extensión correspondiente.

---

## Resultado

Al finalizar:

- El componente estará instalado.
- Sus dependencias estarán resueltas.
- Quedará disponible para el Resolver.

---

# 23. mazspec proposal

## Objetivo

Ejecutar la fase **Proposal** del workflow oficial de OpenSpec.

MazSpec nunca implementará esta fase.

Su única responsabilidad será preparar el entorno y delegar posteriormente la ejecución.

---

## Flujo

Antes de invocar OpenSpec, MazSpec deberá:

1. Leer `openspec/config.yaml`.
2. Resolver los Packs declarados.
3. Resolver el Schema seleccionado.
4. Validar las versiones compatibles.
5. Detectar el Provider disponible.
6. Construir el contexto necesario.
7. Invocar OpenSpec Proposal.

---

## Resultado

Toda la documentación generada pertenece exclusivamente a OpenSpec.

Como mínimo se generarán:

- proposal.md
- design.md
- tasks.md
- spec deltas

MazSpec nunca modificará el contenido generado.

---

## Review

Una vez finalizada la propuesta comenzará la fase de revisión.

Durante esta fase el equipo podrá:

- revisar la propuesta funcional
- revisar el diseño técnico
- revisar las tareas
- revisar las especificaciones
- modificar cualquiera de los documentos

MazSpec no participa en esta fase.

La decisión de continuar pertenece exclusivamente al equipo.

---

## Responsabilidades

MazSpec únicamente será responsable de:

- preparar el entorno
- resolver Packs
- construir el contexto
- invocar OpenSpec

Toda la lógica Specification Driven Development seguirá perteneciendo a OpenSpec.

---

# 24. mazspec apply

## Objetivo

Ejecutar la fase **Apply** del workflow oficial de OpenSpec.

MazSpec nunca implementará código directamente.

Toda la implementación continuará perteneciendo a OpenSpec.

---

## Precondiciones

Antes de ejecutar Apply deberá existir:

- una propuesta generada
- una propuesta revisada
- una propuesta aprobada

MazSpec nunca validará automáticamente el contenido funcional de una propuesta.

La aprobación pertenece exclusivamente al proceso de Review.

---

## Flujo

Antes de delegar la ejecución MazSpec deberá:

- validar la configuración del proyecto
- resolver los Packs
- resolver el Schema
- validar dependencias
- detectar el Provider
- preparar el entorno
- construir el contexto

Finalmente ejecutará:

```text
openspec apply
```

---

## Resultado

OpenSpec será responsable de:

- implementar el cambio
- modificar el código
- seguir las tareas definidas
- mantener la trazabilidad con la especificación

MazSpec únicamente habrá preparado el entorno para su ejecución.

---

## Principios

MazSpec nunca modificará código fuente durante Apply.

Toda la implementación pertenece exclusivamente a OpenSpec.

El objetivo de MazSpec consiste únicamente en garantizar que OpenSpec dispone del contexto, la configuración y las dependencias necesarias antes de iniciar la implementación.


# 25. mazspec archive

## Objetivo

Ejecutar la fase **Archive** del workflow oficial de OpenSpec.

MazSpec nunca implementará esta fase.

Su única responsabilidad consistirá en preparar el entorno y delegar posteriormente la ejecución en OpenSpec.

---

## Flujo

Antes de invocar OpenSpec, MazSpec deberá:

1. Leer la configuración del proyecto.
2. Resolver los Packs declarados.
3. Resolver el Schema seleccionado.
4. Validar las versiones compatibles.
5. Detectar el Provider disponible.
6. Preparar el entorno.
7. Invocar OpenSpec Archive.

---

## Resultado

OpenSpec será responsable de:

- archivar el cambio
- actualizar las especificaciones
- mantener la trazabilidad
- cerrar el ciclo Specification Driven Development

MazSpec nunca modificará el contenido generado.

---

## Principios

MazSpec nunca implementará la lógica de archivado.

Toda la responsabilidad del proceso Archive continuará perteneciendo exclusivamente a OpenSpec.

---

# 26. mazspec doctor

## Objetivo

Analizar el estado completo del entorno de trabajo.

Este comando permitirá detectar problemas de configuración antes de comenzar a trabajar.

No realizará ninguna modificación sobre el proyecto.

---

## Validaciones

Como mínimo deberá comprobar:

- instalación de OpenSpec
- versión instalada
- estructura del proyecto
- existencia de `openspec/config.yaml`
- Schema configurado
- Packs instalados
- compatibilidad de versiones
- Providers configurados
- dependencias disponibles

---

## Resultado

El comando mostrará un resumen del estado del entorno.

Ejemplo:

```text
OpenSpec

✔ Instalado

Schema

✔ enterprise

Packs

✔ dotnet

✔ security

Providers

✔ Claude Code

✔ Codex CLI

Estado

Sin incidencias
```

---

## Principios

El comando nunca:

- instalará componentes
- modificará archivos
- actualizará versiones

Su única responsabilidad será informar del estado del entorno.

---

# 27. mazspec explore

## Objetivo

Analizar automáticamente un proyecto existente.

Este comando permitirá conocer las características principales del proyecto sin realizar modificaciones.

---

## Información obtenida

Inicialmente podrá detectar:

- lenguaje principal
- framework utilizado
- arquitectura
- estructura del proyecto
- gestor de dependencias
- tecnologías principales

---

## Recomendaciones

A partir del análisis MazSpec podrá recomendar Packs compatibles.

Ejemplo:

```text
Proyecto detectado

.NET 10

ASP.NET Core

Arquitectura por capas

Recomendaciones

✔ dotnet

✔ ddd

✔ security
```

La instalación de estos Packs nunca será automática.

---

## Principios

El comando nunca modificará el proyecto.

Su única responsabilidad será analizar y mostrar recomendaciones.

---

# 28. mazspec update

## Objetivo

Actualizar los componentes instalados.

MazSpec utilizará el mismo mecanismo de resolución empleado durante la instalación.

---

## Componentes actualizables

Inicialmente podrán actualizarse:

- Packs
- Providers
- Schemas
- MCPs

---

## Funcionamiento

MazSpec comprobará si existen versiones compatibles más recientes.

Ejemplo:

```text
Pack

dotnet

Versión instalada

1.2.0

Nueva versión disponible

1.3.0

¿Desea actualizar?

[y/N]
```

---

## Compatibilidad

MazSpec nunca instalará automáticamente una versión incompatible.

La compatibilidad será validada antes de iniciar cualquier actualización.

---

## Principios

Las actualizaciones nunca serán automáticas.

Toda actualización requerirá confirmación explícita del usuario.

---

# 29. mazspec list

## Objetivo

Mostrar el estado de los componentes instalados.

El comando nunca modificará el entorno.

---

## Uso

Resumen general:

```bash
mazspec list
```

Packs:

```bash
mazspec list packs
```

Schemas:

```bash
mazspec list schemas
```

Providers:

```bash
mazspec list providers
```

MCPs:

```bash
mazspec list mcps
```

---

## Información mostrada

Como mínimo:

- nombre
- versión instalada
- origen
- estado

Ejemplo:

```text
Installed Packs

✔ dotnet          1.2.0

✔ security        2.0.0

✔ ddd             1.1.0
```

---

## Información ampliada

También podrá ejecutarse:

```bash
mazspec list --verbose
```

Mostrando además:

- ubicación
- fecha de instalación
- fecha de actualización
- dependencias
- compatibilidad

---

## Principios

El comando nunca:

- instalará componentes
- actualizará componentes
- modificará la configuración

Su única responsabilidad consistirá en mostrar el estado actual de la plataforma.

---

# Principios de la CLI

Todos los comandos de MazSpec deberán respetar los siguientes principios.

- MazSpec será siempre el punto de entrada del desarrollador.
- Cada comando tendrá una única responsabilidad.
- El workflow Specification Driven Development continuará perteneciendo a OpenSpec.
- MazSpec únicamente preparará el entorno antes de delegar la ejecución.
- El desarrollador nunca necesitará conocer la estructura interna de OpenSpec.
- La configuración del proyecto permanecerá separada de la configuración local del usuario.
- Los Providers nunca formarán parte del proyecto.
- Toda nueva funcionalidad deberá implementarse mediante extensiones antes que mediante nuevos comandos.
- La compatibilidad con OpenSpec tendrá siempre prioridad sobre cualquier funcionalidad propia.

# 30. Sistema de Extensiones

## Objetivo

El sistema de extensiones constituye el principal mecanismo de ampliación de MazSpec.

El Core nunca implementará funcionalidad específica para un lenguaje, framework, proveedor o herramienta.

Toda funcionalidad adicional deberá incorporarse mediante una extensión.

El objetivo es mantener un núcleo pequeño, estable, desacoplado y fácilmente extensible.

---

## Principios

El sistema de extensiones deberá cumplir los siguientes principios:

- El Core nunca conocerá tecnologías concretas.
- Toda funcionalidad se distribuirá mediante extensiones.
- Todas las extensiones estarán versionadas.
- Las extensiones serán reutilizables entre proyectos.
- El proyecto únicamente declarará qué necesita.
- El conocimiento residirá fuera del proyecto.
- El Core únicamente resolverá y cargará extensiones.

---

## Tipos de extensión

Inicialmente MazSpec soportará los siguientes tipos de extensiones:

- Pack
- Provider
- Schema
- MCP

En futuras versiones podrán añadirse nuevos tipos sin modificar el Core.

---

# 31. Modelo Público y Modelo Interno

## Objetivo

MazSpec separa el modelo utilizado por el desarrollador del modelo utilizado internamente por el Core.

Esta separación permite mantener una experiencia sencilla para el usuario mientras el Core permanece completamente desacoplado.

---

## Modelo Público

El desarrollador únicamente trabajará con conceptos funcionales.

Ejemplos:

- Packs
- Providers
- Schemas
- MCPs

Estos conceptos aparecerán en:

- documentación
- comandos
- configuración del proyecto

---

## Modelo Interno

Internamente todos los componentes serán tratados como Extensiones.

Cada extensión declarará un tipo.

Ejemplo:

```yaml
type: pack
```

```yaml
type: provider
```

```yaml
type: schema
```

```yaml
type: mcp
```

El Core únicamente trabajará con Extensiones.

Nunca implementará lógica específica para Packs, Providers o Schemas.

---

## Beneficios

Esta separación permite:

- mantener una API pública sencilla
- simplificar el Core
- añadir nuevos tipos sin modificar la arquitectura
- mantener compatibilidad con OpenSpec

---

# 32. Extension Manifest

## Objetivo

Toda extensión deberá incluir un manifiesto que describa sus capacidades.

Este manifiesto constituye el contrato entre la extensión y MazSpec.

---

## Archivo

Toda extensión deberá contener un archivo:

```text
extension.yaml
```

---

## Información mínima

Como mínimo deberá declarar:

```yaml
id: dotnet

name: .NET Development Pack

type: pack

version: 1.2.0

description: Desarrollo corporativo .NET
```

---

## Compatibilidad

Toda extensión deberá indicar las versiones compatibles.

Ejemplo:

```yaml
compatibility:

  mazspec: ">=1.0.0"

  openspec: ">=1.2.0"
```

MazSpec nunca cargará una extensión incompatible.

---

## Dependencias

Las extensiones podrán depender de otras extensiones.

Ejemplo:

```yaml
requires:

  - security>=2.0.0

  - ddd>=1.1.0
```

MazSpec resolverá automáticamente todas las dependencias antes de preparar el entorno.

---

# 33. Registry

## Objetivo

El Registry constituye el catálogo desde el que MazSpec obtiene las extensiones.

El Registry representa un servicio lógico.

Su única responsabilidad consiste en localizar y proporcionar una extensión.

El Core nunca dependerá de una implementación concreta.

---

## Implementaciones

Inicialmente MazSpec utilizará npm como Registry.

En futuras versiones podrán utilizarse otros orígenes, por ejemplo:

- npm
- GitHub Packages
- Registry corporativo
- servidor privado

El Resolver será el único componente que interactúe con el Registry.

---

## Resolución

El desarrollador nunca necesitará conocer el nombre real del paquete.

Ejemplo:

```bash
mazspec install dotnet
```

MazSpec resolverá automáticamente:

```text
@mazspec/pack-dotnet
```

Esta resolución será completamente transparente para el usuario.

---

# 34. Cache Local

## Objetivo

La Cache Local almacena las extensiones descargadas por el usuario.

Su responsabilidad consiste únicamente en evitar descargas repetidas.

La Cache nunca forma parte del proyecto.

---

## Ubicación

Ubicación propuesta:

```text
~/.mazspec/

    cache/

        dotnet/

            1.2.0/

        security/

            2.0.0/

        provider-codex/

            1.0.0/
```

---

## Principios

La Cache deberá cumplir los siguientes principios:

- almacenar únicamente extensiones descargadas
- mantener varias versiones cuando sea necesario
- ser reutilizable entre proyectos
- no depender del proyecto actual

---

## Gestión

MazSpec será responsable de:

- descargar extensiones
- reutilizar versiones existentes
- eliminar versiones obsoletas cuando el usuario lo solicite

---

# 35. Resolver

## Objetivo

El Resolver constituye el núcleo interno de MazSpec.

Su responsabilidad consiste en preparar completamente el entorno antes de delegar la ejecución en OpenSpec.

---

## Responsabilidades

El Resolver deberá:

- leer la configuración del proyecto
- localizar los Packs declarados
- resolver dependencias
- validar compatibilidad
- consultar el Registry cuando sea necesario
- utilizar la Cache Local
- cargar el Schema seleccionado
- detectar Providers
- construir el contexto final
- invocar OpenSpec

---

## Funcionamiento

Cuando una extensión sea requerida, el Resolver seguirá el siguiente proceso:

1. Leer la configuración del proyecto.
2. Resolver las dependencias necesarias.
3. Buscar la extensión en la Cache Local.
4. Si no existe, solicitarla al Registry.
5. Almacenar la extensión en la Cache Local.
6. Cargar la extensión.
7. Preparar el contexto.
8. Delegar la ejecución en OpenSpec.

---

## Principios

El Resolver nunca implementará Specification Driven Development.

Toda esa responsabilidad continuará perteneciendo exclusivamente a OpenSpec.

El Resolver únicamente prepara el entorno.

Además, será el único componente autorizado para acceder al Registry y a la Cache Local.

Ningún otro componente del Core podrá acceder directamente a estos servicios.


# 36. Packs

## Objetivo

Los Packs representan paquetes de conocimiento reutilizable para aplicar en proyectos.

Un Pack contiene información, reglas, instrucciones y recursos que permiten adaptar el comportamiento de MazSpec y OpenSpec a un contexto concreto.

Ejemplos:

- Desarrollo .NET
- Arquitectura DDD
- Seguridad
- Frontend Angular
- Testing
- DevOps

---

## Responsabilidad

Un Pack puede proporcionar:

- conocimiento técnico
- instrucciones para agentes
- convenciones de desarrollo
- buenas prácticas
- documentación de referencia
- plantillas
- recursos auxiliares

Un Pack nunca será responsable de ejecutar el workflow de OpenSpec.

---

## Instalación

Los Packs se instalan mediante:

```bash
mazspec install dotnet
```

o mediante la configuración del proyecto:

```yaml
packs:

  - dotnet@1.2.0

  - security@2.0.0
```

---

## Ubicación

Los Packs se almacenan en la Cache Local del usuario.

Nunca forman parte del repositorio del proyecto.

Ejemplo:

```text
~/.mazspec/cache/

    dotnet/

        1.2.0/
```

---

## Uso durante el Workflow

Cuando MazSpec ejecuta:

```bash
mazspec proposal
```

o:

```bash
mazspec apply
```

el Resolver carga los Packs necesarios y prepara el contexto antes de invocar OpenSpec.

---

## Versionado

Todos los Packs deberán utilizar versionado semántico.

Ejemplo:

```text
dotnet@1.2.0
```

Una versión concreta debe producir siempre el mismo comportamiento.

---

# 37. Providers

## Objetivo

Los Providers representan integraciones con herramientas o agentes externos.

Un Provider permite adaptar MazSpec al entorno donde será utilizado.

Ejemplos:

- Claude Code
- Codex CLI
- GitHub Coding Agent
- futuros agentes IA

---

## Principios

Los Providers son completamente independientes del Core.

MazSpec nunca tendrá código específico para un proveedor concreto.

---

## Ubicación

Los Providers pertenecen exclusivamente al entorno local del usuario.

Nunca se almacenan dentro del proyecto.

Ejemplo:

```text
~/.mazspec/providers/

    claude/

    codex/

    github/
```

---

## Configuración

Durante:

```bash
mazspec init
```

el usuario podrá seleccionar los Providers que desea configurar.

Ejemplo:

```text
Seleccione Providers:

1. Claude Code

2. Codex CLI

3. GitHub Coding Agent

4. Todos
```

---

## Responsabilidad

Un Provider será responsable de:

- adaptar la comunicación con la herramienta externa
- preparar archivos específicos del proveedor si son necesarios
- resolver particularidades de integración

El Provider nunca modificará el workflow de OpenSpec.

---

## Agnosticismo

MazSpec deberá funcionar aunque no exista ningún Provider específico instalado.

La arquitectura debe permitir añadir nuevos Providers sin modificar el Core.

---

# 38. Schemas

## Objetivo

Los Schemas definen cómo se estructura y valida la información utilizada por OpenSpec.

MazSpec utilizará el sistema de Schemas proporcionado por OpenSpec.

---

## Responsabilidad

Un Schema define:

- estructura de documentos
- formato de cambios
- reglas de validación
- plantillas necesarias

Los Schemas no contienen lógica de implementación.

---

## Ubicación

Los Schemas pueden estar:

- incluidos en el proyecto
- proporcionados por una extensión
- distribuidos mediante el Registry

---

## Configuración

El proyecto seleccionará el Schema utilizado.

Ejemplo:

```yaml
schema: enterprise
```

---

## Compatibilidad

MazSpec deberá respetar completamente el sistema de Schemas de OpenSpec.

No creará un sistema paralelo.

---

# 39. MCPs

## Objetivo

Los MCPs representan integraciones con herramientas externas que pueden ampliar las capacidades de los agentes.

MazSpec permitirá incorporar MCPs como extensiones.

---

## Ejemplos futuros

Ejemplos:

- Playwright
- Bases de datos
- APIs internas
- herramientas corporativas
- sistemas de documentación

---

## Instalación

Los MCPs utilizarán el mismo mecanismo de extensiones.

Ejemplo:

```bash
mazspec install playwright
```

---

## Responsabilidad

Un MCP será responsable únicamente de proporcionar una integración externa.

MazSpec no implementará lógica específica para ningún MCP.

---

## Evolución

El sistema permitirá añadir nuevos MCPs sin modificar:

- Core
- CLI
- Resolver
- Workflow

---

# 40. Publicación y Versionado

## Objetivo

Definir cómo evolucionan y se distribuyen las extensiones de MazSpec.

---

## Versionado

Todas las extensiones deberán utilizar Semantic Versioning.

Formato:

```text
MAJOR.MINOR.PATCH
```

Ejemplo:

```text
security@2.1.0
```

---

## Cambios compatibles

Los cambios compatibles incrementarán:

```text
MINOR
```

Ejemplo:

```text
1.2.0 → 1.3.0
```

---

## Cambios incompatibles

Los cambios que rompan compatibilidad incrementarán:

```text
MAJOR
```

Ejemplo:

```text
1.2.0 → 2.0.0
```

---

## Distribución

Inicialmente las extensiones podrán publicarse mediante:

- npm

En el futuro podrán añadirse:

- Registry corporativo
- repositorios privados
- servidores internos

---

## Ciclo de vida

Una extensión tendrá el siguiente ciclo:

1. Desarrollo.
2. Publicación.
3. Resolución mediante Registry.
4. Descarga.
5. Almacenamiento en Cache Local.
6. Uso por el Resolver.
7. Actualización.

---

## Principios finales

El sistema de extensiones debe permitir que MazSpec evolucione durante años sin modificar el Core.

Añadir una nueva capacidad debe implicar crear una nueva extensión, no modificar la plataforma.

# 41. Estructura de una Extensión MazSpec

## Objetivo

Definir la estructura estándar que debe tener cualquier extensión distribuida por MazSpec.

Todas las extensiones deberán seguir una estructura común independientemente de su tipo:

- Pack
- Provider
- Schema
- MCP

El objetivo es que el Core pueda resolver cualquier extensión sin conocer su implementación interna.

---

# 42. Estructura física

Una extensión tendrá la siguiente estructura:

```text
mazspec-extension/

    extension.yaml

    README.md

    LICENSE

    resources/

    templates/

    scripts/

    docs/
```

No todas las carpetas serán obligatorias.

Cada tipo de extensión podrá utilizar únicamente los recursos que necesite.

---

## extension.yaml

El archivo `extension.yaml` constituye el contrato principal.

Ejemplo:

```yaml
id: dotnet

name: .NET Development Pack

type: pack

version: 1.2.0

description: Desarrollo profesional .NET

author: MazSpec

compatibility:

  mazspec: ">=1.0.0"

  openspec: ">=1.2.0"

requires:

  - security>=2.0.0
```

---

# 43. Recursos de una extensión

## Objetivo

Definir qué puede aportar una extensión al contexto de MazSpec.

Una extensión podrá proporcionar diferentes recursos.

---

## Knowledge

Información que puede ser utilizada durante la construcción del contexto.

Ejemplo:

```text
resources/

    knowledge/

        architecture.md

        coding-rules.md
```

---

## Rules

Reglas que deben aplicarse al comportamiento del agente.

Ejemplo:

```text
resources/

    rules/

        security.md

        clean-code.md
```

---

## Templates

Plantillas reutilizables.

Ejemplo:

```text
templates/

    feature/

        specification.md
```

---

## Scripts

Automatizaciones auxiliares.

Ejemplo:

```text
scripts/

    validate.sh
```

Los scripts serán opcionales.

MazSpec no asumirá que existen.

---

# 44. Tipos de contenido

## Objetivo

Separar claramente el conocimiento estático de la ejecución.

---

## Instrucciones

Contenido destinado a agentes.

Ejemplo:

```text
resources/instructions/backend.md
```

Contendrá:

- forma de trabajar
- restricciones
- patrones recomendados

---

## Documentación

Contenido de referencia.

Ejemplo:

```text
resources/docs/

    architecture.md
```

---

## Configuración

Contenido utilizado por MazSpec.

Ejemplo:

```text
resources/config/

    defaults.yaml
```

---

# 45. Construcción del Contexto

## Objetivo

Definir cómo MazSpec prepara la información que será utilizada por OpenSpec y los agentes.

---

## Principio

MazSpec no sustituye el modelo de contexto de OpenSpec.

MazSpec únicamente prepara los recursos necesarios antes de delegar.

---

## Flujo

Cuando se ejecuta:

```bash
mazspec proposal
```

MazSpec:

1. Lee la configuración del proyecto.
2. Resuelve los Packs.
3. Carga los recursos necesarios.
4. Prepara el contexto.
5. Invoca OpenSpec.

---

## Prioridad del contexto

Cuando existan varias fuentes de información se aplicará la siguiente prioridad:

```text
Reglas del sistema

↓

Configuración del proyecto

↓

Schemas OpenSpec

↓

Packs MazSpec

↓

Código existente

↓

Conocimiento general del agente
```

---

# 46. Separación entre MazSpec y el Agente

## Objetivo

Mantener MazSpec independiente del proveedor de IA.

---

## Responsabilidades de MazSpec

MazSpec será responsable de:

- resolver conocimiento
- preparar contexto
- cargar reglas
- seleccionar recursos
- invocar OpenSpec

---

## Responsabilidades del Provider

El Provider será responsable de:

- comunicarse con el agente concreto
- adaptar el formato requerido
- colocar el contexto donde corresponda

---

## Responsabilidades del Agente

El agente será responsable de:

- razonar sobre el cambio
- ejecutar las tareas
- utilizar las herramientas disponibles

---

# 47. No dependencia de un proveedor concreto

## Objetivo

Evitar acoplar MazSpec a una herramienta concreta.

---

## Prohibido

El Core no deberá contener:

- referencias a Claude
- referencias a Codex
- referencias a GitHub Copilot
- prompts específicos de un agente

---

## Permitido

Los Providers podrán contener:

- adaptadores
- configuración específica
- formatos requeridos
- integración con herramientas externas

---

# 48. Ejemplo de Pack

Ejemplo:

```text
@mazspec/pack-dotnet
```

Contenido:

```text
pack-dotnet/

    extension.yaml

    resources/

        knowledge/

            dotnet10.md

            efcore.md

        rules/

            coding-style.md

            security.md

        templates/

            feature.md
```

Cuando el usuario instala:

```bash
mazspec install dotnet
```

MazSpec:

1. Descarga el Pack.
2. Lo almacena en Cache Local.
3. Lo registra como disponible.
4. El Resolver podrá cargarlo cuando sea necesario.

---

# 49. Evolución futura

El sistema deberá permitir añadir nuevos tipos de recursos sin romper extensiones existentes.

Ejemplos futuros:

- agentes especializados
- herramientas automáticas
- validadores
- conectores externos
- conocimiento corporativo

Estas capacidades deberán incorporarse como extensiones, nunca modificando el Core.

---

# Principio final

Una extensión MazSpec no es código del sistema.

Es conocimiento, configuración o integración distribuida de forma versionada.

El Core únicamente sabe:

- encontrarla
- validarla
- cargarla
- proporcionarla al flujo correspondiente

La inteligencia permanece fuera del Core.

# 50. Integración con OpenSpec

## Objetivo

Definir cómo MazSpec se integra con OpenSpec manteniendo la separación de responsabilidades.

MazSpec actúa como capa de preparación y orquestación.

OpenSpec continúa siendo responsable del workflow Specification Driven Development.

---

# 51. Responsabilidades de OpenSpec

OpenSpec mantiene la responsabilidad completa sobre:

- Proposal
- Design
- Tasks
- Spec Deltas
- Apply
- Archive
- Gestión del cambio
- Trazabilidad entre especificación e implementación

MazSpec nunca implementará estas capacidades.

---

# 52. Responsabilidades de MazSpec

MazSpec será responsable de:

- preparar el entorno
- resolver dependencias
- cargar Packs
- resolver Schemas
- seleccionar Provider
- preparar el contexto
- invocar OpenSpec

---

# 53. Flujo de ejecución

Cuando el usuario ejecuta:

```bash
mazspec proposal
```

el flujo será:

```
Usuario

↓

MazSpec CLI

↓

Configuración del proyecto

↓

Resolver

↓

Registry / Cache Local

↓

Extensiones necesarias

↓

Contexto preparado

↓

OpenSpec Proposal
```

---

# 54. Configuración del proyecto

## Objetivo

Mantener la configuración del proyecto compatible con OpenSpec.

El proyecto no debe conocer detalles internos de MazSpec.

---

## Ejemplo

Archivo:

```text
openspec/config.yaml
```

Ejemplo:

```yaml
schema: enterprise

packs:

  - dotnet@1.2.0

  - security@2.0.0
```

---

## Responsabilidad

Esta configuración define:

- qué Schema utilizar
- qué Packs necesita el proyecto

No define:

- ubicación del Registry
- ubicación de la Cache
- Providers instalados

---

# 55. Resolución antes de Proposal

Antes de ejecutar OpenSpec Proposal, MazSpec realizará:

## Paso 1

Leer configuración:

```text
openspec/config.yaml
```

---

## Paso 2

Resolver Packs:

```yaml
packs:

  - dotnet@1.2.0
```

---

## Paso 3

Resolver Schema:

```yaml
schema: enterprise
```

---

## Paso 4

Resolver Provider

Determinar qué integración utilizará el entorno actual.

---

## Paso 5

Construir contexto

Preparar toda la información necesaria.

---

## Paso 6

Ejecutar OpenSpec

Delegar el workflow.

---

# 56. Construcción del contexto

## Objetivo

Definir cómo MazSpec prepara la información que estará disponible durante la ejecución.

---

## Fuentes de contexto

El contexto puede proceder de:

- configuración del proyecto
- Schema OpenSpec
- Packs instalados
- Provider
- documentación del proyecto
- configuración local

---

## Principio

MazSpec no genera decisiones técnicas.

MazSpec proporciona información.

Las decisiones pertenecen al agente utilizando OpenSpec.

---

# 57. Resolución de conocimiento

Cuando un Pack es cargado:

Ejemplo:

```yaml
packs:

  - dotnet@1.2.0
```

MazSpec localiza:

```text
~/.mazspec/cache/dotnet/1.2.0
```

Carga sus recursos:

```text
resources/

    knowledge/

    rules/

    templates/
```

y los incorpora al contexto disponible.

---

# 58. Orden de carga

Para evitar conflictos se establece un orden determinista.

Orden:

```text
1. Configuración del sistema

2. Configuración del proyecto

3. Schema OpenSpec

4. Packs MazSpec

5. Recursos del Provider

6. Contexto específico del cambio
```

---

# 59. Provider Adapter

## Objetivo

Separar MazSpec del agente utilizado.

---

## Funcionamiento

MazSpec no conoce cómo funciona cada agente.

Utiliza un Provider Adapter.

Ejemplo:

```text
MazSpec

↓

Provider Adapter

↓

Claude Code
```

o:

```text
MazSpec

↓

Provider Adapter

↓

Codex CLI
```

---

## Responsabilidad del Adapter

El Adapter traduce:

- contexto
- configuración
- instrucciones

al formato requerido por cada herramienta.

---

## Principio

Añadir un nuevo agente nunca debe requerir modificar:

- Core
- Resolver
- Workflow
- CLI

Solo crear un nuevo Provider.

---

# 60. Ejecución de Apply

Cuando el usuario ejecuta:

```bash
mazspec apply
```

MazSpec realiza:

1. Validar configuración.
2. Resolver extensiones.
3. Preparar contexto.
4. Seleccionar Provider.
5. Invocar OpenSpec Apply.

Después:

OpenSpec:

- ejecuta las tareas
- modifica código
- valida implementación

MazSpec no participa en la implementación.

---

# 61. Ejecución de Archive

Cuando el usuario ejecuta:

```bash
mazspec archive
```

MazSpec:

1. Prepara entorno.
2. Resuelve dependencias.
3. Invoca OpenSpec Archive.

OpenSpec:

- archiva el cambio
- actualiza especificaciones
- mantiene trazabilidad

---

# 62. Principio de Integración

La integración debe cumplir siempre:

```
MazSpec prepara.

OpenSpec decide.

El agente ejecuta.
```

MazSpec nunca debe convertirse en otro motor SDD.

Su valor está en proporcionar una capa corporativa de conocimiento, configuración y extensibilidad alrededor de OpenSpec.

# 63. Instalación y Ciclo de Vida

## Objetivo

Definir cómo se instalan, actualizan y mantienen los componentes de MazSpec durante toda la vida de un proyecto.

El sistema debe permitir que un proyecto evolucione durante años manteniendo:

- reproducibilidad
- trazabilidad
- control de versiones
- independencia del proveedor IA

---

# 64. Separación Proyecto vs Usuario

## Objetivo

Mantener claramente separados los elementos que pertenecen al proyecto y los que pertenecen al entorno local.

---

## Proyecto

El repositorio únicamente contiene:

- configuración de OpenSpec
- especificaciones
- cambios
- referencias de versiones necesarias

Ejemplo:

```text
proyecto/

    openspec/

        config.yaml

    specs/

    changes/
```

---

## Usuario

El entorno local contiene:

- extensiones instaladas
- Providers
- Cache
- configuración personal

Ejemplo:

```text
~/.mazspec/

    cache/

    providers/

    config/
```

---

## Principio

Un desarrollador nuevo debe poder clonar un proyecto y ejecutar:

```bash
mazspec install
```

sin necesidad de configuración manual.

---

# 65. Inicialización del proyecto

## Objetivo

Preparar un proyecto para utilizar MazSpec.

---

## Comando

```bash
mazspec init
```

---

## Responsabilidades

El comando deberá:

- comprobar OpenSpec
- instalar dependencias necesarias
- crear estructura inicial
- crear configuración
- detectar Providers disponibles
- permitir seleccionar integraciones

---

## Resultado

Después de ejecutar:

```bash
mazspec init
```

el proyecto estará preparado para utilizar:

```bash
mazspec proposal
```

---

# 66. Instalación de dependencias

## Objetivo

Resolver e instalar los componentes requeridos por el proyecto.

---

## Comando

```bash
mazspec install
```

---

## Flujo

```text
Leer config.yaml

↓

Detectar Packs requeridos

↓

Consultar Registry

↓

Resolver versiones

↓

Descargar extensiones

↓

Guardar en Cache Local

↓

Marcar como disponibles
```

---

## Ejemplo

Configuración:

```yaml
packs:

  - dotnet@1.2.0

  - security@2.0.0
```

Resultado:

```text
~/.mazspec/cache/

    dotnet/1.2.0

    security/2.0.0
```

---

# 67. Actualización

## Objetivo

Permitir evolucionar los componentes instalados.

---

## Comando

```bash
mazspec update
```

---

## Principios

Las actualizaciones:

- nunca serán automáticas
- requerirán confirmación
- respetarán compatibilidad
- mantendrán trazabilidad

---

## Ejemplo

Estado actual:

```yaml
dotnet@1.2.0
```

Nueva versión:

```text
dotnet@1.3.0
```

MazSpec mostrará:

```text
Nueva versión disponible

dotnet

1.2.0 → 1.3.0

¿Actualizar?

[y/N]
```

---

# 68. Versionado y Reproducibilidad

## Objetivo

Garantizar que dos desarrolladores puedan trabajar con el mismo conocimiento.

---

## Versionado explícito

Las dependencias deben poder fijarse.

Ejemplo:

```yaml
packs:

  - dotnet@1.2.0
```

---

## Versionado flexible

También podrán utilizarse rangos.

Ejemplo:

```yaml
packs:

  - dotnet:^1.2
```

---

## Recomendación corporativa

Los proyectos críticos deberían fijar versiones exactas.

Ejemplo:

```yaml
packs:

  - security@2.0.1
```

---

# 69. Actualización de conocimiento

## Objetivo

Permitir evolucionar conocimiento sin modificar código.

---

## Ejemplo

Un Pack puede evolucionar:

Versión antigua:

```text
security@2.0.0
```

Nueva versión:

```text
security@2.1.0
```

Incluyendo:

- nuevas reglas
- nuevos patrones
- nueva documentación

---

## Resultado

Los equipos pueden mejorar sus estándares corporativos actualizando Packs.

El código del proyecto no cambia.

---

# 70. Entornos Corporativos

## Objetivo

Permitir diferentes niveles de distribución.

---

## Entorno público

Uso:

```text
npm Registry
```

---

## Entorno empresa

Uso:

```text
Corporate Registry
```

---

## Ejemplo

Una empresa puede mantener:

```text
@company/pack-security

@company/pack-dotnet

@company/schema-enterprise
```

---

## Principio

El Core de MazSpec no debe saber dónde está almacenada una extensión.

Solo debe resolverla mediante el Registry.

---

# 71. Migraciones

## Objetivo

Gestionar cambios importantes en extensiones.

---

## Cambios mayores

Cuando una extensión cambia de forma incompatible:

Ejemplo:

```text
security 2.x

↓

security 3.x
```

deberá declararse una nueva versión mayor.

---

## Responsabilidad

La extensión deberá documentar:

- cambios incompatibles
- migraciones necesarias
- pasos recomendados

---

# 72. Limpieza del entorno

## Objetivo

Gestionar almacenamiento local.

---

## Comando futuro

Ejemplo:

```bash
mazspec clean
```

---

## Responsabilidades

Podrá eliminar:

- versiones antiguas
- cache no utilizada
- extensiones obsoletas

---

## Principio

La limpieza nunca debe afectar proyectos existentes.

# 73. Gobierno y Control Corporativo

## Objetivo

Definir los mecanismos necesarios para utilizar MazSpec en entornos corporativos donde existen múltiples equipos, proyectos y estándares comunes.

MazSpec debe permitir centralizar:

- conocimiento técnico
- reglas de desarrollo
- estándares de arquitectura
- configuraciones comunes
- integraciones aprobadas

---

# 74. Principios de Gobierno

MazSpec deberá cumplir los siguientes principios:

- Los estándares corporativos no deben depender del desarrollador.
- Las reglas críticas deben estar versionadas.
- El conocimiento debe distribuirse como extensiones.
- Los proyectos deben consumir configuración aprobada.
- Los equipos deben poder evolucionar de forma controlada.
- La plataforma debe evitar configuraciones manuales inconsistentes.

---

# 75. Distribución Corporativa

## Objetivo

Permitir que una organización mantenga sus propias extensiones internas.

---

## Ejemplo

Una empresa puede publicar:

```text
@empresa/pack-dotnet

@empresa/pack-security

@empresa/schema-enterprise
```

---

## Contenido

Un Pack corporativo puede incluir:

- estándares internos
- arquitectura recomendada
- reglas de seguridad
- convenciones de código
- patrones aprobados
- documentación interna

---

## Resultado

Todos los equipos pueden utilizar el mismo conocimiento actualizado.

---

# 76. Registry Corporativo

## Objetivo

Permitir que una organización controle qué extensiones están disponibles.

---

## Fuentes posibles

MazSpec podrá utilizar:

- Registry público
- Registry privado
- Registry corporativo

---

## Ejemplo

Configuración local:

```yaml
registry:

  - company-registry

  - npm
```

---

## Principio

El proyecto no debe conocer la infraestructura del Registry.

El Resolver será responsable de localizar la extensión correcta.

---

# 77. Packs Obligatorios

## Objetivo

Permitir definir conocimiento obligatorio para determinados entornos.

---

## Ejemplo

Una organización puede exigir:

```yaml
mandatory:

  packs:

    - security@2.0.0

    - coding-standard@1.5.0
```

---

## Funcionamiento

Cuando un proyecto ejecute:

```bash
mazspec install
```

MazSpec comprobará que los Packs obligatorios están disponibles.

---

## Principio

Los Packs obligatorios no se gestionan manualmente por cada desarrollador.

Forman parte de la política corporativa.

---

# 78. Políticas de Proyecto

## Objetivo

Permitir aplicar reglas comunes sobre proyectos.

---

## Ejemplos

Una política puede definir:

- Schema obligatorio
- Packs requeridos
- Providers permitidos
- versiones mínimas
- restricciones de seguridad

---

## Ejemplo

```yaml
policy:

  schema:

    required: enterprise

  packs:

    required:

      - security

      - architecture
```

---

# 79. Control de Versiones

## Objetivo

Evitar que diferentes equipos utilicen versiones incompatibles del conocimiento corporativo.

---

## Ejemplo

Un proyecto puede fijar:

```yaml
packs:

  - security@2.0.1
```

Mientras otro proyecto utiliza:

```yaml
packs:

  - security@3.0.0
```

---

## Principio

Cada proyecto controla su evolución.

La empresa controla las versiones disponibles.

---

# 80. Seguridad de Extensiones

## Objetivo

Garantizar que solo extensiones autorizadas puedan utilizarse.

---

## Futuras capacidades

MazSpec podrá soportar:

- firma de extensiones
- validación de origen
- lista blanca de Registry
- control de permisos

---

## Principio

El Core debe estar preparado para validar confianza sin imponer una implementación concreta.

---

# 81. Control de Providers

## Objetivo

Gestionar qué herramientas externas pueden utilizarse en una organización.

---

## Ejemplo

Una empresa puede permitir:

```yaml
providers:

  allowed:

    - codex

    - claude
```

---

## Restricciones posibles

Una política corporativa puede limitar:

- Providers permitidos
- versiones mínimas
- configuraciones obligatorias

---

# 82. Auditoría

## Objetivo

Mantener trazabilidad sobre cambios en el conocimiento utilizado.

---

## Información auditable

MazSpec podrá registrar:

- extensión utilizada
- versión
- fecha de instalación
- usuario
- proyecto
- cambios aplicados

---

## Ejemplo

```text
Proyecto Inventario

Pack:

security@2.0.1

Aplicado:

2026-07-09
```

---

# 83. Separación Empresa / Proyecto / Usuario

## Objetivo

Definir claramente los niveles de configuración.

---

## Nivel Empresa

Contiene:

- políticas
- Packs corporativos
- Schemas corporativos
- Registry privado

---

## Nivel Proyecto

Contiene:

- configuración OpenSpec
- referencias de versiones
- especificaciones

---

## Nivel Usuario

Contiene:

- Cache Local
- Providers instalados
- preferencias personales

---

## Principio final

MazSpec debe permitir que una empresa controle los estándares sin impedir que los proyectos evolucionen.

# 84. Seguridad y Modelo de Confianza

## Objetivo

Definir los mecanismos de seguridad necesarios para utilizar MazSpec en entornos profesionales y corporativos.

MazSpec debe garantizar que:

- las extensiones utilizadas son confiables
- las configuraciones están controladas
- el conocimiento aplicado es trazable
- las integraciones externas son seguras

---

# 85. Principios de Seguridad

MazSpec seguirá los siguientes principios:

- Ninguna extensión debe asumirse como confiable por defecto.
- Toda extensión debe estar identificada y versionada.
- El origen de una extensión debe poder verificarse.
- Las acciones sensibles deben requerir autorización.
- La configuración corporativa debe prevalecer sobre preferencias individuales.
- La seguridad debe estar integrada en la arquitectura.

---

# 86. Modelo de Confianza

## Objetivo

Definir cómo MazSpec determina si una extensión puede utilizarse.

---

## Niveles de confianza

Una extensión podrá tener diferentes niveles:

### Oficial

Extensiones mantenidas por MazSpec.

Ejemplo:

```text
@mazspec/*
```

---

### Corporativa

Extensiones mantenidas por una organización.

Ejemplo:

```text
@empresa/*
```

---

### Externa

Extensiones de terceros.

Ejemplo:

```text
@community/*
```

---

## Política

Una organización podrá decidir qué niveles acepta.

Ejemplo:

```yaml
security:

  allowed_sources:

    - official

    - corporate
```

---

# 87. Firmas de Extensiones

## Objetivo

Garantizar la autenticidad de una extensión.

---

## Funcionamiento futuro

Una extensión podrá incluir:

```text
extension.yaml

signature.json
```

La firma permitirá validar:

- autor
- origen
- integridad del contenido

---

## Principio

MazSpec debe poder validar firmas sin depender de un Registry concreto.

---

# 88. Ejecución de Scripts

## Objetivo

Controlar la ejecución de código incluido dentro de extensiones.

---

## Principio

Las extensiones pueden contener scripts:

```text
scripts/

    setup.sh
```

pero su ejecución nunca debe ser implícita.

---

## Política

Ejemplo:

```yaml
security:

  allow_scripts: false
```

---

## Ejecución autorizada

Si una extensión requiere ejecutar código:

```text
La extensión dotnet requiere ejecutar:

scripts/install-tools.sh

¿Autorizar?

[y/N]
```

---

# 89. Protección de Secretos

## Objetivo

Evitar que MazSpec introduzca o exponga información sensible.

---

## Principios

MazSpec nunca debe:

- almacenar secretos
- incluir credenciales en contexto
- generar archivos con información sensible
- enviar secretos a proveedores IA

---

## Integración

Las políticas de seguridad podrán incorporarse mediante Packs corporativos.

Ejemplo:

```text
security-pack

    rules/

        secrets.md
```

---

# 90. Protección del Contexto

## Objetivo

Controlar qué información llega al agente.

---

## Riesgos

El contexto puede contener:

- código fuente
- documentación interna
- configuración
- información corporativa

---

## Principios

MazSpec debe permitir:

- limitar información enviada
- aplicar filtros
- excluir archivos sensibles
- aplicar políticas corporativas

---

## Ejemplo

```yaml
context:

  exclude:

    - secrets/

    - *.key

    - appsettings.production.json
```

---

# 91. Seguridad de Providers

## Objetivo

Controlar integraciones con herramientas externas.

---

## Principios

Un Provider no debe tener acceso ilimitado por defecto.

---

## Posibles restricciones

Una política puede definir:

- Providers permitidos
- herramientas disponibles
- permisos requeridos
- configuración obligatoria

---

## Ejemplo

```yaml
providers:

  allowed:

    - codex

    - claude
```

---

# 92. Aislamiento del Core

## Objetivo

Mantener el Core protegido frente a extensiones.

---

## Principio

Una extensión nunca debe poder modificar:

- Core de MazSpec
- configuración global
- otras extensiones

---

## Modelo

Las extensiones proporcionan:

- recursos
- configuración
- integración

pero no modifican la plataforma.

---

# 93. Auditoría de Seguridad

## Objetivo

Mantener trazabilidad sobre acciones relevantes.

---

## Eventos auditables

MazSpec podrá registrar:

- instalación de extensiones
- actualización de versiones
- ejecución de scripts
- cambios de configuración
- Provider utilizado

---

## Ejemplo

```text
Evento:

Extension installed

Extension:

security@2.0.1

Origen:

company-registry

Usuario:

developer

Fecha:

2026-07-09
```

---

# 94. Principio Final de Seguridad

La seguridad de MazSpec debe seguir la siguiente regla:

```
Nada se ejecuta sin ser conocido.

Nada se distribuye sin estar versionado.

Nada crítico depende de configuración manual.
```

MazSpec debe permitir velocidad de desarrollo manteniendo control corporativo.

# 95. Diseño Técnico del Core

## Objetivo

Definir la arquitectura interna de MazSpec para permitir su implementación manteniendo:

- bajo acoplamiento
- extensibilidad
- testabilidad
- independencia tecnológica
- evolución a largo plazo

---

# 96. Lenguaje de Implementación

## Recomendación

MazSpec será implementado utilizando:

```text
TypeScript + Node.js
```

---

## Motivos

TypeScript proporciona:

- ecosistema npm
- distribución sencilla mediante paquetes
- excelente soporte para CLI
- facilidad para crear plugins
- compatibilidad multiplataforma
- integración natural con herramientas IA

---

## Requisitos

MazSpec deberá funcionar en:

- Windows
- Linux
- macOS

---

# 97. Estructura del Repositorio

## Objetivo

Separar claramente las responsabilidades internas.

---

## Estructura propuesta

```text
mazspec/

    packages/

        cli/

        core/

        resolver/

        registry/

        cache/

        extensions/

        providers/

        openspec/

        schemas/


    tests/

    docs/

    package.json
```

---

# 98. Paquete CLI

## Responsabilidad

Gestionar la interacción con el usuario.

---

## Comandos iniciales

```bash
mazspec init

mazspec install

mazspec update

mazspec proposal

mazspec apply

mazspec archive
```

---

## Principio

La CLI nunca debe contener lógica de negocio.

Su única responsabilidad es:

- interpretar comandos
- validar argumentos
- invocar servicios del Core

---

# 99. Paquete Core

## Responsabilidad

Contiene los modelos y contratos principales.

---

## Responsabilidades

Define:

- Extension
- Pack
- Provider
- Schema
- MCP
- Configuration
- Context

---

## Principio

El Core no conoce implementaciones concretas.

Trabaja mediante interfaces.

---

## Ejemplo conceptual

```typescript
interface Extension {

    id: string;

    version: string;

    type: ExtensionType;

}
```

---

# 100. Paquete Resolver

## Responsabilidad

Es el cerebro operativo de MazSpec.

---

## Responsabilidades

Debe:

- leer configuración
- resolver dependencias
- localizar extensiones
- preparar contexto
- coordinar ejecución

---

## Dependencias

El Resolver puede conocer:

- Registry
- Cache
- Extension Loader
- OpenSpec Adapter

---

## No debe conocer

- Claude
- Codex
- GitHub
- tecnologías concretas

---

# 101. Paquete Registry

## Responsabilidad

Abstraer el origen de extensiones.

---

## Interface conceptual

```typescript
interface ExtensionRegistry {

    find(id: string): Promise<Extension>;

    download(id: string, version:string):Promise<void>;

}
```

---

## Implementaciones futuras

Ejemplos:

```text
NpmRegistry

GitRegistry

CorporateRegistry
```

---

## Principio

Cambiar el origen de extensiones no debe afectar al Core.

---

# 102. Paquete Cache

## Responsabilidad

Gestionar almacenamiento local.

---

## Funciones

Debe permitir:

- guardar extensiones
- recuperar versiones
- comprobar existencia
- limpiar versiones antiguas

---

## Ubicación

```text
~/.mazspec/cache
```

---

# 103. Extension Loader

## Responsabilidad

Cargar una extensión instalada.

---

## Funciones

Debe:

- leer extension.yaml
- validar manifiesto
- comprobar compatibilidad
- registrar recursos disponibles

---

## Principio

El Loader no interpreta el contenido.

Solo descubre capacidades.

---

# 104. OpenSpec Adapter

## Objetivo

Aislar la integración con OpenSpec.

---

## Responsabilidad

Convertir:

```text
Contexto MazSpec
```

en:

```text
Entrada OpenSpec
```

---

## Principio

Si OpenSpec cambia internamente, solo debe cambiar este componente.

---

# 105. Provider Adapter

## Objetivo

Aislar proveedores externos.

---

## Responsabilidad

Adaptar la ejecución a:

- Claude
- Codex
- GitHub
- futuros agentes

---

## Principio

El Core nunca ejecuta lógica específica de agentes.

---

# 106. Flujo interno de una ejecución

Ejemplo:

```bash
mazspec proposal
```

Flujo:

1. CLI recibe comando.
2. Carga configuración.
3. Resolver analiza dependencias.
4. Registry proporciona extensiones.
5. Cache almacena recursos.
6. Extension Loader carga recursos.
7. Context Builder prepara información.
8. OpenSpec Adapter ejecuta Proposal.
9. Provider comunica con agente.

---

# 107. Testing

## Objetivo

Garantizar evolución segura.

---

## Tipos de pruebas

### Unitarias

Para:

- Resolver
- Cache
- Registry
- Loader

---

### Integración

Para:

- instalación completa
- resolución de extensiones
- ejecución OpenSpec

---

### End-to-End

Ejemplo:

```bash
mazspec init

mazspec install

mazspec proposal
```

---

# 108. Principios Técnicos Finales

El Core de MazSpec debe seguir estas reglas:

- pequeño
- estable
- extensible
- independiente de proveedores
- basado en contratos
- sin conocimiento específico de tecnologías

La evolución debe producirse mediante extensiones, no mediante modificaciones del Core.

# 109. Sistema de Skills

## Objetivo

Definir el sistema de Skills de MazSpec como mecanismo de distribución de conocimiento reutilizable para agentes IA.

Las Skills representan conocimiento especializado que puede ser aplicado durante el ciclo de desarrollo.

Ejemplos:

- desarrollo .NET
- arquitectura DDD
- seguridad
- testing
- frontend
- bases de datos
- DevOps

---

# 110. Principios de las Skills

Las Skills deberán cumplir:

- ser reutilizables entre proyectos
- estar versionadas
- poder distribuirse mediante extensiones
- ser independientes del proveedor IA
- no depender de una herramienta concreta
- poder evolucionar sin modificar el Core

---

# 111. Relación entre Packs y Skills

## Objetivo

Definir la relación entre conocimiento distribuido y conocimiento consumido por agentes.

---

Un Pack puede contener múltiples Skills.

Ejemplo:

```text
pack-dotnet

    skills/

        backend-dotnet

        efcore

        api-rest

        testing
```

---

Una Skill es una unidad de conocimiento.

Un Pack es una distribución de varias capacidades relacionadas.

---

# 112. Estructura de una Skill

MazSpec no obliga a una estructura cerrada.

La estructura recomendada será:

```text
skill/

    SKILL.md

    resources/

        examples/

        templates/

        references/

    scripts/
```

---

## SKILL.md

Es el punto principal de entrada.

Contiene:

- objetivo
- instrucciones
- restricciones
- conocimiento necesario
- comportamiento esperado

---

Ejemplo:

```markdown
# Skill: development-dotnet

## Objetivo

Implementación backend .NET siguiendo arquitectura DDD.

## Reglas

- Usar CQRS
- Mantener dominio rico
- Aplicar convenciones corporativas

## Validaciones

Antes de implementar:

- analizar código existente
- revisar arquitectura
- validar compatibilidad
```

---

# 113. Skills abiertas

## Objetivo

Evitar acoplar MazSpec a un formato propietario.

---

MazSpec debe poder consumir Skills provenientes de:

- Packs oficiales
- Packs corporativos
- extensiones externas
- repositorios internos

---

## Principio

MazSpec no interpreta la inteligencia de una Skill.

Únicamente proporciona:

- ubicación
- contenido
- metadatos
- versión

---

# 114. Versionado de Skills

Las Skills deberán poder evolucionar.

Ejemplo:

```text
development-dotnet@1.2.0
```

---

Una actualización puede incluir:

- nuevas reglas
- nuevos ejemplos
- nuevos patrones
- nuevas restricciones

---

# 115. Resolución de Skills

Cuando un proyecto necesita una Skill:

Ejemplo:

```yaml
skills:

  - development-dotnet@1.2.0
```

MazSpec:

1. Busca la Skill.
2. Resuelve la versión.
3. Carga el contenido.
4. La incorpora al contexto.

---

# 116. Skills y agentes IA

## Objetivo

Mantener independencia del proveedor.

---

MazSpec no asume que todos los agentes consumen Skills igual.

Ejemplo:

Un Provider puede transformar una Skill en:

- archivo de instrucciones
- contexto inicial
- system prompt
- carpeta de conocimiento
- recurso MCP

---

La Skill permanece igual.

El Provider adapta la presentación.

---

# 117. Prioridad de conocimiento

Cuando varias Skills aportan información:

Orden:

```text
Reglas corporativas

↓

Skills obligatorias

↓

Skills del proyecto

↓

Skills personales

↓

Conocimiento general del agente
```

---

# 118. Skills corporativas

Una empresa puede publicar:

```text
@empresa/skills-security

@empresa/skills-dotnet

@empresa/skills-architecture
```

---

Los equipos consumirán esas Skills sin tener que copiarlas manualmente.

---

# 119. Restricciones

Una Skill no debe:

- modificar el Core
- instalar software sin autorización
- contener secretos
- depender de un agente concreto
- asumir una estructura de proyecto concreta

---

# 120. Evolución futura

El sistema debe permitir incorporar:

- Skills dinámicas
- Skills generadas automáticamente
- Skills asociadas a MCPs
- Skills específicas por dominio
- Skills con validadores propios

Sin modificar la arquitectura principal.

---

# Principio final

Una Skill es conocimiento versionado.

Un Pack distribuye conocimiento.

Un Provider adapta conocimiento.

Un agente utiliza conocimiento.

MazSpec únicamente lo resuelve y lo prepara.

# 121. Workflow completo de desarrollo

## Objetivo

Definir el flujo completo de trabajo utilizando MazSpec junto con OpenSpec.

El objetivo es proporcionar un ciclo de desarrollo controlado, versionable y basado en especificaciones.

---

# 122. Principios del Workflow

El workflow debe cumplir:

- Las especificaciones son la fuente de verdad.
- No se escribe código antes de revisar el cambio.
- Las decisiones técnicas quedan documentadas.
- La implementación deriva de una propuesta aprobada.
- El conocimiento utilizado debe ser trazable.

---

# 123. Fases principales

El flujo completo está compuesto por:

```text
Explorar

↓

Proposal

↓

Review

↓

Apply

↓

Validation

↓

Archive
```

---

# 124. Fase Explore

## Objetivo

Entender el estado actual antes de proponer cambios.

---

## Responsabilidades

Durante esta fase se analiza:

- estructura del proyecto
- especificaciones existentes
- código actual
- conocimiento disponible
- restricciones corporativas

---

## Resultado

Información suficiente para crear una propuesta consistente.

---

# 125. Fase Proposal

## Objetivo

Crear una propuesta formal de cambio.

---

## Entrada

Una intención funcional.

Ejemplo:

```text
Añadir autenticación con recordarme durante 30 días
```

---

## Proceso

MazSpec:

1. Carga configuración.
2. Resuelve Skills.
3. Carga Packs.
4. Prepara contexto.
5. Invoca OpenSpec Proposal.

---

## Resultado

OpenSpec genera:

```text
changes/

    add-remember-me/

        proposal.md

        design.md

        tasks.md

        specs/
```

---

# 126. Proposal.md

## Responsabilidad

Describe:

- qué se quiere cambiar
- por qué se necesita
- alcance funcional

---

## No debe contener

- código
- detalles de implementación prematuros

---

# 127. Design.md

## Responsabilidad

Documentar decisiones técnicas.

Incluye:

- arquitectura propuesta
- alternativas consideradas
- decisiones tomadas
- impacto técnico

---

## Objetivo

Permitir revisión antes de implementar.

---

# 128. Tasks.md

## Responsabilidad

Descomponer la implementación.

Ejemplo:

```text
- Crear modelo de sesión

- Añadir persistencia

- Implementar validación

- Crear tests
```

---

## Objetivo

Convertir una intención en trabajo ejecutable.

---

# 129. Specs Delta

## Objetivo

Definir cómo cambian los requisitos existentes.

---

Ejemplo:

Antes:

```text
Usuario inicia sesión.
```

Después:

```text
Usuario puede mantener sesión activa durante 30 días.
```

---

## Principio

Las especificaciones representan el cambio esperado.

---

# 130. Validación antes de Apply

## Objetivo

Evitar implementar cambios incorrectos.

---

Antes de ejecutar:

```bash
apply
```

debe existir una fase de validación.

---

## Validaciones

MazSpec/OpenSpec deben comprobar:

- propuesta completa
- diseño revisado
- tareas definidas
- specs coherentes
- dependencias resueltas

---

## Resultado

Cambio preparado para implementación.

---

# 131. Fase Apply

## Objetivo

Ejecutar la implementación definida.

---

## Proceso

MazSpec:

1. Resuelve contexto.
2. Carga Skills.
3. Selecciona Provider.
4. Invoca OpenSpec Apply.

---

## Responsabilidad

OpenSpec y el agente:

- modifican código
- ejecutan tareas
- aplican decisiones de diseño

---

## MazSpec no implementa

MazSpec nunca:

- escribe código directamente
- decide arquitectura
- sustituye al agente

---

# 132. Validación posterior

## Objetivo

Comprobar que la implementación cumple la especificación.

---

Puede incluir:

- compilación
- tests
- validaciones arquitectónicas
- revisión de reglas

---

## Fuente

La validación debe derivarse de:

- Specs
- Tasks
- Skills aplicables

---

# 133. Fase Archive

## Objetivo

Cerrar correctamente un cambio terminado.

---

## Proceso

MazSpec:

1. Prepara entorno.
2. Invoca OpenSpec Archive.

---

## Resultado

El cambio queda archivado y la trazabilidad se conserva.

---

# 134. Trazabilidad completa

Cada cambio debe permitir conocer:

- qué se pidió
- qué decisiones se tomaron
- qué tareas se realizaron
- qué conocimiento se utilizó
- qué versión de Skills participaron
- qué agente ejecutó la implementación

---

# 135. Principio final del Workflow

La regla fundamental:

```
Primero especificar.

Después diseñar.

Después implementar.

Finalmente archivar.
```

MazSpec añade conocimiento y gobierno.

OpenSpec mantiene el ciclo SDD.

El agente ejecuta la implementación.

# 136. Metadatos y Auditoría de Cambios

## Objetivo

Definir el sistema de metadatos asociado a cada cambio gestionado por MazSpec.

Los metadatos permiten garantizar:

- trazabilidad
- reproducibilidad
- auditoría
- análisis histórico
- control corporativo

---

# 137. Principios de Auditoría

El sistema debe permitir responder:

- ¿Quién creó este cambio?
- ¿Cuándo se creó?
- ¿Qué versión de MazSpec se utilizó?
- ¿Qué versión de OpenSpec participó?
- ¿Qué Skills estaban activas?
- ¿Qué Provider ejecutó la implementación?
- ¿Qué extensiones fueron utilizadas?

---

# 138. Archivo de Metadatos

Cada cambio deberá contener un archivo:

```text
metadata.yaml
```

ubicado dentro de:

```text
changes/

    change-id/

        proposal.md

        design.md

        tasks.md

        specs/

        metadata.yaml
```

---

# 139. Estructura del Metadata

Ejemplo:

```yaml
change:

  id: add-remember-me

  created: 2026-07-09T10:30:00

  status: proposed


mazspec:

  version: 1.0.0


openspec:

  version: 1.2.0


provider:

  name: claude

  version: 1.0.0


skills:

  - id: development-dotnet

    version: 1.2.0

  - id: security

    version: 2.0.1


schema:

  id: enterprise

  version: 1.0.0
```

---

# 140. Información del Proyecto

El metadata podrá incluir información del contexto.

Ejemplo:

```yaml
project:

  name: Inventario

  technology:

    - dotnet

    - sqlserver
```

---

# 141. Estado del Cambio

El cambio tendrá estados definidos.

Ejemplo:

```yaml
status:

  proposed

  approved

  applying

  completed

  archived
```

---

## Transiciones

Flujo permitido:

```text
proposed

↓

approved

↓

applying

↓

completed

↓

archived
```

---

# 142. Información de Ejecución

Durante Apply se podrán registrar datos adicionales.

Ejemplo:

```yaml
execution:

  started:

    2026-07-09T11:00:00


  finished:

    2026-07-09T11:25:00


  duration:

    25m
```

---

# 143. Consumo de Tokens y Métricas

## Objetivo

Permitir métricas de uso de agentes.

---

Opcionalmente se podrá registrar:

```yaml
metrics:

  tokens:

    input: 50000

    output: 12000
```

---

## Principio

Las métricas dependerán del Provider.

MazSpec únicamente define el contrato.

---

# 144. Auditoría de Skills

## Objetivo

Saber exactamente qué conocimiento utilizó un cambio.

---

Ejemplo:

```yaml
skills:

  loaded:

    - development-dotnet@1.2.0

    - clean-architecture@1.1.0
```

---

## Beneficio

Permite reproducir:

"¿Por qué el agente tomó esta decisión?"

---

# 145. Auditoría de Extensiones

También podrá registrarse:

```yaml
extensions:

  - pack-dotnet@1.2.0

  - schema-enterprise@1.0.0

  - provider-claude@1.0.0
```

---

# 146. Integración con Git

## Objetivo

Aprovechar sistemas de control de versiones cuando existan.

---

## Principio

MazSpec no depende de Git.

Puede funcionar sin Git.

---

## Cuando Git existe

Puede complementar la auditoría con:

- commit asociado
- branch
- autor
- diff

---

## Cuando Git no existe

El metadata sigue proporcionando trazabilidad básica.

---

# 147. Auditoría Corporativa

En entornos empresariales podrá existir un registro centralizado.

Ejemplo:

```text
MazSpec Audit Registry
```

Recibiendo:

- cambios creados
- versiones utilizadas
- extensiones aplicadas
- métricas

---

# 148. Privacidad

Los metadatos no deben almacenar:

- código fuente
- secretos
- información sensible

Solo deben almacenar información necesaria para trazabilidad.

---

# 149. Principio Final

Cada cambio debe ser explicable.

Debe poder responderse:

```
Qué cambió.

Por qué cambió.

Cómo se diseñó.

Qué conocimiento se utilizó.

Quién lo ejecutó.

Con qué versión.
```

MazSpec convierte el desarrollo asistido por IA en un proceso auditable y reproducible.

# 150. Validación y Quality Gates

## Objetivo

Definir los mecanismos de validación que garantizan que un cambio cumple las condiciones necesarias antes de avanzar dentro del workflow.

Los Quality Gates permiten:

- detectar errores antes de implementar
- mantener consistencia
- aplicar políticas corporativas
- asegurar trazabilidad

---

# 151. Principios de Validación

La validación debe cumplir:

- ejecutarse antes de fases críticas
- ser reproducible
- estar versionada
- derivarse de reglas conocidas
- no depender de decisiones manuales

---

# 152. Fases con Validación

MazSpec aplicará validaciones en diferentes momentos:

```text
Proposal

↓

Validation Gate

↓

Apply

↓

Implementation Validation

↓

Archive
```

---

# 153. Proposal Validation Gate

## Objetivo

Validar que una propuesta está preparada antes de permitir su implementación.

---

## Momento

Antes de:

```text
apply
```

---

## Validaciones mínimas

Debe comprobar:

- existe proposal.md
- existe design.md
- existen tasks.md
- las especificaciones delta son válidas
- el Schema utilizado es compatible
- las dependencias están resueltas

---

## Resultado

Estados posibles:

```text
VALID

WARNING

BLOCKED
```

---

# 154. Validación de Schema

## Objetivo

Garantizar que los documentos cumplen el Schema activo.

---

## Validaciones

Ejemplos:

- estructura correcta
- campos obligatorios
- formato esperado
- reglas del Schema

---

## Principio

El Schema es la autoridad sobre la estructura documental.

MazSpec no crea una validación paralela.

---

# 155. Validación de Skills

## Objetivo

Garantizar que el conocimiento requerido está disponible.

---

## Ejemplo

Una tarea requiere:

```yaml
skills:

 - security

 - dotnet
```

MazSpec comprobará:

- existencia
- versión
- compatibilidad

---

## Resultado

Si falta una Skill crítica:

```text
BLOCKED

Missing skill:

security@2.0.0
```

---

# 156. Validación de Políticas Corporativas

## Objetivo

Aplicar reglas definidas por la organización.

---

## Ejemplos

Bloquear:

- Providers no autorizados
- Schemas no aprobados
- Packs externos
- versiones antiguas

---

## Ejemplo

```yaml
policy:

  required:

    provider: claude

  forbidden:

    packs:

      - experimental-pack
```

---

# 157. Implementation Gate

## Objetivo

Validar que un cambio puede pasar a implementación.

---

## Requisitos

Antes de Apply:

Debe existir:

- Proposal aprobada
- Design revisado
- Tasks completas
- Contexto resuelto
- Provider disponible

---

## Resultado

```text
Ready to Apply
```

---

# 158. Validación durante Apply

## Objetivo

Comprobar que la implementación sigue la especificación.

---

## Puede incluir:

- compilación
- tests
- validaciones arquitectónicas
- análisis estático

---

## Principio

Las validaciones técnicas deben derivarse de:

- Tasks
- Rules
- Skills
- configuración del proyecto

---

# 159. Archive Gate

## Objetivo

Evitar archivar cambios incompletos.

---

## Validaciones

Antes de Archive:

Comprobar:

- implementación terminada
- validaciones ejecutadas
- tareas completadas
- estado correcto

---

# 160. Sistema de Reglas

## Objetivo

Permitir que organizaciones definan validaciones propias.

---

## Ejemplo

Una Skill puede aportar:

```text
security/rules

    no-secrets.md

    dependency-check.md
```

---

## Principio

Las reglas forman parte del conocimiento versionado.

No deben estar ocultas en el Core.

---

# 161. Extensibilidad de Validadores

## Objetivo

Permitir añadir validaciones futuras.

---

## Ejemplos

Nuevos validadores:

- seguridad
- arquitectura
- compliance
- calidad
- rendimiento

---

## Implementación

Un validador puede distribuirse como extensión.

Ejemplo:

```text
@empresa/security-validator
```

---

# 162. Resultado de Validaciones

Todas las validaciones deben producir un resultado estructurado.

Ejemplo:

```yaml
validation:

  status: success

  checks:

    - name: schema

      result: passed


    - name: security

      result: passed
```

---

# 163. Principio Final

Un cambio solo debe avanzar cuando:

```
El conocimiento está disponible.

La propuesta es correcta.

Las políticas se cumplen.

El entorno está preparado.
```

Los Quality Gates permiten que la velocidad de la IA conviva con el control necesario en equipos profesionales.

# 164. Distribución y Estructura del Ecosistema MazSpec

## Objetivo

Definir cómo se distribuye MazSpec, cómo se organizan sus componentes y dónde vive cada elemento.

El diseño debe permitir:

- instalación sencilla
- evolución independiente
- distribución corporativa
- separación de responsabilidades

---

# 165. Capas del Ecosistema

MazSpec estará compuesto por tres niveles principales:

```text
Core MazSpec

↓

Extensiones

↓

Configuración de uso
```

---

# 166. Distribución del Core

## Objetivo

Definir cómo se instala la plataforma base.

---

## Instalación

MazSpec se distribuirá como paquete npm.

Ejemplo:

```bash
npm install -g mazspec
```

---

## Contenido

La instalación global contiene:

- CLI
- Core
- Resolver
- Registry adapters
- Cache manager
- integración OpenSpec

---

## Principio

El Core evoluciona independientemente de las extensiones.

---

# 167. Estructura del Usuario

## Objetivo

Definir qué información pertenece al entorno local.

---

## Ubicación

```text
~/.mazspec/
```

---

## Estructura propuesta

```text
~/.mazspec/

    cache/

    providers/

    config/

    logs/

    registry/
```

---

## Contenido

### cache

Extensiones descargadas.

---

### providers

Integraciones instaladas localmente.

---

### config

Configuración personal del usuario.

---

### logs

Información de ejecución y auditoría.

---

### registry

Configuración de orígenes disponibles.

---

# 168. Estructura del Proyecto

## Objetivo

Definir qué permanece versionado.

---

## Proyecto:

```text
proyecto/

    openspec/

        config.yaml

        specs/

        changes/
```

---

## El proyecto contiene:

- especificaciones
- cambios
- referencias de versiones
- configuración mínima

---

## El proyecto NO contiene:

- Packs
- Skills instaladas
- Providers
- Cache
- configuración personal

---

# 169. Estructura Corporativa

## Objetivo

Definir dónde vive el conocimiento empresarial.

---

## Ejemplo

```text
Corporate Registry

    packs

    skills

    schemas

    providers
```

---

## Responsabilidad

La empresa mantiene:

- estándares
- reglas
- conocimiento aprobado

---

# 170. Paquetes npm

## Objetivo

Definir la distribución mediante paquetes.

---

## Paquete principal

```text
mazspec
```

Contiene:

- CLI
- Core

---

## Paquetes oficiales

Ejemplos:

```text
@mazspec/pack-dotnet

@mazspec/schema-enterprise

@mazspec/provider-claude
```

---

## Paquetes corporativos

Ejemplo:

```text
@empresa/security-pack

@empresa/architecture-pack
```

---

# 171. Instalación de Extensiones

## Objetivo

Definir cómo se incorporan extensiones.

---

## Ejemplo

```bash
mazspec install dotnet
```

---

## Internamente:

```text
Resolver

↓

Registry

↓

Download

↓

Cache Local

↓

Disponible
```

---

# 172. Sincronización de Equipos

## Objetivo

Permitir que varios desarrolladores trabajen con el mismo conocimiento.

---

## Flujo

Repositorio:

```text
openspec/config.yaml
```

contiene:

```yaml
packs:

 - dotnet@1.2.0

 - security@2.0.1
```

---

Nuevo desarrollador:

```bash
mazspec install
```

---

Resultado:

Mismo conocimiento.

Misma versión.

Mismo comportamiento.

---

# 173. Evolución de Componentes

## Objetivo

Permitir evolución independiente.

---

## Core

Evoluciona mediante:

```text
mazspec@version
```

---

## Extensiones

Evolucionan mediante:

```text
pack@version
```

---

## Schemas

Evolucionan mediante:

```text
schema@version
```

---

## Providers

Evolucionan mediante:

```text
provider@version
```

---

# 174. Compatibilidad

## Objetivo

Evitar incompatibilidades.

---

Cada extensión declara:

```yaml
compatibility:

  mazspec:

    ">=1.0"
```

---

MazSpec valida antes de cargar.

---

# 175. Principio Final

La arquitectura de distribución debe cumplir:

```
Core estable.

Conocimiento externo.

Proyecto versionado.

Usuario configurable.

Empresa gobernable.
```

MazSpec debe poder evolucionar durante años sin convertir el repositorio del proyecto en un almacén de configuración o conocimiento.

# 176. Roadmap de Implementación

## Objetivo

Definir la evolución progresiva de MazSpec desde una primera versión funcional hasta una plataforma corporativa completa.

El roadmap debe priorizar:

- valor temprano
- bajo riesgo
- arquitectura preparada para futuro
- validación progresiva

---

# 177. Fase 1 — Core Inicial

## Objetivo

Crear el núcleo mínimo funcional.

---

## Alcance

Implementar:

- CLI básica
- configuración de proyecto
- Extension Manifest
- Extension Loader
- Cache Local
- integración básica con OpenSpec

---

## Comandos iniciales

Soportar:

```bash
mazspec init

mazspec proposal

mazspec apply
```

---

## Resultado

Un proyecto puede utilizar MazSpec como capa sobre OpenSpec.

---

# 178. Fase 2 — Sistema de Extensiones

## Objetivo

Permitir distribuir conocimiento externamente.

---

## Implementar:

- Extension Model
- Registry Adapter
- instalación de extensiones
- versionado
- dependencias

---

## Resultado

Ejemplo:

```bash
mazspec install dotnet
```

instala una extensión reutilizable.

---

# 179. Fase 3 — Sistema de Skills

## Objetivo

Introducir conocimiento especializado para agentes.

---

## Implementar:

- carga de Skills
- resolución de versiones
- integración con Packs
- construcción de contexto

---

## Resultado

Los agentes reciben conocimiento versionado.

---

# 180. Fase 4 — Integración completa OpenSpec

## Objetivo

Cubrir completamente el workflow.

---

## Implementar:

- Proposal
- Design
- Tasks
- Validation
- Apply
- Archive

---

## Resultado

MazSpec proporciona una experiencia corporativa alrededor de OpenSpec sin modificar su motor.

---

# 181. Fase 5 — Providers

## Objetivo

Añadir independencia respecto a herramientas IA.

---

## Implementar:

- Provider Interface
- Provider Loader
- adapters iniciales

---

## Primeros Providers

Ejemplo:

- Claude
- Codex
- GitHub

---

## Resultado

El mismo proyecto puede ejecutarse con diferentes agentes.

---

# 182. Fase 6 — Gobierno Corporativo

## Objetivo

Preparar uso empresarial.

---

## Implementar:

- Registry corporativo
- políticas
- Packs obligatorios
- validaciones
- auditoría

---

## Resultado

Una empresa puede controlar estándares sin configurar cada equipo manualmente.

---

# 183. Fase 7 — Seguridad Avanzada

## Objetivo

Añadir confianza empresarial.

---

## Implementar:

- firmas de extensiones
- validación de origen
- permisos
- aislamiento
- control de scripts

---

## Resultado

MazSpec puede utilizarse en entornos regulados.

---

# 184. Fase 8 — Ecosistema

## Objetivo

Convertir MazSpec en una plataforma extensible.

---

## Capacidades futuras:

- Marketplace privado
- extensiones comunitarias
- validadores externos
- MCPs distribuidos
- automatización avanzada

---

# 185. Prioridad de Implementación

Orden recomendado:

```text
1. Core

2. Extensions

3. Skills

4. OpenSpec Integration

5. Providers

6. Governance

7. Security

8. Ecosystem
```

---

# 186. Principios de Evolución

MazSpec debe evolucionar sin romper:

- proyectos existentes
- extensiones publicadas
- configuraciones
- workflows

---

## Regla principal

Nuevas capacidades deben añadirse mediante:

```text
Extensiones
```

No mediante cambios constantes en el Core.

---

# 187. Primera Versión MVP

El MVP debería incluir únicamente:

- CLI
- Resolver
- Extension Loader
- Cache Local
- OpenSpec Adapter
- soporte de Skills básico

---

## No incluir inicialmente:

- Marketplace
- firmas
- auditoría avanzada
- múltiples Registry
- automatizaciones complejas

---

# 188. Resultado Final Esperado

La evolución completa permitirá:

```
Empresa

↓

Knowledge Registry

↓

MazSpec

↓

OpenSpec

↓

Agentes IA

↓

Desarrollo software
```

con:

- trazabilidad
- gobernanza
- conocimiento reutilizable
- independencia tecnológica

# 189. Architecture Decision Records (ADR)

## Objetivo

Registrar las decisiones arquitectónicas importantes de MazSpec.

Cada ADR documenta:

- la decisión tomada
- el contexto
- las alternativas consideradas
- las consecuencias

---

# ADR-001: OpenSpec como motor SDD

## Estado

Aceptado

---

## Contexto

MazSpec necesita proporcionar un workflow basado en especificaciones.

Crear un motor propio implicaría duplicar funcionalidad ya existente.

---

## Decisión

OpenSpec será el motor responsable del workflow Specification Driven Development.

MazSpec no implementará:

- Proposal
- Design
- Tasks
- Apply
- Archive

---

## Consecuencias positivas

- Se reutiliza una metodología existente.
- Se evita duplicar lógica.
- Se mantiene compatibilidad con evolución de OpenSpec.

---

## Consecuencias negativas

- MazSpec depende de la evolución de OpenSpec.
- Cambios internos requerirán adaptadores.

---

# ADR-002: MazSpec como capa de conocimiento y gobierno

## Estado

Aceptado

---

## Contexto

Los equipos necesitan aplicar conocimiento corporativo sin modificar continuamente las herramientas base.

---

## Decisión

MazSpec será una capa superior encargada de:

- resolver conocimiento
- gestionar extensiones
- aplicar políticas
- preparar contexto

---

## Consecuencia

OpenSpec permanece especializado en SDD.

MazSpec permanece especializado en conocimiento y gobierno.

---

# ADR-003: Extensiones fuera del Core

## Estado

Aceptado

---

## Contexto

El sistema debe evolucionar sin modificar continuamente la plataforma.

---

## Decisión

Toda capacidad adicional deberá distribuirse mediante extensiones.

Ejemplos:

- Packs
- Skills
- Providers
- Schemas
- MCPs

---

## Consecuencia

El Core permanece pequeño y estable.

---

# ADR-004: Skills abiertas

## Estado

Aceptado

---

## Contexto

Diferentes herramientas IA pueden consumir conocimiento de formas diferentes.

Crear un formato cerrado limitaría la evolución.

---

## Decisión

MazSpec no impondrá un sistema propietario de Skills.

Las Skills serán recursos abiertos proporcionados por extensiones.

---

## Consecuencia

Cada Provider puede adaptar cómo presentar las Skills al agente.

---

# ADR-005: Providers desacoplados

## Estado

Aceptado

---

## Contexto

El ecosistema de agentes IA cambia rápidamente.

Acoplar MazSpec a un proveedor concreto generaría dependencia tecnológica.

---

## Decisión

Los Providers existirán como extensiones independientes.

---

## Consecuencia

Añadir un nuevo agente requiere crear un Provider, no modificar el Core.

---

# ADR-006: Registry separado de Cache Local

## Estado

Aceptado

---

## Contexto

La distribución y almacenamiento local tienen responsabilidades diferentes.

---

## Decisión

Registry:

Responsable de encontrar y distribuir extensiones.

Cache:

Responsable de almacenar extensiones instaladas.

---

## Consecuencia

Se pueden cambiar fuentes de distribución sin modificar el almacenamiento local.

---

# ADR-007: Proyecto contiene referencias, no conocimiento

## Estado

Aceptado

---

## Contexto

Copiar Skills y conocimiento dentro del proyecto provoca duplicidad y problemas de actualización.

---

## Decisión

El proyecto únicamente declara dependencias.

Ejemplo:

```yaml
packs:

  - dotnet@1.2.0
```

---

## Consecuencia

El conocimiento puede evolucionar centralizadamente.

---

# ADR-008: Providers no forman parte del proyecto

## Estado

Aceptado

---

## Contexto

Los Providers dependen del entorno del desarrollador.

---

## Decisión

Los Providers viven en:

```text
~/.mazspec/providers
```

---

## Consecuencia

Un proyecto no queda ligado a Claude, Codex u otra herramienta.

---

# ADR-009: TypeScript como lenguaje del Core

## Estado

Aceptado

---

## Contexto

MazSpec necesita:

- CLI multiplataforma
- distribución npm
- sistema de extensiones sencillo

---

## Decisión

El Core se implementará en:

```text
TypeScript + Node.js
```

---

## Consecuencia

Se facilita:

- publicación
- extensibilidad
- integración con ecosistema npm

---

# ADR-010: Versionado obligatorio

## Estado

Aceptado

---

## Contexto

El conocimiento aplicado debe ser reproducible.

---

## Decisión

Todas las extensiones deberán tener versión.

Ejemplo:

```text
security@2.0.1
```

---

## Consecuencia

Un cambio puede reconstruirse con el mismo contexto utilizado originalmente.

---

# ADR-011: Validación antes de Apply

## Estado

Aceptado

---

## Contexto

Aplicar cambios sin revisar la propuesta puede producir implementaciones incorrectas.

---

## Decisión

Debe existir una fase de validación previa a Apply.

---

## Consecuencia

Se mantiene el principio:

```text
Diseñar antes de implementar
```

---

# ADR-012: Agnosticismo de agentes IA

## Estado

Aceptado

---

## Contexto

El ecosistema IA evolucionará continuamente.

---

## Decisión

MazSpec no dependerá de ningún agente concreto.

---

## Consecuencia

Los agentes son intercambiables.

---

# 190. Principio final de arquitectura

Las decisiones fundamentales de MazSpec quedan resumidas en:

```
OpenSpec define el proceso.

MazSpec proporciona conocimiento.

Extensiones proporcionan capacidades.

Providers adaptan herramientas.

Los agentes ejecutan.
```

Estas decisiones deben mantenerse como referencia antes de realizar cambios arquitectónicos importantes.

# 191. Ejemplo Completo de Uso End-to-End

## Objetivo

Mostrar el ciclo completo de trabajo utilizando MazSpec en un entorno corporativo.

El ejemplo representa un equipo que desarrolla una aplicación utilizando conocimiento corporativo versionado.

---

# 192. Escenario

Una empresa tiene definidos estándares para desarrollo backend.

Dispone de:

```text
@empresa/dotnet-pack

@empresa/security-pack

@empresa/architecture-schema
```

---

Estos recursos contienen:

## Dotnet Pack

Incluye:

- arquitectura recomendada
- convenciones .NET
- patrones internos
- testing

---

## Security Pack

Incluye:

- reglas de seguridad
- validadores
- restricciones

---

## Architecture Schema

Define:

- estructura documental
- requisitos de diseño
- formato de especificaciones

---

# 193. Publicación Corporativa

La empresa publica:

```text
@empresa/dotnet-pack@2.0.0

@empresa/security-pack@1.5.0

@empresa/architecture-schema@1.0.0
```

---

El Registry corporativo mantiene estas versiones disponibles.

---

# 194. Inicialización del Proyecto

Un nuevo proyecto comienza.

El repositorio contiene únicamente:

```text
openspec/

    config.yaml
```

---

Configuración:

```yaml
packs:

  - @empresa/dotnet-pack@2.0.0

  - @empresa/security-pack@1.5.0


schema:

  @empresa/architecture-schema@1.0.0
```

---

El proyecto no contiene:

- Skills copiadas
- Providers
- herramientas IA
- configuración personal

---

# 195. Preparación del Entorno

El desarrollador ejecuta la preparación del entorno.

MazSpec:

1. Lee configuración.
2. Resuelve dependencias.
3. Consulta Registry.
4. Descarga extensiones.
5. Guarda en Cache Local.
6. Carga Skills disponibles.

---

Resultado:

```text
~/.mazspec/

    cache/

        dotnet-pack@2.0.0

        security-pack@1.5.0
```

---

# 196. Creación de una Propuesta

El equipo necesita añadir una nueva funcionalidad:

```text
Añadir autenticación multifactor
```

---

MazSpec prepara:

- contexto del proyecto
- Skills aplicables
- reglas corporativas
- Schema activo

---

OpenSpec genera:

```text
changes/

    add-mfa/

        proposal.md

        design.md

        tasks.md

        specs/
```

---

# 197. Aplicación de Skills

Durante Proposal y Design se utilizan:

```text
security@1.5.0

dotnet@2.0.0

architecture-schema@1.0.0
```

---

Estas Skills aportan:

- restricciones
- recomendaciones
- patrones aprobados

---

El agente no recibe conocimiento genérico solamente.

Recibe contexto gobernado.

---

# 198. Validación Antes de Implementar

Antes de Apply:

MazSpec ejecuta Quality Gates.

Comprueba:

```text
✓ Proposal válida

✓ Design completo

✓ Tasks definidas

✓ Schema correcto

✓ Security Pack disponible
```

---

Resultado:

```text
READY TO APPLY
```

---

# 199. Implementación

Se ejecuta Apply.

Flujo:

```text
MazSpec

↓

OpenSpec

↓

Provider

↓

Agente IA
```

---

El agente:

- modifica código
- implementa tareas
- aplica decisiones de diseño

---

MazSpec no modifica código directamente.

---

# 200. Validación Posterior

Después de la implementación:

Se ejecutan validaciones:

- compilación
- tests
- reglas de seguridad
- validaciones arquitectónicas

---

Resultado:

```text
Implementation completed
```

---

# 201. Auditoría del Cambio

Se genera:

```text
metadata.yaml
```

Ejemplo:

```yaml
change:

  id: add-mfa


skills:

  - security@1.5.0

  - dotnet@2.0.0


provider:

  claude


status:

  completed
```

---

Ahora es posible saber:

- qué se hizo
- con qué conocimiento
- con qué agente
- con qué versiones

---

# 202. Archive

Cuando el cambio termina:

OpenSpec Archive almacena el cambio finalizado.

---

Resultado:

```text
changes/

    archive/

        add-mfa/
```

---

El conocimiento generado queda disponible para futuras evoluciones.

---

# 203. Nuevo Desarrollador

Un nuevo miembro se incorpora.

No necesita configurar manualmente:

- Skills
- reglas
- herramientas
- estándares

---

Simplemente obtiene el proyecto y ejecuta la preparación del entorno.

MazSpec reconstruye el contexto correcto.

---

# 204. Resultado del Modelo

El flujo completo consigue:

```
Empresa

↓

Conocimiento versionado

↓

Proyecto

↓

MazSpec

↓

OpenSpec

↓

Agente IA

↓

Código
```

---

# 205. Principio Final

El objetivo de MazSpec no es sustituir al agente.

El objetivo es garantizar que cualquier agente trabaje con:

- el conocimiento correcto
- las reglas correctas
- la versión correcta
- el contexto correcto

permitiendo desarrollo asistido por IA a escala empresarial.

# 206. Modelo de Configuración MazSpec

## Objetivo

Definir cómo los proyectos y entornos configuran MazSpec.

La configuración debe permitir:

- declarar conocimiento requerido
- definir versiones
- seleccionar Schemas
- aplicar políticas
- preparar integraciones futuras

---

# 207. Principios de Configuración

La configuración debe cumplir:

- ser declarativa
- ser versionable
- ser sencilla
- no contener secretos
- no contener configuración personal
- ser independiente del Provider

---

# 208. Ubicación de Configuración

MazSpec tendrá diferentes niveles de configuración.

---

## Configuración de Proyecto

Ubicación:

```text
proyecto/

    mazspec.yaml
```

---

Contiene información compartida por el equipo.

Debe estar versionada.

---

## Configuración Usuario

Ubicación:

```text
~/.mazspec/config.yaml
```

---

Contiene:

- preferencias personales
- cache
- providers disponibles
- configuración local

No debe versionarse.

---

## Configuración Corporativa

Ubicación:

Registry corporativo.

Contiene:

- Packs obligatorios
- políticas
- Schemas aprobados

---

# 209. Archivo mazspec.yaml

Ejemplo:

```yaml
project:

  name: inventario


packs:

  - id: dotnet

    version: 2.0.0


  - id: security

    version: 1.5.0


schema:

  id: enterprise

  version: 1.0.0
```

---

# 210. Declaración de Skills

Las Skills no se copian al proyecto.

El proyecto declara los Packs que las contienen.

Ejemplo:

```yaml
packs:

  - dotnet@2.0.0

  - security@1.5.0
```

---

MazSpec resuelve:

```text
Pack

↓

Skills

↓

Contexto agente
```

---

# 211. Configuración de Políticas

Ejemplo:

```yaml
policies:

  security:

    required: true


  external_extensions:

    allowed: false
```

---

Permite que una empresa controle:

- extensiones permitidas
- fuentes aceptadas
- reglas obligatorias

---

# 212. Configuración de Registry

Ejemplo:

```yaml
registries:

  - name: corporate

    type: npm

    scope: "@empresa"
```

---

El proyecto no necesita conocer:

- URLs
- credenciales
- configuración interna

---

# 213. Configuración de Schemas

Ejemplo:

```yaml
schemas:

  default:

    id: enterprise

    version: 1.0.0
```

---

El Schema controla:

- estructura documental
- validaciones
- convenciones

---

# 214. Configuración de Providers

Importante:

Los Providers NO pertenecen al proyecto.

---

El proyecto solamente puede declarar restricciones.

Ejemplo:

```yaml
providers:

  allowed:

    - claude

    - codex
```

---

La instalación real vive en:

```text
~/.mazspec/providers
```

---

# 215. Configuración MCP futura

MazSpec debe estar preparado para integrar MCPs.

Ejemplo futuro:

```yaml
mcps:

  allowed:

    - github

    - database

    - documentation
```

---

La configuración solamente declara capacidades.

La instalación pertenece al entorno.

---

# 216. Resolución de Configuración

Cuando MazSpec inicia:

Orden de resolución:

```
Configuración corporativa

↓

Configuración proyecto

↓

Configuración usuario

↓

Valores por defecto
```

---

Las capas superiores pueden restringir las inferiores.

---

# 217. Conflictos de Configuración

Ejemplo:

Proyecto:

```yaml
security:

  required: false
```

Empresa:

```yaml
security:

  required: true
```

---

Resultado:

```text
BLOCKED

Corporate policy overrides project configuration
```

---

# 218. Principio Final

La configuración de MazSpec debe definir:

```
Qué conocimiento usar.

Qué versiones usar.

Qué reglas aplicar.

Qué restricciones existen.
```

Nunca debe definir:

```
Cómo trabaja un agente concreto.
```

El proyecto declara intención.

MazSpec resuelve el entorno.

# 219. Diseño de Schemas Personalizados

## Objetivo

Definir cómo MazSpec permite crear y gestionar Schemas personalizados manteniendo compatibilidad con OpenSpec.

Los Schemas permiten adaptar:

- estructura documental
- validaciones
- requisitos corporativos
- convenciones de trabajo

sin modificar el motor base.

---

# 220. Principios de los Schemas

Los Schemas deben cumplir:

- ser versionables
- ser externos al Core
- ser distribuibles mediante extensiones
- mantener compatibilidad con OpenSpec
- poder evolucionar independientemente

---

# 221. Relación entre OpenSpec y Schemas MazSpec

## Principio fundamental

OpenSpec sigue siendo la autoridad del workflow.

MazSpec no reemplaza:

```text
proposal.md

design.md

tasks.md
```

---

Inicialmente:

```text
OpenSpec Schema

↓

MazSpec Extension Layer

↓

Validaciones adicionales
```

---

# 222. Schema Base OpenSpec

MazSpec debe soportar el Schema estándar de OpenSpec.

Ejemplo conceptual:

```text
openspec-default
```

---

Este Schema define:

- estructura de cambios
- documentos requeridos
- flujo esperado

---

# 223. Schemas Corporativos

Una organización puede crear:

Ejemplo:

```text
@empresa/architecture-schema@1.0.0
```

---

Este Schema puede añadir:

- campos obligatorios
- documentos adicionales
- reglas internas
- validaciones

---

# 224. Estructura de un Schema

Ejemplo:

```text
schema-enterprise/

    schema.yaml

    templates/

    validators/

    rules/

    examples/
```

---

# 225. Archivo schema.yaml

Ejemplo:

```yaml
schema:

  id: enterprise

  version: 1.0.0


extends:

  - openspec-default


requirements:

  proposal:

    required: true


  design:

    required: true


  tasks:

    required: true
```

---

# 226. Herencia de Schemas

## Objetivo

Evitar duplicar definiciones.

---

Un Schema puede extender otro.

Ejemplo:

```yaml
extends:

  - openspec-default
```

---

Resultado:

```text
OpenSpec Schema

+

Reglas corporativas

=

Enterprise Schema
```

---

# 227. Campos Adicionales

Un Schema puede añadir información.

Ejemplo:

```yaml
proposal:

  required_fields:

    - business_owner

    - impact_analysis
```

---

Resultado:

proposal.md debe incluir:

```markdown
## Business Owner

## Impact Analysis
```

---

# 228. Validadores Personalizados

Los Schemas pueden incluir validadores.

Ejemplo:

```text
validators/

    architecture-validator

    security-validator
```

---

Un validador puede comprobar:

- nomenclatura
- estructura
- reglas técnicas
- compliance

---

# 229. Templates

Un Schema puede proporcionar plantillas.

Ejemplo:

```text
templates/

    proposal.md

    design.md

    tasks.md
```

---

Importante:

Las plantillas no sustituyen OpenSpec.

Solo ayudan a generar documentación consistente.

---

# 230. Versionado de Schemas

Los Schemas deben versionarse.

Ejemplo:

```text
enterprise-schema@1.2.0
```

---

Un cambio debe registrar:

```yaml
schema:

 id: enterprise

 version: 1.2.0
```

---

Esto permite reproducibilidad.

---

# 231. Distribución de Schemas

Los Schemas se distribuyen como extensiones.

Ejemplo:

```text
@empresa/schema-enterprise
```

---

Pueden instalarse desde:

- npm
- registry corporativo
- repositorio interno

---

# 232. Resolución de Schema

Cuando existe un proyecto:

```yaml
schema:

 id: enterprise

 version: 1.0.0
```

MazSpec:

1. Busca Schema.
2. Valida compatibilidad.
3. Carga reglas.
4. Aplica validadores.

---

# 233. Compatibilidad

Un Schema debe declarar:

```yaml
compatibility:

  openspec:

    ">=1.0"
```

---

Si no existe compatibilidad:

```text
Schema incompatible
```

---

# 234. Evolución futura

Los Schemas podrán evolucionar para incluir:

- nuevos documentos
- nuevos validadores
- reglas de negocio
- integraciones MCP
- controles de seguridad

---

Sin modificar:

- Core MazSpec
- OpenSpec
- Providers

---

# 235. Principio Final

Los Schemas representan la forma de trabajar de una organización.

OpenSpec define el proceso base.

MazSpec permite adaptar ese proceso mediante Schemas versionados.

La regla:

```
OpenSpec define el estándar.

La empresa define sus extensiones.

MazSpec las aplica.
```

