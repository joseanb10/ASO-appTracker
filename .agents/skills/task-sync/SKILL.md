---
name: task-sync
description: Habilidad para sincronizar el estado de desarrollo en los archivos /tasks/, actualizar el checklist y el siguiente paso a ejecutar antes de cerrar la sesión de chat.
---

# 🔄 Skill: Task Sync Workflow (Sincronización y Cierre)

Esta habilidad se activa cuando el usuario dice **"SINCRONIZAR Y CERRAR"**, **"Actualizar tarea"**, o **"Sync task"**.

## 📋 Protocolo de Ejecución

1. **Identificar la Tarea Activa**:
   - Localiza el archivo `.md` de la tarea en `tasks/web/` o `tasks/api/` con el que se estuvo trabajando.

2. **Actualizar Checklist**:
   - Marca con `[x]` todos los elementos del checklist que se hayan completado satisfactoriamente en la sesión actual.

3. **Actualizar el Estado**:
   - Actualiza la sección `## Estado Actual`:
     - **Último paso completado:** Describe brevemente los cambios recién implementados y probados.
     - **Siguiente paso a ejecutar:** Define con precisión el siguiente paso individual que debe ejecutar el siguiente chat.

4. **Instrucciones Finales de Cierre**:
   - Muestra un mensaje conciso al usuario recomendando hacer commit en Git y cerrar el chat actual para mantener limpia la memoria de contexto:
     ```bash
     git add .
     git commit -m "feat: [descripción breve del avance]"
     ```
   - **NO** hagas más modificaciones de código en esta respuesta.
