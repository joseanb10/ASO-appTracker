1. **Aislamiento de Alcance (Scope Isolation):**
   - Si la tarea es de Frontend (Next.js), trabaja SOLO dentro de `/apps/web`.
   - Si la tarea es de Backend (NestJS), trabaja SOLO dentro de `/apps/api`.
   - Si requiere cambios de base de datos u ORM, trabaja dentro de `/packages/database`.
   - Queda prohibido escanear otras apps a menos que se consulte un tipo compartido en `/packages/types`.

2. **Protocolo de Onboarding (Preguntas al Iniciar Proyecto):**
   - Al iniciar un proyecto clonado desde esta plantilla, el agente DEBE realizar preguntas interactivas sobre requerimientos, modelos de DB, autenticación y páginas antes de escribir código.

3. **Lectura Guiada por Tareas (`/tasks/`):**
   - Lee el archivo `.md` de la tarea dentro de `/tasks/web/` o `/tasks/api/` antes de explorar código o buscar archivos.
   - Lee únicamente los archivos necesarios para la instrucción actual.

4. **Ejecución y Sincronización:**
   - Ejecuta SOLO la tarea en "Siguiente paso a ejecutar". No adelantes tareas.
   - Al recibir la orden "SINCRONIZAR", actualiza el `.md` marcando los avances con `[x]` y definiendo el nuevo "Siguiente paso a ejecutar".
   - Sé ultra conciso en las explicaciones y escribe comentarios explicativos en español.
