---
title: "Ejercicio 2 - Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como desarrollador, tu flujo normal implica localizar todos los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se pasó por alto y volver a actualizar. La lista continúa.

Aquí es donde entra en juego el modo de agente de Copilot.

El modo de agente está diseñado para actuar con mayor autonomía en el entorno integrado de desarrollo. Se comporta como una persona desarrolladora: empieza explorando la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores detectados. Vamos a explorar cómo usar el modo de agente para introducir una funcionalidad nueva en el sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo de agente y el agente de nube están diseñados para experiencias distintas. El modo de agente realiza tareas en el entorno integrado de desarrollo, lo que permite ciclos rápidos de revisión e interacción. El agente de nube actúa como pareja de programación y trabaja de forma asincrónica como una persona del equipo, interactuando contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo de agente de Copilot puede explorar el proyecto, identificar los archivos pertinentes y realizar cambios coordinados.
- el modo de agente de GitHub Copilot puede implementar funcionalidades nuevas en la interfaz y la capa de datos.
- revisar los cambios y las pruebas generados por el modo de agente antes de combinarlos con el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir a los usuarios filtrar por categoría y editor. Ya has añadido un auxiliar de editores en el ejercicio anterior y ahora completarás el resto de la capa de datos, la interfaz y las pruebas con el modo de agente.

## Ejecutar el sitio web de Tailspin Toys

Antes de realizar cambios, vamos a explorar el sitio actual.

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar sus detalles. Es una única aplicación Astro que convierte las páginas en HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en el frontmatter mediante Drizzle ORM; no existe una API de backend independiente ni un framework de interfaz en el lado del cliente. Los auxiliares reutilizables viven en `src/lib/` y la interactividad se añade con un pequeño elemento `<script>` de Astro que usa las API estándar del DOM.

### Iniciar el sitio web

1. Vuelve a tu Codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre un terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, verás un mensaje con la URL, parecido a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un diálogo para abrir `http://localhost:4321`, ciérralo seleccionando **x**.

5. Abre el sitio manteniendo pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección `http://localhost:4321` en el terminal.

> [!NOTE]
> En un Codespace, al seleccionar el enlace de localhost desde el terminal se redirigirá automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Se trata de un túnel privado a tu Codespace, que aloja el servidor web.

### Explorar el sitio web

Las funciones principales del sitio incluyen:

- **Página de inicio**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con su título, descripción, editor y categoría.

## Explorar la lista de trabajo con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los pasos siguientes, vuelve al Codespace, abre el panel de Copilot Chat y selecciona **New Chat**.

La implementación inicial funciona, pero queremos ampliarla con nuevas capacidades. Vamos a revisar la lista de trabajo.

1. Selecciona **Agent** en el selector de agentes de la vista Chat. El agente **Agent** planifica e implementa cambios de forma autónoma, ejecuta comandos y usa herramientas.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** entre los modelos disponibles.

> [!CAUTION]
> Los autores no indican preferencia por un modelo concreto. Para crear el taller se usó Claude Sonnet 4.5 y se incluyó en las instrucciones para obtener resultados consistentes. Como los modelos de lenguaje grandes son probabilísticos, las sugerencias pueden variar. Es normal y esperado.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos de lenguaje grandes, Copilot puede usar un comando MCP distinto, pero debería poder completar la tarea.

3. Pregunta a Copilot por la lista de incidencias enviando:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que lista las incidencias.
5. Revisa la lista generada.

Observa que Copilot ha priorizado las tareas según su utilidad para el usuario.

## Revisar los archivos de instrucciones

Antes de iniciar al agente para generar el código, conviene revisar el archivo de instrucciones que proporcionará contexto.

1. En el Codespace, navega a `.github/instructions/ui.instructions.md`.
2. Observa la orientación general para añadir funcionalidad, incluida:
   - Una descripción de la arquitectura.
   - Principios de diseño de componentes, capacidad de prueba y accesibilidad.
   - Enlaces a instrucciones específicas para distintos tipos de archivo: Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten referenciar otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Esto permite reutilizar orientación y dividir instrucciones complejas en partes manejables.

## Implementar la funcionalidad de filtrado

Completar el filtrado requiere al menos tres cambios:

- Añadir o perfeccionar la lógica de filtrado en la capa de datos (`src/lib/`).
- Añadir o actualizar pruebas del comportamiento de filtrado.
- Actualizar la página de la lista de juegos para incorporar la interfaz de filtrado.

Las pruebas deben ejecutarse y pasar antes de combinarlo con el código. El modo de agente puede realizar estas tareas. Vamos a añadir la funcionalidad.

1. Continúa en la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y la instrucción **ui**.

   ![Captura de la selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Asegúrate de que **Agent** sigue seleccionado.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que el modelo sigue siendo **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la funcionalidad según la incidencia relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot empieza explorando el proyecto y localizando los archivos asociados. Encontrará auxiliares de datos, interfaz y pruebas, y después modificará los archivos y ejecutará las pruebas.

   ![Captura de Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar, modificar archivos y ejecutar pruebas. Puede tardar varios minutos. Durante el proceso pueden aparecer botones **Keep** y **Undo** en el editor. Cuando termine, tendrás una opción **Keep** o **Undo** para todos los cambios.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del diálogo de Copilot Chat para confirmar la ejecución de pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas y pruebas fallidas durante el proceso. Está bien: Copilot alterna entre generación de código y pruebas hasta completar la tarea sin errores.

   ![Captura de una sesión completa con el modo de agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Siempre es importante revisar el código generado por Copilot o cualquier herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución y explora la nueva funcionalidad.
11. Cuando hayas confirmado que todo funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y próximos pasos

¡Enhorabuena! En este ejercicio has aprendido a usar el modo de agente de GitHub Copilot para añadir capacidades al sitio de Tailspin Toys:

- El modo de agente puede implementar funcionalidades nuevas en la interfaz y la capa de datos.
- Puede explorar el proyecto, identificar archivos pertinentes y realizar cambios coordinados.
- Debes revisar los cambios y las pruebas antes de combinarlos.

Ahora [prueba la funcionalidad con el servidor MCP de Playwright][next-lesson] y abre una solicitud de incorporación de cambios.

### Ejercicio opcional: implementar paginación

A medida que crezca la lista de juegos será necesario activar la paginación. Usa las habilidades de este ejercicio para pedir a Copilot que implemente la paginación. Considera:

- seguir las buenas prácticas existentes y usar los archivos de instrucciones.
- decidir si se permite elegir el tamaño de página o si se fija en el código.
- proporcionar a Copilot toda la orientación necesaria.
- iterar con Copilot si hace falta pedir cambios o aportar contexto.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
