---
title: "Lección 8 - Crea y fusiona el PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la aptitud, el perfil de QA y las pruebas; después, crea un PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la aptitud, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ahora toca revisarlos juntos y abrir un pull request. Fusionaste manualmente el PR de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la aptitud y el agente de QA en varios PR. Para simplificar el taller, has mantenido el flujo completo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incluirá en este PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás el cambio completo de la funcionalidad y las evidencias de verificación.
- crearás el PR del filtrado.
- activarás Agent Merge solo después de revisarlo y confirmarás que se ha fusionado.

## Escenario

Durante el flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante del PR y mantener el control del desarrollador sobre la autorización de fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar un pull request. Al activarlo, Copilot resuelve los bloqueos del PR —por ejemplo, corrige comprobaciones de integración continua (CI) fallidas, responde a comentarios de revisión y vuelve a aplicar los cambios sobre la rama base cuando sea necesario— y, después, activa la fusión automática de GitHub si el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de esa tarea. Revisa el trabajo y confirma que está listo antes de activarlo.

## Usa Agent Merge para gestionar el PR

Ya tienes el código. Revísalo, crea el PR y deja que Agent Merge gestione el resto.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente con `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea un PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua del PR. Cuando todas las comprobaciones se superen, lo fusionará.
7. Confirma que Copilot muestra un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si se bloquea, lee el motivo y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: la generación y verificación del código y, ahora, el proceso del pull request. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionaste el cambio completo de la funcionalidad y las evidencias de verificación.
- creaste el PR del filtrado.
- activaste Agent Merge después de revisar el PR y confirmaste que se fusionó.

Ahora explorarás otros [comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional en la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
