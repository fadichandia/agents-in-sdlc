---
title: "Ejercicio 2 - Agente de nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente pocas organizaciones, si alguna, no tengan problemas con la deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funcionalidades que llevan mucho tiempo en la lista de trabajo pendiente porque no ha habido tiempo para implementarlas. El agente de nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente termina su trabajo, genera una solicitud de incorporación de cambios en borrador para que una persona desarrolladora la revise. Esto permite delegar tareas tediosas y acelerar el proceso de desarrollo, y libera a las desarrolladoras y desarrolladores para centrarse en aspectos de mayor alcance.

Explorarás las siguientes capacidades con el agente de nube de Copilot:

- personalizar el entorno para generar código.
- garantizar operaciones seguras.
- comprender la importancia de definir incidencias con alcance claro.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere resolver. Las personas contratadas para crear la primera versión del sitio dejaron la documentación en un estado poco adecuado, y eso significa que carece por completo de ella. Como primer paso, quieren que se añadan comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre juegos relacionados, es decir, otros títulos de la misma categoría, para que las personas puedan seguir navegando. No necesitan una implementación pulida todavía; solo quieren algo que puedan usar para realizar pruebas de aceptación de la experiencia de usuario. Esta tarea bloquea otros trabajos, pero hay otras incidencias de mayor prioridad en este momento.

Ambas tareas pueden despriorizarse fácilmente y son buenas candidatas para asignarlas al agente de nube de Copilot. El agente puede trabajar en ellas de forma asincrónica, permitir que el desarrollador se centre en otras tareas y, después, volver para revisar su trabajo y comprobar que todo sea correcto.

## Introducción al agente de nube de GitHub Copilot

El [agente de nube de GitHub Copilot][copilot-agents] puede realizar tareas en segundo plano, de forma similar a una persona desarrolladora. Igual que al trabajar con una persona, puedes hacerlo de varios modos, por ejemplo, [asignando una incidencia de GitHub a Copilot][assign-issue]. Cuando se asigna, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, configura un entorno y comienza a trabajar en la tarea. Puedes examinar la sesión de Copilot mientras está en curso o después de finalizarla. Cuando esté listo para que revises la solución propuesta, te etiquetará en la solicitud de incorporación de cambios.

## Importancia de las instrucciones bien delimitadas

No hay magia en GitHub Copilot: no te permite saltarte el pensamiento. Incluso las operaciones aparentemente sencillas tienen complejidad cuando se examinan, así que [ten cuidado al delimitar las tareas del agente de nube][cloud-agent-best-practices]. Trátalo como a una pareja de programación con IA: trabaja por etapas, aprende, prueba y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por la incorporación de IA generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores introdujeron las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado una práctica de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md`; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente de nube, revisa en modo solo lectura los archivos de instrucciones incluidos en este repositorio para localizar su efecto más adelante.

Abre los archivos siguientes en la interfaz web de GitHub de tu repositorio o en un Codespace si ya tienes uno:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre convenciones TypeScript y comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que delimita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente de nube en la siguiente sección, observa en la solicitud de incorporación de cambios resultante los comentarios TSDoc, las convenciones TypeScript y los encabezados de comentario. Proceden de estos archivos de instrucciones. Se volverán a indicar al revisar las PR en un ejercicio posterior.

## Configurar el entorno de desarrollo del agente de nube

Crear código, independientemente de quién participe, normalmente requiere un entorno concreto y scripts de configuración para dejarlo en un estado válido. Esto también es cierto al asignar tareas a Copilot, que realiza tareas de forma similar a un ingeniero de software.

El agente de nube usa [GitHub Actions][github-actions] para su entorno. Puedes personalizar este entorno creando un [flujo de trabajo de configuración especial][setup-workflow] en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece a trabajar. Esto permite disponer de las herramientas de desarrollo y dependencias necesarias. Ya está preconfigurado para facilitar el flujo del laboratorio:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

Se parece a cualquier otro archivo de GitHub Actions, pero tiene algunos puntos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. GitHub Actions ejecuta este trabajo antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- El desencadenador `workflow_dispatch` permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** del repositorio. Esto resulta útil para comprobar que el flujo se ejecuta correctamente sin esperar a que lo haga Copilot.

## Añadir documentación

Aunque todas las personas comprenden la importancia de la documentación, la mayoría de los proyectos tienen información desactualizada o carecen de ella por completo. Este tipo de deuda técnica suele quedar sin resolver y ralentiza la productividad. Por suerte, Copilot destaca creando documentación, por lo que esta incidencia es adecuada para asignarla al agente de nube. Trabajará en segundo plano para generar la documentación necesaria.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación.
4. Selecciona **Blank issue**.
5. Establece el título como `Code lacks documentation`.
6. Establece la descripción como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create**.
8. En el lateral derecho, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

   ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién creada, que tendrá un título parecido a `[WIP]: Code lacks documentation`. Si no aparece todavía, espera un momento y actualiza el navegador.
12. Después de unos minutos, Copilot habrá creado una lista de tareas.

> [!NOTE]
> Puede tardar varios minutos en aparecer la lista de tareas. Copilot crea su entorno, ejecuta el flujo de trabajo indicado antes, analiza el proyecto y determina el mejor enfoque.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la solicitud y busca una actualización que indique que Copilot ha empezado a trabajar.
15. Selecciona **View session**.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Puedes desplazarte por la sesión en vivo y ver cómo Copilot resuelve el problema: explora el código, comprende el estado, reflexiona y decide un plan apropiado y crea código.

Esta tarea tardará varios minutos. Uno de los objetivos principales del agente de nube es permitirle trabajar de forma asincrónica y liberar tiempo para otras tareas. Vamos a aprovechar esa característica asignando otra tarea al agente de nube y dedicando nuestro tiempo a crear algunas funcionalidades.

## Añadir una sección de juegos relacionados a la página de detalles

Una gran ventaja del agente de nube es dividir el trabajo: puedes centrarte en un conjunto de tareas mientras él se ocupa de otro. Aunque añadir una sección de juegos relacionados no tardaría mucho, ese tiempo podría dedicarse a otras tareas. Vamos a asignársela al agente de nube.

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece el título como `Show related games on the game details page`.
6. Establece la descripción como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create**.
8. En el lateral derecho, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después aparecerán unos ojos (👀) en el primer comentario de la incidencia, indicando que Copilot está trabajando.

![Copilot usa el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot empieza a trabajar diligentemente en tu segunda solicitud. El agente de nube funciona de forma similar a un ingeniero de software, así que no tienes que supervisarlo activamente: puedes revisarlo cuando termine. Ahora vamos a crear y usar agentes personalizados.

## Resumen y próximos pasos

Esta lección ha explorado el [agente de nube de GitHub Copilot][copilot-agents]. Con el agente de nube puedes asignar incidencias a Copilot para que las realice de forma asincrónica. Puedes usarlo para resolver deuda técnica, crear nuevas funcionalidades o ayudar a migrar código entre frameworks.

Has explorado estos conceptos:

- personalizar el entorno para generar código.
- garantizar operaciones seguras.
- la importancia de definir bien el alcance de las tareas.
- asignar incidencias a Copilot.

Mientras el agente de nube trabaja en segundo plano, podemos crear y usar agentes personalizados. El [agente de nube también puede usar servidores MCP][cloud-agent-mcp] y tiene a su disposición instrucciones personalizadas, como hemos visto en módulos anteriores.

## Recursos

- [Acerca del agente de nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas de configuración del entorno del agente de nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
