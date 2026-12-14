---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente al agente de nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de interfaz de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra con los que interactuar. Estos comandos muestran funcionalidades avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Vamos a explorar algunos otros útiles.

En esta lección:

- usarás `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- usarás `/model` para explorar los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás comandos opcionales para trabajo paralelo, worktrees y delegación al agente de nube.

## Escenario

Ya has completado el flujo de trabajo principal de CLI. Ahora veremos algunas capacidades adicionales: gestionar el contexto, cambiar de modelo, compartir sesiones y delegar opcionalmente el trabajo al [agente de nube de Copilot][about-cloud-agent].

## Explorar el contexto de Copilot CLI

Cuando trabajas en tareas mayores o más complejas, puedes alcanzar el límite máximo de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando es necesario, y tú puedes inspeccionarla o compactarla con comandos de barra.

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio si aún no está abierto.
2. Escribe:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre las instrucciones del sistema, las herramientas, los mensajes y el espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Escribe `/context` de nuevo y compara el resultado. Puede que no haya un cambio drástico si la conversación ya era breve.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta si quieres una conversación nueva.

## Elegir el modelo

Los distintos modelos tienen puntos fuertes diferentes y los desarrolladores tienen preferencias distintas. Copilot CLI permite listar y seleccionar el modelo que quieres usar.

1. Escribe:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Compartir una sesión

Trabajar en equipo y compartir aprendizajes ayuda a todas las personas a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Escribe `/help` y revisa las opciones de `/share` de tu versión instalada.
2. Si quieres compartir esta sesión, elige el destino que se ajuste a tus necesidades, como `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones de sesiones pueden incluir indicaciones, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio ni de la conversación que tu equipo no tenga intención de compartir.

## Opcional: ampliar el trabajo o delegarlo

El taller principal ya está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree aislado de Git para una tarea independiente.
- `/delegate` puede enviar una tarea al agente de nube de Copilot, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales, ya que pueden crear worktrees adicionales o trabajo remoto. Antes de probarlos, inicia una tarea nueva y bien delimitada y revisa el resultado con el flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente de nube][cloud-workshop].

## Resumen y próximos pasos

Usar comandos de barra en Copilot CLI te permite configurarlo, compartir sesiones y ver qué ocurre entre bastidores. En esta lección:

- has usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- has usado `/model` para explorar los modelos disponibles.
- has aprendido cómo `/share` puede exportar o compartir una sesión.
- has explorado comandos opcionales para trabajo paralelo, worktrees y delegación al agente de nube.

Hay más comandos de barra disponibles y mucho más por explorar con Copilot CLI. Cerraremos el recorrido [repasando lo aprendido][next-lesson] y algunas opciones para seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente de nube de Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
