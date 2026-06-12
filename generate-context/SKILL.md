---
name: generate-context
description: >-
  Genera o actualiza un archivo .txt con todo el código del proyecto actual
  usando Repomix. Úsala cuando el usuario diga "genera contexto", "crea
  context.txt", "actualiza contexto", "pasar contexto a IA", "contexto",
  "ddd-context". NO usar para tareas que no tengan que ver con empaquetar
  el código del proyecto.
---

# Generate Project Context

Cuando el usuario pida generar/actualizar el archivo de contexto del proyecto:

1. **Ejecuta Repomix** para empaquetar todo el código del proyecto:
   ```powershell
   npx repomix --output ddd-context.txt --style plain
   ```
   - Esto genera `ddd-context.txt` en la raíz del proyecto actual
   - Excluye automáticamente `node_modules`, `.gitignore`, y binarios
   - Incluye SOLO el código real del proyecto

2. **Si Repomix falla**, intenta con:
   ```powershell
   npx -y repomix --output ddd-context.txt --style plain --no-header
   ```

3. **Verifica** que el archivo se haya generado correctamente:
   - Busca el archivo `ddd-context.txt` en la raíz
   - Confirma que tenga contenido (no esté vacío)

4. **Confirma al usuario** que el contexto se generó y dónde se guardó

## Notas
- No modifiques el contenido del `ddd-context.txt` manualmente
- Si el proyecto ya tiene uno, se sobrescribe con la nueva versión
- El archivo generado puede usarse para alimentar a otras IAs
