---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente de nube de Copilot que asumiera tres tareas separadas centradas en mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente de nube está diseñado para operar de forma asincrónica y autónoma, la capacidad de supervisar esas tareas sigue siendo importante.

Dispones de numerosas herramientas para gestionar las tareas asignadas al agente de nube, incluida la [página de agentes][agents-page] de GitHub.com. Desde este mission control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso orientar una sesión en curso para ayudar a dirigirla.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente de nube.
- orientarás una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo decidió que sería apropiado añadir también un modo claro. Como ya se estaba trabajando en actualizar el estilo del sitio y añadir la funcionalidad de alternancia, parecía lógico incluir esta funcionalidad. Quieres orientar el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisar las tareas del agente de nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente de nube.

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral izquierdo. Deberías ver las tareas asignadas a Copilot, entre ellas:
   - Actualizar la documentación del código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en ejecución. Revisa las operaciones realizadas por Copilot, que pueden incluir:
   - Extraer el código del repositorio.
   - Crear el entorno de trabajo.
   - Configurar servidores MCP.
   - Ejecutar los pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos variarán según el estado del trabajo de Copilot y el enfoque que haya adoptado.

4. Observa también el panel de la solicitud de incorporación de cambios que aparece a la derecha. Permite ver la PR y los archivos modificados para obtener más información.

## Orientar al agente de nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la creación del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual.

   ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y empezado el trabajo. Lo sabrás cuando aparezcan mensajes similares a los siguientes.
3. En el diálogo **Steer active session while Copilot is working**, añade la indicación siguiente:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de la tarea del agente de nube en la página de agentes con el diálogo de orientación resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo.

## Dejar que Copilot haga su trabajo

Igual que antes, Copilot se pondrá a trabajar en la tarea actualizada. Incorporará la nueva solicitud a su flujo después de completar el paso concreto que estuviera realizando cuando enviaste el mensaje.

Como antes, esto tardará varios minutos. Es un buen momento para hacer una pausa y reflexionar sobre todo lo que has aprendido hasta ahora.

## Resumen y próximos pasos

Esta lección ha explorado la página de agentes de Copilot, el centro principal para supervisar y orientar las tareas del agente de nube de GitHub Copilot. Desde este mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o proporcionar orientación adicional.

Has explorado estos conceptos:

- mission control y la página de agentes para supervisar las tareas del agente de nube.
- redirigir una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot termina las funciones de accesibilidad, podemos pasar a [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
