# Commits

## Cuándo
- **SDD o feature:** un solo commit cuando el módulo está terminado y validado. Specs,
  planes, tareas y avances intermedios no se commitean por separado: van en ese commit.
- **Trivial:** un commit por cambio.
- Siempre con tests, linter y typecheck en verde, veredicto APROBADO del reviewer y OK
  explícito del desarrollador.

## Formato
Una sola línea, sin cuerpo ni `Refs`:

```
<tipo>: <qué, en minúscula, sin punto, máx. 50 caracteres>
```

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | módulo o funcionalidad nueva | `feat: modulo auth` |
| `fix` | corrección | `fix: login con email vacio` |
| `refactor` | sin cambio de comportamiento | `refactor: servicio de ventas` |
| `test` | solo tests | `test: casos de saldo negativo` |
| `docs` | documentación | `docs: guia de instalacion` |
| `chore` | mantenimiento, dependencias, config | `chore: actualizar dependencias` |

- Nombrá el módulo o el cambio, no los archivos ni las tareas.
- Cambio incompatible: `feat!: modulo auth v2`.
- El idioma lo define el `AGENTS.md` del proyecto.

## Reglas
- El commit contiene solo los archivos del módulo o cambio. Nada de cambios ajenos.
- Agregar los archivos **por nombre** (`git add ruta/a ruta/b`). Prohibido `git add .`,
  `git add -A` y `git commit -a`: arrastran archivos locales o ajenos.
- Nunca commitear secretos, `.env`, builds ni archivos temporales.
- Trabajar en una rama por módulo; `main` se actualiza por merge/PR según el proyecto.
