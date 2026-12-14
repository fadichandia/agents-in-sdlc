---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas, y después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ha llegado el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Tú combinaste por tu cuenta la solicitud de valoración por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la funcionalidad, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de QA en varias solicitudes de incorporación de cambios. Para simplificar el taller, has mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incluirá en esta PR.

En esta lección:

- conocerás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionarás el cambio completo de la funcionalidad y las pruebas de verificación.
- crearás la PR del filtrado.
- activarás Agent Merge solo después de la revisión y confirmarás que se ha combinado la PR.

## Escenario

A lo largo del flujo de trabajo de filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys ahora quiere automatizar el trabajo restante de la PR manteniendo la autorización de combinación bajo el control del desarrollador.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Cuando lo activas, Copilot resuelve los elementos que bloquean la PR, como corregir comprobaciones fallidas de integración continua (CI), responder a comentarios de revisión y realizar un rebase cuando sea necesario, y después activa la combinación automática de GitHub cuando la configuración del repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de activar Agent Merge.

## Usar Agent Merge para gestionar la PR

Ahora que todo el código está creado, vamos a revisarlo conjuntamente, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo del agente escribiendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya terminado correctamente, realizará la combinación.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones necesarias, protecciones de rama, colas de combinación, configuraciones del repositorio ni permisos ausentes. Si se bloquea, lee el motivo indicado y completa manualmente la combinación revisada cuando tu repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, como la generación de código, las pruebas y la validación del código, y ahora el proceso de solicitudes de incorporación de cambios. En concreto:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- has inspeccionado el cambio completo de la funcionalidad y las pruebas de verificación.
- has creado la PR del filtrado.
- has activado Agent Merge solo después de la revisión y has confirmado que se combinó la PR.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para contexto, modelos, uso compartido y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
