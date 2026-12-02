---
title: "Lección 8: crea y combina la PR de la función"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones y de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es hora de revisarlos juntos y abrir una solicitud de cambios. Ya combinaste personalmente la solicitud de cambios (PR) de la valoración con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones y de la habilidad y el agente de QA en varias PR. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sola sesión y rama, y todo ese trabajo se incluirá en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una combinación.
- inspeccionarás la PR completa de la función y las pruebas de verificación.
- autorizarás Agent Merge solo después de la revisión y confirmarás que la PR se ha combinado.

## Situación

A lo largo del flujo de trabajo del filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR y mantener la autorización para combinar bajo el control del desarrollador.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo que falta para incorporar una solicitud de cambios mediante la aplicación GitHub Copilot. Al activarlo, la sesión de la aplicación lee la solicitud y resuelve los bloqueos: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y reorganiza la base cuando hace falta. Después, combina la solicitud en cuanto GitHub lo permite. Se ejecuta en segundo plano, sigue funcionando después de reiniciar la aplicación y se desactiva cuando la PR se combina.

Hasta ahora has seleccionado **Merge pull request** personalmente. Agent Merge puede encargarse de esa tarea, pero todavía necesita tu autorización explícita para editar código y combinar. Revisa las acciones que puede realizar y su trabajo antes de concederle permiso para combinar.

## Usa Agent Merge para gestionar la PR

Una vez creado y revisado todo el código, deja que Agent Merge gestione el proceso de la PR.

1. Usa el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable por sí sola no inicia el proceso.

Se inicia el proceso de Agent Merge. El agente:

- crea la solicitud de cambios con un título y una descripción.
- si has iniciado la sesión desde una incidencia, la incluye como referencia en el cuerpo de la descripción.
- reorganiza la base o resuelve posibles conflictos con la rama de destino.
- supervisa el proceso de CI para asegurarse de que se superan todas las comprobaciones.
- supervisa la PR para detectar comentarios de otros desarrolladores o de la revisión de código de Copilot y realiza cambios para resolverlos.
- puede combinar automáticamente la PR cuando todo se haya completado correctamente.

Hagamos que Agent Merge también combine la PR cuando se superen todas las comprobaciones.

5. Revisa las diferencias de la PR y las pruebas de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que la casilla de **Merge pull request** esté marcada.
8. Pide explícitamente al agente que combine la PR:

    ```plaintext
    Combina la PR cuando se hayan superado todas las comprobaciones y aprobaciones obligatorias. No eludas las protecciones del repositorio.
    ```

9. Sigue el progreso y resuelve cualquier bloqueo que se comunique. Antes de continuar, confirma que el estado de la PR sea **Merged**; que el permiso para combinar esté habilitado o que haya un agente trabajando no confirma que la combinación haya terminado.

> [!IMPORTANT]
> Agent Merge no elude las protecciones del repositorio ni los permisos ausentes. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, como la generación, las pruebas y la validación del código, y ahora también el proceso de solicitud de cambios. En concreto:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una combinación.
- inspeccionaste la PR completa de la función y las pruebas de verificación.
- autorizaste Agent Merge solo después de la revisión y confirmaste que la PR se había combinado.

A continuación, [usarás un canvas existente y crearás un canvas de clasificación][next-lesson] para explorar una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
