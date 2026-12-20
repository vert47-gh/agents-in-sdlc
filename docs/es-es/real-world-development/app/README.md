---
slug: es-es/real-world-development/app
title: "Aplicación GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** es una aplicación de escritorio basada en Copilot CLI que reúne el desarrollo dirigido por agentes en un espacio de trabajo específico. Añade sesiones de agente en paralelo, modos de sesión intercambiables, canvases compartidos y gestión nativa de incidencias y pull requests de GitHub, incluido **Agent Merge**, que guía un pull request durante la actualización de la rama base, la revisión de comentarios, la corrección de comprobaciones de integración continua (CI) y la fusión.

El taller recorre un flujo de trabajo continuo en Tailspin Toys:

1. Prepara el proyecto, instala la aplicación, conecta el repositorio y explora el espacio de trabajo y el backlog preparado.
2. Haz un cambio pequeño en las valoraciones por estrellas, revísalo en el navegador y fusiona manualmente tu primer pull request (PR).
3. Empieza por la incidencia de filtrado, define el enfoque en modo **Plan**, impleméntalo en modo **Autopilot** y revísalo en modo **Interactive**.
4. Actualiza las instrucciones del repositorio y aplícalas al trabajo de filtrado.
5. Personaliza la aptitud existente `quality-checks` y úsala para ejecutar las comprobaciones del proyecto.
6. Añade el servidor Model Context Protocol (MCP) de Playwright y úsalo para explorar el filtrado en un navegador.
7. Crea un agente personalizado de control de calidad (QA) y úsalo para revisar requisitos, cobertura y evidencias de verificación.
8. Revisa el cambio completo de filtrado y usa Agent Merge para el segundo PR.
9. Comprueba si los canvases están disponibles, usa Database Explorer y crea y prueba un canvas de clasificación respaldado por el repositorio. Si no están disponibles las funciones necesarias, registra el bloqueo, usa la alternativa de solo lectura o continúa con el resumen.

Para centrar el taller, crearás dos PR: uno para las valoraciones por estrellas y otro para el filtrado, con las actualizaciones de instrucciones, la aptitud, el perfil de QA y las pruebas. Empieza cada PR desde `main` actualizado. El filtrado y el flujo de calidad comparten una sesión, un worktree y una rama para que puedas aprovechar el trabajo anterior al explorar cada herramienta. El ejercicio final del canvas permanece en su propia sesión para que puedas centrarte en crear y probar la superficie compartida, en lugar de repetir el flujo del PR.

## Lecciones

| Lección | Tema | Descripción |
|--------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Instala Node.js y crea tu copia del proyecto Tailspin Toys |
| [1. Instala la aplicación Copilot][ex1] | Configuración | Instala la aplicación, conecta el proyecto y familiarízate con el espacio de trabajo |
| [2. Añade valoraciones por estrellas: un cambio rápido][ex2] | Primer cambio | Muestra las valoraciones existentes y el estado sin valoración; después, fusiona el PR 1 |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica la funcionalidad desde su incidencia, impleméntala con Autopilot y revísala en Interactive |
| [4. Guía a Copilot con instrucciones personalizadas][ex4] | Contexto | Explora y actualiza las instrucciones y aplícalas al filtrado |
| [5. Personaliza y usa una aptitud de comprobaciones de calidad][ex5] | Comprobaciones repetibles | Explora la aptitud existente, cambia el formato del informe y ejecútala |
| [6. Valida la funcionalidad con Playwright MCP][ex6] | Observación en el navegador | Configura MCP desde Customize e inspecciona el comportamiento del filtrado |
| [7. Crea y usa un agente de QA][ex7] | Requisitos y cobertura | Crea y selecciona un perfil especializado y reúne las evidencias finales de verificación |
| [8. Crea y fusiona el PR de la funcionalidad][ex8] | Revisión y fusión | Revisa el filtrado, las instrucciones, la aptitud, el perfil de QA y las pruebas; después, usa Agent Merge para el segundo PR |
| [9. Explora y crea canvases][ex9] | Colaboración | Usa Database Explorer y crea y prueba un canvas de clasificación respaldado por el repositorio |
| [10. Resumen y siguientes pasos][ex10] | Resumen | Repasa el flujo de trabajo, los materiales creados y otros recursos |

## Requisitos previos

Antes de participar en este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Un equipo con **macOS, Linux o Windows**
- [ ] [Git instalado][install-git] en el equipo

> [!TIP]
> ¿No tienes un plan de pago? El alumnado verificado puede obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que se usan en este taller.

> [!NOTE]
> Como la aplicación Copilot se ejecuta en tu propio equipo y no en un Codespace, el [ejercicio de requisitos previos][ex0] explica cómo instalar Node.js y crear tu copia del proyecto antes de instalar la aplicación.

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**. Es una directiva independiente de la de Copilot CLI.

## Empieza

**[Empieza por los requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
