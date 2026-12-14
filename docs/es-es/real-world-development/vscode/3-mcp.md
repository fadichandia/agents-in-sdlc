---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la funcionalidad de filtrado con el modo de agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. En lugar de revisar la aplicación manualmente, conectarás el **servidor MCP de Playwright** y permitirás que Copilot controle un navegador real para probar la funcionalidad y, después, publicarás la rama y abrirás la PR.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot con nuevas herramientas.
- añadirás el servidor MCP de Playwright a tu espacio de trabajo.
- pedirás a Copilot que lo use para probar manualmente el filtrado en un navegador.
- publicarás la rama y abrirás una solicitud de incorporación de cambios.

## ¿Qué es Model Context Protocol (MCP)?

El modo de agente es mucho más potente cuando puede salir del editor. Model Context Protocol (MCP) permite a Copilot comunicarse con herramientas y servicios externos mediante un estándar.

![Diagrama del funcionamiento interno del modo de agente y su interacción con el contexto, el modelo de lenguaje grande y las herramientas de los servidores MCP y las extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)][mcp-blog-post] proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Mediante MCP, los agentes pueden acceder a información actualizada y realizar acciones en tu nombre.

Las herramientas y los recursos se acceden a través de un servidor MCP, que actúa como puente entre el agente y las herramientas externas. Cada servidor representa un conjunto distinto de herramientas y recursos.

Dos servidores MCP populares son:

- **[Servidor MCP de GitHub][github-mcp-server]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización del navegador mediante Playwright.

GitHub aloja un [registro de MCP][mcp-registry] para mejorar el descubrimiento y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de usar uno, revisa su código fuente, verifica el publicador y considera las implicaciones de seguridad. Usa solo servidores MCP de confianza y sé prudente al conceder acceso a recursos u operaciones sensibles.

## Revisar la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo de VS Code.

1. Abre `.vscode/mcp.json`.
2. Deberías ver el servidor `github` ya configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Esta entrada `github` se incluye con la plantilla del proyecto, por lo que Copilot pudo leer la lista de trabajo en el ejercicio anterior. Usa el [servidor MCP remoto de GitHub][remote-github-mcp-server]; VS Code se conecta por HTTP y se autentica con GitHub la primera vez que Copilot usa una de sus herramientas.

## Añadir el servidor MCP de Playwright

Ahora añadirás un segundo servidor. El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador que puede controlar.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

A diferencia del servidor remoto `github`, `playwright` es **local**: VS Code lo inicia ejecutando `npx @playwright/mcp@latest`. El indicador `--headless` ejecuta el navegador sin una ventana visible, lo que es necesario en un Codespace.

> [!NOTE]
> El proyecto ya usa Playwright para pruebas de extremo a extremo, por lo que el navegador suele estar instalado. Si falta, pide a Copilot que ejecute `npx playwright install chromium`.

## Iniciar y confiar en el servidor

VS Code inicia los servidores MCP bajo demanda: la primera vez que Copilot necesita sus herramientas, VS Code lo inicia y pide confirmación.

1. En `.vscode/mcp.json`, selecciona **Start** encima de `playwright`.
2. Si VS Code pide confirmación de confianza, revisa la configuración y confía en el servidor.

Iniciar el servidor manualmente es opcional: si lo omites, VS Code lo iniciará la primera vez que Copilot use sus herramientas.

## Probar la funcionalidad de filtrado

El servidor MCP de Playwright proporciona a Copilot un navegador real. En lugar de navegar por la aplicación tú mismo, el agente puede abrir una página, aplicar filtros y resumir el resultado.

El servidor funciona sobre el [árbol de accesibilidad][playwright-mcp-server] de la página, no sobre capturas de pantalla. Esto significa que razona sobre elementos estructurados y etiquetados, como botones, enlaces y elementos de lista, igual que una tecnología de asistencia.

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que pruebe el filtrado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot iniciará el navegador, seguirá los pasos y informará de sus resultados. Compara el resumen con los criterios de aceptación de la incidencia. Si algo no funciona, pide correcciones antes de abrir la PR.

> [!NOTE]
> La aplicación debe estar en ejecución en `http://localhost:4321`. Si detuviste el servidor, reinícialo. La primera vez que Copilot use Playwright puede necesitar descargar un navegador; si falta, ejecuta `npx playwright install chromium`.

## Publicar la rama y crear una solicitud de incorporación de cambios

Ahora que has confirmado que la funcionalidad funciona, puedes abrir una PR. Primero publica la rama `filtering-vscode`.

1. En el panel **Source Control** del Codespace, revisa los cambios de Copilot.
2. Prepara los cambios seleccionando el icono **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Captura del panel Source Control con los cambios](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama.

## Crear la solicitud de incorporación de cambios

Puedes crear una PR desde github.com, desde el CLI o mediante Copilot. Como ya estás trabajando con GitHub Copilot, vamos a dejar que la cree.

1. Abre Copilot Chat y selecciona **New Chat**.
2. Asegúrate de que **Agent** está seleccionado.
3. Pide a Copilot que cree la PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecciona **Continue** cuando sea necesario. La primera vez que use una herramienta de GitHub, puede solicitar autenticación.
5. Observa cómo Copilot busca la incidencia correcta y crea la PR.
6. Selecciona el enlace generado para revisar la solicitud, pero **todavía no la combines**.

## Resumen y próximos pasos

¡Enhorabuena! En este ejercicio:

- aprendiste qué es MCP y cómo amplía Copilot.
- añadiste el servidor MCP de Playwright.
- usaste un navegador real para probar el filtrado.
- publicaste la rama y abriste una PR.

Ahora [crea un agente personalizado][next-lesson] para agilizar tareas específicas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué todo el mundo habla de él][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
