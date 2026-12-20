---
title: "Lección 2 - Añade valoraciones por estrellas: un cambio rápido"
description: "Inicia tu primera sesión de agente en la aplicación GitHub Copilot, haz un pequeño cambio en las tarjetas de los juegos y fusiónalo como tu primer pull request."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Ya has explorado el espacio de trabajo y probado un chat rápido. Ahora iniciarás una **sesión de agente** y harás tu primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primer pull request.

En esta lección:

- iniciarás una sesión de agente y aprenderás cómo se estructura.
- pedirás al agente que haga un cambio pequeño y concreto en el proyecto.
- revisarás el cambio en la vista de diff del espacio de trabajo.
- ejecutarás la aplicación en local para comprobar el cambio en el navegador.
- abrirás y fusionarás tu primer pull request.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como ejercicio inicial, pedirás al agente que muestre la valoración existente en cada tarjeta. Es un cambio pequeño e independiente, perfecto para tu primera sesión.

## Anatomía de una sesión

Una **sesión** es una conversación con un agente que se ejecuta en su propio espacio de trabajo aislado. Cada sesión recibe un **worktree y una rama de Git propios**, lo que permite ejecutar varias sesiones a la vez —por ejemplo, una para añadir una funcionalidad y otra para corregir un error— sin que sus cambios entren en conflicto. Las sesiones aparecen en la barra lateral, agrupadas por repositorio; selecciona una para cambiar a ella.

En una sesión verás tres elementos: la **conversación** con el agente, la **actividad de las herramientas** mientras explora y edita archivos, y la lista de **archivos modificados** con sus diff.

## Inicia una sesión y solicita el cambio

Iniciemos una sesión para explorar el proyecto e implementar la funcionalidad. Durante la [configuración de la aplicación][prior-lesson], añadiste el proyecto desde su repositorio de GitHub. Crearemos una sesión para ese repositorio y solicitaremos el cambio.

1. Vuelve a la aplicación GitHub Copilot o ábrela.
2. Selecciona **+** en la parte superior de la barra lateral para iniciar una sesión.
3. Selecciona `tailspin-toys` como repositorio.
4. Elige un **new working tree** y el modo **Interactive** debajo del cuadro del prompt. Usa este prompt para solicitar el cambio:

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. Pulsa <kbd>Enter</kbd> para enviar el prompt a Copilot.

La aplicación Copilot empieza por crear un worktree, una copia aislada del proyecto. Después, explora el proyecto, localiza los archivos que debe actualizar para añadir la funcionalidad y crea el código necesario. ¡Ya has añadido una función con la aplicación Copilot!

## Revisa el diff

Debes revisar todos los cambios generados por IA antes de fusionarlos, aunque sean pequeños. Inspecciona los cambios en la aplicación Copilot.

1. Selecciona **Toggle review panel** en la esquina superior derecha. En el panel que se abre, selecciona **Changes** para ver los archivos modificados y sus diff.

    ![Barra de herramientas superior de la aplicación GitHub Copilot con una flecha que señala el botón Toggle review panel, a la derecha de Create PR](../../../_images/app-2-review-panel.png)

2. Deberías ver código añadido a `GameCard.astro`, el archivo principal que se usa para mostrar los detalles de los juegos. Debería parecerse a este pequeño bloque: muestra la valoración cuando existe y `No rating yet` cuando `starRating` es `null`.

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Como todas las herramientas de IA generativa, Copilot es probabilístico, no determinista; por eso, el código exacto puede variar respecto al ejemplo, aunque debería ser parecido.

## Comprueba los cambios

Revisa los resultados de las comprobaciones automatizadas del agente antes de abrir un navegador. Confirma que las pruebas cubren tanto `starRating` con un valor numérico como la alternativa para `null`. Un requisito previo ausente o una comprobación omitida no cuentan como superados; revisa cualquier solicitud de instalación antes de aprobarla.

No basta con leer el código y dar por hecho que funciona. Pide a Copilot que abra el sitio web para examinar la interfaz actualizada. Puede iniciar el sitio y abrirlo en un canvas de navegador.

> [!TIP]
> Un canvas es un widget interactivo disponible dentro de la aplicación Copilot. Más adelante explorarás canvases personalizados e incluso crearás uno, pero por ahora usaremos el canvas de navegador integrado.

1. Usa este prompt para pedir a Copilot que inicie la aplicación y abra la página en el canvas de navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, se iniciará la aplicación y se abrirá una ventana del navegador dentro de Copilot.
3. Confirma que las tarjetas con valoración muestran su valor sobre cinco.
4. Cuando termines, pide a Copilot que detenga el servidor de desarrollo de esta sesión y cierre el canvas:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Abre y fusiona tu primer pull request

Ya has creado la funcionalidad. Ahora abre un pull request (PR) para fusionar el código en el proyecto.

1. Selecciona **Create PR** en la esquina superior derecha.
2. Si se te solicita, selecciona **Sign in with your browser** y sigue las instrucciones para autenticarte.
3. Si Copilot explica que la directiva del repositorio requiere una incidencia asociada antes de crear el PR, confirma que debe seguir ese proceso.
4. Copilot empezará a crear el PR.
5. Selecciona la burbuja **PR** que aparece sobre el chat para abrirlo en el panel de revisión. Puedes revisar el PR ahí.
6. Cuando esté listo, selecciona **Ready to merge**.
7. En el cuadro de diálogo, selecciona **Merge pull request** para fusionarlo.

## Resumen y siguientes pasos

¡Enhorabuena! Has publicado tu primer cambio con la aplicación GitHub Copilot. En esta lección:

- iniciaste una sesión de agente y aprendiste cómo se estructuran las sesiones.
- dirigiste al agente para que hiciera un cambio pequeño y concreto en las tarjetas.
- revisaste el cambio en la vista de diff del espacio de trabajo.
- ejecutaste la aplicación en local para comprobar la valoración por estrellas en el navegador.
- abriste el primer PR, revisaste sus comprobaciones y lo fusionaste explícitamente.

Ahora [empezarás por la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para crear una funcionalidad más amplia.

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Gestionar incidencias y pull requests con la aplicación GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instala-y-configura-la-aplicacion-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
