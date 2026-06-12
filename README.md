# mis-skills

Skills reutilizables para [opencode](https://opencode.ai).

## Skills

| Skill | Descripción |
|-------|-------------|
| `generate-context` | Genera `ddd-context.txt` con el código del proyecto usando Repomix |

## Cómo usar

Clona este repo y agrega la ruta en tu `~/.config/opencode/opencode.json`:

```json
{
  "skills": {
    "paths": ["ruta/a/mis-skills"]
  }
}
```

Luego en opencode solo pide "genera contexto" y la skill se activa automáticamente.
