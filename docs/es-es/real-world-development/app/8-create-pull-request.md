---
title: "Lección 8 - Crea y fusiona el PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la aptitud, el perfil de QA y las pruebas; después, crea un PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones y de la aptitud, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ahora toca revisarlos juntos y abrir un pull request. Fusionaste manualmente el PR de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las actualizaciones de instrucciones y de la aptitud y el agente de QA en varios PR. Para simplificar el taller, has mantenido el flujo completo de filtrado y calidad en una sesión y una rama, y todo ese trabajo se incluirá en este PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás el PR completo de la funcionalidad y las evidencias de verificación.
- autorizarás Agent Merge solo después de revisarlo y confirmarás que el PR se ha fusionado.

## Escenario

Durante el flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante del PR y mantener el control del desarrollador sobre la autorización de fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para integrar un pull request en la aplicación GitHub Copilot. Al activarlo, la sesión de la aplicación lee el PR y resuelve los bloqueos: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y actualiza la rama base cuando hace falta. Lo fusiona en cuanto GitHub lo permite. Se ejecuta en segundo plano, continúa aunque reinicies la aplicación y se desactiva cuando el pull request se fusiona.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esa tarea, pero su capacidad para editar código y fusionarlo sigue necesitando tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para fusionar.

## Usa Agent Merge para gestionar el PR

Ya tienes el código creado y revisado. Deja que Agent Merge gestione el PR.

1. Usa el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable no lo inicia por sí solo.

Agent Merge empezará a trabajar. Hará lo siguiente:

- Creará el pull request con un título y una descripción.
- Si iniciaste la sesión desde una incidencia, la incluirá en el cuerpo de la descripción.
- Actualizará la rama o gestionará posibles conflictos de fusión con la rama de destino.
- Supervisará el proceso de CI para comprobar que se superen todas las comprobaciones.
- Supervisará los comentarios de otros desarrolladores o de la revisión de código de Copilot y actualizará el PR para resolverlos.
- Puede fusionar automáticamente el PR cuando se haya completado correctamente todo el proceso.

Permitiremos que Agent Merge fusione el PR cuando se hayan superado todas las comprobaciones.

5. Revisa el diff del PR y las evidencias de verificación antes de conceder permiso para fusionar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** está marcado.
8. Pide explícitamente al agente que lo fusione:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Sigue el proceso y resuelve cualquier bloqueo que indique el agente. Confirma que el estado del PR es **Merged** antes de continuar; habilitar el permiso o ver que el agente está trabajando no confirma que la fusión haya terminado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: la generación y verificación del código y, ahora, el proceso del pull request. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionaste el PR completo de la funcionalidad y las evidencias de verificación.
- autorizaste Agent Merge después de revisar el trabajo y confirmaste que el PR se había fusionado.

Ahora [usarás un canvas existente y crearás un canvas de clasificación][next-lesson] para explorar una forma más completa de revisar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y pull requests con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
