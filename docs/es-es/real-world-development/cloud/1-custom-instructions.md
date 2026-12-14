---
title: "Ejercicio 1 - Instrucciones personalizadas (agente de nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: agente de nube de Copilot →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta o si hay información de contexto que Copilot debería conocer, debes asegurarte de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación, de modo que Copilot comprende no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta.
- añadirás un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, no ejecutarás aquí una comparación antes/después. El agente de nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que el impacto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios que genere el agente de nube.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz de usuario debe estar en modo oscuro y tener una apariencia moderna.
- Debe añadirse documentación al código en forma de comentarios TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa para qué sirve.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información adecuada para realizar las tareas alineadas con las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot hacia sugerencias y fragmentos de código más pertinentes. Puedes especificar convenciones de programación, bibliotecas e incluso los tipos de comentarios que prefieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos con contexto a nivel de tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud del repositorio. Debe contener información del proyecto relevante para la mayoría de solicitudes de chat o CLI: la tecnología utilizada, una descripción de lo que se está creando, buenas prácticas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` pueden crear instrucciones para tareas o tipos de archivo concretos. Puedes usarlos para proporcionar directrices para lenguajes, como TypeScript o Astro, o para tareas como crear un componente de interfaz o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu entorno integrado de desarrollo, los archivos de instrucciones solo se usan para la generación de código en Copilot Chat, no para completar código ni para sugerencias de la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de nube de Copilot usan tanto los archivos del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite archivos de instrucciones basados en otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Una conversación completa sobre cómo crear archivos de instrucciones excede el alcance del taller. Sin embargo, los ejemplos del proyecto de muestra muestran un enfoque representativo. En términos generales:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto, como una descripción de lo que se está creando, la estructura del proyecto y los estándares globales de programación.
- Usa archivos `*.instructions.md` para proporcionar instrucciones específicas por tipo de archivo, como pruebas unitarias, componentes Astro o la capa de datos.
- Usa lenguaje natural y ejemplos claros que indiquen cómo debería o no debería verse el código.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma correcta de usar IA. Mediante pruebas descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Cada proyecto que usa GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, verás archivos para numerosos tipos de tareas, incluidas [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada entorno lo expone de forma distinta, por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. La lección correspondiente lo indicará cuando sea pertinente.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

## Explorar los archivos de instrucciones personalizadas del proyecto

Lee los archivos de instrucciones incluidos con este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en tu editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto y las secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la directriz anidada de **GitHub Actions Workflows**. Estas directrices se aplican a las interacciones que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y examínala. Verás instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y más.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` al principio: establece un patrón global relativo a la raíz del repositorio que determina a qué archivos se aplican las instrucciones. Aquí coincide con cualquier archivo de prueba TypeScript, por ejemplo `**/*.test.ts`.
5. Observa las instrucciones específicas para crear pruebas unitarias en este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y ve hasta el final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes de instrucciones en archivos reutilizables más pequeños y dirigir a Copilot hacia ejemplos que debe seguir. Las rutas de este archivo son relativas al propio archivo de instrucciones, no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añadir un nuevo estándar al repositorio

El siguiente paso es la única edición que realizarás aquí: añadir una regla global que indique que la documentación debe estar en el código mediante comentarios TSDoc y un encabezado de comentario a nivel de archivo. El agente de nube recogerá esta regla al trabajar en las incidencias que le asignes más adelante.

Antes de editar, prepara una rama (el agente de nube leerá las instrucciones desde la rama a la que apunte la incidencia, pero puedes confirmar las modificaciones de forma limpia):

1. Desde el terminal del Codespace, crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como se indicó antes, `.github/copilot-instructions.md` proporciona información del proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Observa que documenta los estándares de programación del proyecto, pero no contiene todavía ninguna regla de documentación dentro del código, motivo por el que el auxiliar generado no tenía comentarios de documentación.
3. Añade las siguientes líneas Markdown justo debajo de los estándares existentes para indicar a Copilot que añada encabezados de comentario a los archivos y comentarios TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse a nivel de repositorio, `.github/copilot-instructions.md`, para orientación global, o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretos. El archivo del repositorio es el lugar adecuado para estándares globales como la regla de comentarios que acabas de añadir.

## Confirmar, enviar y combinar la actualización de instrucciones

El agente de nube lee los archivos de instrucciones desde la rama a la que apunte la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot partirá de `main`, así que los cambios en las instrucciones deben llegar a `main` para que el agente de nube pueda recogerlos.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. El agente de nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar los cambios directamente en `main`. El paso de la rama solo hace que el taller refleje cómo se manejaría en un proyecto real.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás aplicado ese estándar en las solicitudes de incorporación de cambios que genere el agente de nube durante el resto de este recorrido.

A continuación, [asignarás tu primera incidencia al agente de nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para la personalización de GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
