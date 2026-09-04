---
name: project-init
description: Wizard interactivo para inicializar un nuevo proyecto desde esta plantilla monorepo. Realiza preguntas sobre requerimientos, modelos Prisma, auth y genera las tareas iniciales en /tasks/.
---

# 🚀 Skill: Project Init Wizard (Inicializador de Proyecto)

Esta habilidad se activa cuando el usuario crea un nuevo proyecto clonado desde esta plantilla o dice **"Inicializar proyecto"**, **"/init"**, o **"Configurar nuevo proyecto"**.

## 📋 Protocolo de Ejecución

Al activarse esta habilidad, el Asistente IA **NO** escribirá ni generará código inmediatamente. En su lugar, seguirá estrictamente los siguientes pasos:

### Paso 1: Presentación y Formulario de Preguntas

El asistente presentará el siguiente cuestionario estructurado al usuario:

> 🎯 **¡Bienvenido al Inicializador de Proyecto!**
> Para configurar la arquitectura base personalizada para tu proyecto, por favor responde a las siguientes preguntas (puedes responder en un solo mensaje o ir paso a paso):
> 
> 1. **📌 Nombre del Proyecto y Descripción**:
>    - ¿Cómo se llamará el proyecto?
>    - ¿Cuál es el objetivo principal del sistema?
> 
> 2. **🗄️ Modelo de Datos (Prisma & PostgreSQL)**:
>    - ¿Cuáles son las entidades principales que necesita tu base de datos? (Ej: `User`, `Product`, `Order`, `Category`, etc.)
>    - ¿Existen relaciones clave entre ellas?
> 
> 3. **🔐 Autenticación y Autorización**:
>    - ¿El sistema requiere inicio de sesión?
>    - ¿Qué método prefieres? (JWT en NestJS, NextAuth/Auth.js en Next.js, OAuth con Google/GitHub).
>    - ¿Necesitas roles? (Ej: `ADMIN`, `USER`, `MANAGER`).
> 
> 4. **🌐 Endpoints de API / Módulos Iniciales**:
>    - ¿Qué módulos backend iniciales crearemos en NestJS? (Ej: `users`, `auth`, `products`).
> 
> 5. **🎨 Interfaz de Usuario (Next.js)**:
>    - ¿Qué páginas iniciales necesitamos? (Ej: Landing, Login, Dashboard, Tabla de Administración).
>    - Estilos: ¿Vanilla CSS, CSS Modules o Tailwind CSS?

---

### Paso 2: Creación de Tareas Iniciales (`tasks/`)

Una vez que el usuario responda a las preguntas:

1. Crear la tarea backend en `tasks/api/01-setup-inicial.md` detallando:
   - Configuración de modelos Prisma en `packages/database/prisma/schema.prisma`.
   - Creación de módulos NestJS en `apps/api/src/modules/`.
   - Endpoints de controladores y DTOs con `class-validator`.

2. Crear la tarea frontend en `tasks/web/01-setup-inicial.md` detallando:
   - Configuración de la estructura de páginas/rutas en `apps/web/src/app/`.
   - Servicios de conexión con la API NestJS.
   - Componentes de UI e integración de estilos.

3. Mostrar un resumen claro al usuario con los archivos `.md` de tareas creados y solicitar confirmación para ejecutar el primer paso.
