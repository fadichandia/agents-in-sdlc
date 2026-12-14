---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo de agente de GitHub Copilot, explora el código, propone cambios, edita archivos y ejecuta comandos de forma autónoma. Como ese trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada edición. Puedes revisar cada diferencia, aceptar o rechazar cambios y orientar la conversación con indicaciones de seguimiento.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real.
- revisarás y aceptarás las ediciones propuestas.
- orientarás al agente durante la sesión para añadir un modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño ha solicitado también un modo claro para las personas que encuentran el tema predeterminado demasiado oscuro. En lugar de empezar una conversación nueva, orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso: archivos explorados, comandos ejecutados y ediciones propuestas. Cada edición aparece en línea con diferencias y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del ejercicio anterior.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada y edición.
3. Cuando el agente propone una edición, aparecerá en línea:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para revertirlo y dejar que el agente lo revise.
4. También puedes abrir el indicador **Files changed** para ver todos los archivos modificados.

> [!NOTE]
> Si una llamada solicita permiso, por ejemplo para ejecutar un comando, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos con los que te sientas cómodo.

5. Espera a que el agente termine el modo de alto contraste. Verás un mensaje final que resume los cambios.

## Orientar al agente para añadir el modo claro

Ahora que el modo de alto contraste está listo, ampliarás la misma conversación para añadir el modo claro. Al continuar con la misma sesión, el agente conserva el contexto, incluidos los componentes modificados, el enfoque de estilos y el patrón de almacenamiento local.

1. En Copilot Chat, envía la indicación siguiente:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente continuará desde el punto actual y propondrá las adiciones para el modo claro.
3. Revisa cada edición como hiciste con el modo de alto contraste. Usa **Keep** o **Undo** en cada diferencia.
4. Si el agente toma una dirección no deseada, por ejemplo intentar refactorizar la interfaz de alternancia de un modo que no te guste, puedes detenerlo con **Stop** y enviar una indicación aclaratoria.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de cero. Usa indicaciones de seguimiento para ajustar el CSS, corregir el enfoque o ampliar el alcance.

## Revisar el conjunto de archivos modificados

Antes de confirmar el trabajo, revisa rápidamente todo lo que el agente ha tocado.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos modificados y examina las diferencias. Confirma que se reflejan los patrones de accesibilidad: atributos ARIA, navegación por teclado, HTML semántico y almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde Source Control. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y próximos pasos

Has usado el modo de agente de Copilot Chat para supervisar y orientar una sesión en curso: revisar cada edición, aceptar o rechazar cambios y enviar indicaciones de seguimiento sin perder el contexto.

En esta lección has explorado:

- supervisar el trabajo de un agente en tiempo real.
- aceptar y rechazar ediciones individuales.
- orientar una sesión con indicaciones de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado local.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
