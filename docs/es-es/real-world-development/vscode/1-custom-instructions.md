---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo de agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta o hay información de contexto que Copilot debería conocer, debes asegurarte de que ese contexto esté disponible. Hay varias formas de compartir contexto específico con Copilot. Una de las principales son los [archivos de instrucciones][instruction-files], que sirven para proporcionar orientación sobre la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta.
- generarás el primer bloque de datos para el filtrado, un auxiliar de editores, con las instrucciones actuales.
- añadirás un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`.
- volverás a ejecutar la misma indicación y observarás cómo el código generado adopta el nuevo estándar.
- confirmarás la actualización de las instrucciones y el bloque de filtrado en `main` para que Copilot pueda usar la orientación actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede desviarse de algunos estándares definidos. Copilot no es determinista. El objetivo es observar la tendencia del cambio de comportamiento después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz de usuario debe estar en modo oscuro y tener una apariencia moderna.
- Debe añadirse documentación al código en forma de comentarios TSDoc.
- Debe añadirse al principio de cada archivo un bloque de comentarios que describa para qué sirve.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información adecuada para trabajar conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que comprenda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones, bibliotecas y tipos de comentarios que prefieras incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivo específicos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud del repositorio. Debe contener información global del proyecto.
- `.github/instructions/*.instructions.md`, archivos creados para tareas o tipos de archivo concretos, como TypeScript, Astro o pruebas.

> [!NOTE]
> Cuando trabajas en tu entorno integrado de desarrollo, los archivos de instrucciones solo se usan para la generación de código en Copilot Chat, no para completar código ni para sugerencias de la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de nube usan los archivos del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite instrucciones basadas en otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Los ejemplos del proyecto muestran un enfoque representativo. En general:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto y los estándares globales.
- Usa `*.instructions.md` para instrucciones específicas de tipos de archivo o tareas.
- Usa lenguaje natural, orientación clara y ejemplos de cómo debe o no debe verse el código.

No existe una única forma correcta de crear archivos de instrucciones. Mediante pruebas descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Cada proyecto que usa GitHub Copilot debería tener una colección sólida de archivos de instrucciones. También encontrarás archivos para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot puede ayudarte a generar archivos de instrucciones. En VS Code puede aparecer **Configure Chat → Generate Agent Instructions** y en Copilot CLI puede estar disponible `/init`.
>
> Para buscar plantillas o un punto de partida, explora [awesome-copilot][awesome-copilot].

## Explorar los archivos de instrucciones personalizadas del proyecto

Lee los archivos de instrucciones incluidos con el repositorio: el archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md`.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la descripción breve del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions`.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`; establece el patrón que determina qué archivos reciben estas instrucciones.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de comentario de archivo.

## Crear una rama para los cambios

Vamos a crear una rama para seguir las buenas prácticas.

1. Vuelve al Codespace del ejercicio anterior.
2. Abre un terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los pasos siguientes, vuelve al Codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

Para comprobar el efecto de las instrucciones personalizadas, envía primero una indicación con el archivo actual. Después lo actualizarás y volverás a enviar la misma indicación para ver la diferencia.

1. Cierra las pestañas abiertas de ejercicios anteriores.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe quedar el auxiliar.
3. Selecciona **Agent** en el selector de agentes de la vista Chat.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la indicación siguiente:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica las actualizaciones de código.
6. Observa que el auxiliar propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editores.
7. Observa que el código propuesto no incluye comentarios TSDoc ni un encabezado de comentario de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, puede añadir comentarios de documentación aunque no se le indiquen. Si ocurre, está bien: el objetivo sigue siendo comparar la mejora de coherencia después de actualizar las instrucciones.

## Añadir un nuevo estándar al repositorio

Como se indicó antes, `.github/copilot-instructions.md` proporciona información global a Copilot. Vamos a documentar los estándares de programación del repositorio.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
3. Añade las líneas Markdown siguientes justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Los archivos de instrucciones pueden crearse a nivel de repositorio para orientación global o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretos. El archivo del repositorio es el lugar adecuado para estándares globales como esta regla de documentación.

## Volver a ejecutar la indicación y observar el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat**.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la **misma indicación** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto empieza ahora con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observa que la función incluye ahora un comentario TSDoc parecido a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Has orientado a Copilot para seguir un nuevo estándar de proyecto y aplicarlo a código real que se usará en el siguiente ejercicio.

## Confirmar las instrucciones y enviar la rama

Los archivos de instrucciones son activos del repositorio y se gestionan como cualquier otro elemento.

1. Abre un terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Comprueba que están presentes las instrucciones y los cambios del auxiliar:

   ```bash
   git status
   ```

3. Prepara y confirma las instrucciones y todos los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Con la rama enviada, crea una solicitud de incorporación de cambios vinculada a la incidencia del estándar de documentación.

1. Abre Copilot Chat en el Codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) y asegúrate de que **Agent** está seleccionado.
3. Pide a Copilot que encuentre la incidencia relacionada y cree una PR:

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot buscará la incidencia y creará la PR.
5. Cuando se solicite **Allow**, revisa la acción y selecciona **Allow**.
6. Cuando se haya creado la PR, pide a Copilot que la combine y vuelva a `main`:

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se solicite realizar acciones de GitHub o ejecutar comandos, revisa y selecciona **Allow**.

Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has usado Copilot Chat en VS Code para:

- enviar una indicación de generación de código y observar el resultado con las instrucciones existentes.
- añadir un nuevo estándar global a `.github/copilot-instructions.md`.
- volver a ejecutar la indicación y observar cómo adopta el estándar el código propuesto.
- confirmar las instrucciones y el auxiliar para que el siguiente ejercicio pueda continuar desde ellos.

A continuación, pondrás esas instrucciones en práctica en el [modo de agente][next-lesson] mientras Copilot añade una funcionalidad a todo el código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas para GitHub Copilot][personal-instructions]
- [Awesome Copilot — colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
