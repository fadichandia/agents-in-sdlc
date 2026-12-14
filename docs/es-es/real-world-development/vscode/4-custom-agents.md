---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o dominios concretos del flujo de desarrollo. Al definir agentes mediante archivos Markdown en `.github/agents`, puedes proporcionar instrucciones, buenas prácticas, patrones de código y conocimientos específicos del dominio. Los equipos pueden convertir su experiencia en agentes reutilizables: uno de accesibilidad que aplique [WCAG][wcag], uno de seguridad que siga prácticas seguras o uno de pruebas que mantenga patrones coherentes.

Los agentes personalizados se definen con archivos Markdown en `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos `name` y `description`, seguido de una indicación Markdown que define su comportamiento, experiencia e instrucciones.

### Agentes personalizados frente a habilidades de agente

Hay superposición entre agentes personalizados y [habilidades de agente][agent-skills-concept]. Ambos se definen con Markdown y explican a una IA cómo realizar operaciones. La diferencia principal es que un **agente personalizado** es el trabajador y las **habilidades** son herramientas.

Los agentes tienen su propia ventana de contexto y están diseñados para orquestar habilidades y otros agentes. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad y puede invocar habilidades de flujo de PR o de pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar lo que funcione en tus entornos y escenarios.

## Escenario

Tailspin Toys quiere garantizar que su plataforma sea accesible para todas las personas. Los comentarios recientes indican que algunas encuentran difícil leer el tema oscuro por el contraste insuficiente. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

Como la accesibilidad es crítica, quieres implementarlo lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente.
- usarás ese agente en Copilot Chat para implementar un modo de alto contraste.

## Revisar el agente personalizado de accesibilidad

Ya existe un agente personalizado de accesibilidad. Vamos a revisar su contenido.

Vuelve al Codespace, abre un terminal y cambia a una rama nueva basada en `main`:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

3. Revisa las siguientes secciones:
   - Responsabilidades principales al generar código accesible.
   - Buenas prácticas de accesibilidad.
   - Ejemplos de código HTML, CSS y JavaScript.
   - Errores y problemas frecuentes.

## Usar el agente personalizado en Copilot Chat

VS Code muestra todos los agentes definidos en `.github/agents` en el selector de agentes de Copilot Chat.

> [!TIP]
> **Abrir Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat**.

1. Selecciona **Agent** en el selector de agentes si aún no está seleccionado.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Abre el selector de agentes situado debajo del cuadro de chat.
3. Selecciona **Accessibility agent**.
4. Envía la indicación siguiente:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat comenzará a explorar el código, proponer cambios y aplicarlos.
6. Cada edición aparecerá en línea con la ruta del archivo y las diferencias.
7. El indicador **Files changed** se actualizará con el conjunto de archivos modificados.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot editará componentes Astro, CSS y pruebas relacionadas.

Revisarás y orientarás este trabajo en el siguiente ejercicio.

## Resumen y próximos pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot. Con ellos puedes convertir la experiencia y los estándares del equipo en agentes reutilizables.

Has explorado:

- cómo se definen los agentes personalizados.
- cómo usar uno en el modo de agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisarás los cambios y añadirás un selector de modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el entorno integrado][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

| [← Lección anterior: Probar la funcionalidad con MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
