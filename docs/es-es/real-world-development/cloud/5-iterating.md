---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidad. Pediste a Copilot que añadiera documentación al código, creara una funcionalidad de juegos relacionados para que el equipo de diseño pudiera iterarla e implementara funciones de accesibilidad, incluidos los modos de alto contraste y claro. Vamos a explorar los cambios de código y, si es necesario, proporcionar comentarios a Copilot para mejorar su trabajo.

### Escenario

Como hemos destacado varias veces, los fundamentos del diseño de software y DevOps no cambian por la incorporación de IA generativa. Siempre queremos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con eso en mente, revisemos las propuestas de GitHub Copilot para crear la documentación, la funcionalidad de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y agente de nube de GitHub Copilot

Como el agente de nube realiza sus tareas de forma asincrónica y sin supervisión, se han establecido determinadas restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que usará para el código.
- El agente de nube se ejecuta dentro de GitHub Actions y crea un entorno separado y temporal.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de ejecutarse.
- El [acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios generada por el agente de nube: añadir documentación al código. Realizarás esta tarea con la interfaz habitual de PR en GitHub.com.

> [!NOTE]
> Al explorar la PR puede aparecer una advertencia indicando que GitHub Copilot está bloqueado por un cortafuegos. **Esto es esperado**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el cortafuegos del agente de nube][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests**.
3. Abre la solicitud cuyo título sea parecido a **Add missing documentation** o uno más específico.

> [!NOTE]
> Si Copilot todavía está trabajando, la solicitud mostrará la etiqueta **[WIP]**. Espera a que Copilot termine, lo que puede tardar varios minutos.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, incluidos los comentarios TSDoc y demás documentación. Los cambios exactos pueden variar.

   Mientras revisas los cambios, busca comentarios TSDoc, convenciones TypeScript y encabezados de comentario. Proceden de los archivos de instrucciones personalizados que revisaste al inicio del ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo a la espera, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos entrarán en cola en la sección de comprobaciones de la PR. Si todo va bien, verás que pasan las comprobaciones del proyecto para la aplicación Astro única. Esto puede tardar varios minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es una vía de un solo sentido. También puedes etiquetar a Copilot en comentarios, como harías con otras personas del equipo, tanto en la conversación como en líneas concretas del código. Copilot verá esos comentarios y iniciará otra sesión para atenderlos. Los resultados no son deterministas, así que no podemos proporcionar una indicación prescriptiva exacta. Algunas ideas:

- Añadir encabezados de comentario al principio de cada archivo de código con una breve descripción de su finalidad.
- Añadir comentarios TSDoc a archivos TypeScript y Astro.
- Crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y etiqueta a **@copilot**, como harías con cualquier otra persona. Usa una de las ideas anteriores u otra mejora que quieras ver en el código.
2. Selecciona **View Session** para observar el trabajo de Copilot. Verás cómo inicia una nueva sesión para realizar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya terminado los cambios, aparecerá un commit nuevo en la solicitud.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta quedar satisfecho. Después puedes marcar la PR como lista para revisión y combinarla en la rama principal.

![Marcar la PR como lista](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

Volvamos a la PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea parecido a **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código generado.
5. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos a la espera, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Los flujos se pondrán en cola en las comprobaciones de la PR. Si todo va bien, pasarán las comprobaciones del proyecto. Esto puede tardar varios minutos.
9. **Opcional:** cambia a esta rama en tu Codespace para realizar una prueba manual. Navega al Codespace, abre el terminal y ejecuta:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la funcionalidad de juegos relacionados. Igual que antes, puedes trabajar de forma iterativa con el agente de nube para solicitar cambios, por ejemplo, ajustar cuántos juegos relacionados se muestran o asegurarte de que se añaden encabezados de comentario y comentarios TSDoc (recuerda que esta tarea fue asignada antes de actualizar las instrucciones personalizadas). Como antes, puedes realizar estas solicitudes en un comentario nuevo en **Conversation**.

## Revisar las funciones de accesibilidad

Por último, revisemos las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debe incluir tanto el modo de alto contraste asignado en el ejercicio 3 como el modo claro solicitado en mission control en el ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea parecido a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot sigue trabajando, la solicitud contendrá la etiqueta **[WIP]**. Espera a que termine. Esto puede tardar unos minutos.

4. Selecciona **Files changed** y revisa el código generado.
5. Revisa la implementación prestando especial atención a:
   - Los componentes de alternancia para cambiar entre modos.
   - El uso de almacenamiento local para conservar las preferencias.
   - Los cambios de CSS o estilos de los modos de alto contraste y claro.
   - Los atributos de accesibilidad, como las etiquetas ARIA y la navegación por teclado.
   - El código JavaScript/TypeScript que gestiona el cambio de modo.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos a la espera, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos se pondrán en cola en las comprobaciones de la PR. Si todo va bien, pasarán las comprobaciones del proyecto. Esto puede tardar varios minutos.
10. **Opcional:** cambia a esta rama en tu Codespace para probar manualmente las funciones de accesibilidad. Navega al Codespace, abre el terminal y ejecuta:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Después, inicia la aplicación y prueba los controles de los modos de alto contraste y claro en el navegador para confirmar que funcionan como se espera y se conservan al recargar la página.

Observa cómo el agente personalizado de accesibilidad orientó a Copilot para implementar estas funciones siguiendo buenas prácticas de accesibilidad. Si detectas alguna preocupación o mejora de accesibilidad, puedes etiquetar a **@copilot** en un comentario para solicitar cambios, como hiciste con las PR anteriores.

## Ejercicio opcional: sigue delegando

El agente de nube funciona mejor cuando puedes entregar elementos reales del trabajo pendiente y dedicar el tiempo a otras tareas. Para crear el hábito, registra más incidencias en el repositorio y asígnalas a Copilot. Algunas ideas:

- Crear un formulario de interés de patrocinadores en la página de detalles del juego.
- Implementar paginación en la página de la lista de juegos.
- Añadir validación de entrada y gestión de errores a los auxiliares de acceso a datos.

## Resumen

Has completado el recorrido del agente de nube. A lo largo de estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizados incluidos con este repositorio** para ver su efecto en la salida del agente de nube.
- **Has asignado incidencias al agente de nube de Copilot** y has observado cómo configura el entorno, planifica y ejecuta el trabajo de forma asincrónica.
- **Has creado y usado un agente personalizado** de accesibilidad para añadir los modos de alto contraste y claro.
- **Has usado la página de agentes de Copilot como mission control** para supervisar y orientar la sesión de accesibilidad mientras estaba en curso.
- **Has revisado e iterado sobre las solicitudes de incorporación de cambios del agente de nube**, etiquetando a `@copilot` para solicitar cambios y aprobar flujos de trabajo.

## Revisión y próximos pasos

Has completado el recorrido del agente de nube. Si quieres seguir explorando, los demás recorridos complementan lo practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración MCP directamente en el entorno integrado.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de QA, MCP de Playwright, Agent Merge y un puente opcional `/delegate` hacia el agente de nube.

En tu propio repositorio, prueba estas ideas:

- Asigna al agente de nube una incidencia de refactorización o de cobertura de pruebas.
- Crea un agente personalizado para otro dominio.
- Configura `copilot-setup-steps.yml` para una pila tecnológica diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas de configuración del entorno del agente de nube][cloud-agent-best-practices]
- [Configuración del cortafuegos del agente de nube][agent-firewall]

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
