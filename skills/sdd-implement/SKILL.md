---
name: sdd-implement
description: Implementa UNA sola tarea de tasks.md aplicando TDD, la somete a revisión y la marca hecha con aprobación del reviewer y OK del desarrollador, sin commitear (el commit es único al cerrar el módulo). Usar para avanzar tareas de una spec o feature aprobada.
---

# Implementar una tarea

Fase 5 del flujo (ver skill `sdd`). **Una tarea por vez.** Cargar la skill `code-standards`.

## Antes
1. Elegir la primera tarea `[ ]` cuyas dependencias estén `[x]` (o la que indique el desarrollador).
2. Leer la tarea, los requisitos que cubre, el plan y `MEMORY.md`. Marcar `[~]`.
3. Respetar la complejidad de la tarea: simple → **Haiku** · media → **Sonnet** ·
   compleja → **Opus**. Si tu modelo es inferior al exigido, avisá y no empieces.
4. Verificar que el proyecto está en verde (tests y análisis) antes de tocar nada.

## TDD
5. **Rojo:** escribir el test indicado en la tarea. Ejecutarlo y confirmar que falla por la
   razón correcta.
6. **Verde:** código mínimo para pasar. Reutilizar lo que el plan indicó.
7. **Refactor:** limpiar con los tests en verde.
8. Correr **todos** los tests, linter y typecheck del proyecto.

## Revisión
9. Marcar `[r]` y completar el campo **Entrega** de la tarea: archivos y resultado de checks.
   - Si quien implementó **no es el agente principal** (un subagente): su trabajo termina
     acá. No pide OK.
   - Solo implementa una IA autorizada por la ley de IAs de la constitución (Claude). Un
     cambio de código hecho por otra IA se descarta.
10. Pedir revisión: si existe el rol/subagente `reviewer`, delegarle; si no, una pasada separada
    siguiendo `code-standards/references/review.md`.
11. Si el veredicto es CAMBIOS REQUERIDOS: corregir y volver al paso 8.

## Cierre de la tarea (agente principal, con las dos aprobaciones)
12. Presentar al desarrollador: resumen, archivos, checks y veredicto del reviewer.
13. **Esperar su OK explícito.** Recién entonces: marcar `[x]`. **No se commitea**: el
    commit es uno solo al cerrar el módulo (`sdd-validate`) o la feature.
14. Actualizar `MEMORY.md` si hubo una decisión o aprendizaje.

## Prohibido
Avanzar a otra tarea en la misma pasada, tocar archivos fuera de la tarea, modificar tests
para que pasen, commitear la tarea. Si la tarea resulta mal definida o más
grande de lo previsto: marcar `[!]`, explicar y proponer el ajuste.
