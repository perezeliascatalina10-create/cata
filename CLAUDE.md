# CLAUDE.md

Guía para agentes de Claude Code trabajando en el repo `cata` (Ofikio).

## Marketing Skills

Este repo usa el framework de marketing [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills), montado como submódulo en `marketingskills/`.

### Contexto de producto

El contexto de marketing está en `.agents/product-marketing-context.md` (copia de respaldo en `.claude/product-marketing-context.md`).

**Antes de ejecutar cualquier skill de marketing**, leé ese archivo y ancló todo el output en el ICP correcto (Hernán por defecto si no se especifica otro).

### Cómo invocar skills

```
/skill marketingskills/<nombre-del-skill>
```

Las skills disponibles están en `marketingskills/skills/`. Cada carpeta tiene un `SKILL.md` con instrucciones.

### Idioma

Todos los outputs de marketing van en **español rioplatense argentino** con voseo natural. Ver sección "Words to use / Words to avoid" en el product marketing context.
