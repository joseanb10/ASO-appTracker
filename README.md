# 🚀 Antigravity Monorepo Starter Template
### Next.js + NestJS + Turborepo + PostgreSQL + Prisma ORM

Plantilla de inicio rápido (Starter Template) para desarrollo acelerado de aplicaciones Fullstack con **Antigravity AI**. Optimizada para la mantenibilidad, escalabilidad en monorepo y un consumo hiper-eficiente de tokens de IA.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Ubicación |
| :--- | :--- | :--- |
| **Monorepo Manager** | [Turborepo](https://turbo.build/) | Raíz del proyecto |
| **Frontend** | [Next.js](https://nextjs.org/) (TypeScript, App Router) | [`apps/web`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/apps/web) |
| **Backend** | [NestJS](https://nestjs.com/) (TypeScript, Arquitectura Modular) | [`apps/api`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/apps/api) |
| **Base de Datos & ORM** | [PostgreSQL](https://www.postgresql.org/) + [Prisma ORM](https://www.prisma.io/) | [`packages/database`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/packages/database) |
| **Tipos Compartidos** | TypeScript DTOs & Contratos de datos | [`packages/types`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/packages/types) |
| **IA Assistant Rules** | Reglas y Habilidades de Antigravity | [`/.agents`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/.agents) |

---

## 🌟 Cómo Usar Este Repositorio como Template de Git

### 1. Crear un Nuevo Repositorio
1. En GitHub/GitLab, haz clic en el botón **"Use this template"** (Usar esta plantilla) para crear tu nuevo proyecto.
2. Clona tu nuevo repositorio localmente y ábrelo en tu IDE.

### 2. Inicialización Guiada con IA (Wizard Interactivo)
Al iniciar una nueva conversación con **Antigravity**, escribe cualquiera de los siguientes comandos:

> 💬 **"Inicializar proyecto"** o **"/init"**

El Asistente IA activará la Habilidad de Onboarding ([`project-init`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/.agents/skills/project-init/SKILL.md)) y te formulará **5 preguntas clave** antes de escribir cualquier código:
1. **📌 Nombre y Descripción del Proyecto**
2. **🗄️ Modelos de Base de Datos (Prisma/PostgreSQL)**
3. **🔐 Autenticación y Roles (JWT, NextAuth, OAuth)**
4. **🌐 Módulos Backend (NestJS)**
5. **🎨 Vistas y UI (Next.js)**

A partir de tus respuestas, la IA generará la estructura inicial de tareas en [`/tasks/`](file:///Users/josean/Proyectos/Desarrollo/base-starter-antigravity/tasks).

---

## 📋 Flujo de Trabajo para Ahorro de Tokens

Para evitar sesiones largas de chat que ralenticen la IA o agoten el contexto, seguimos el protocolo de **Escribir Estado ➔ Ejecutar ➔ Sincronizar ➔ Cerrar Chat**.

```mermaid
graph TD
    A[Abrir Chat Limpio] --> B[Pegar Prompt de Tarea]
    B --> C[IA Ejecuta el Paso Actual]
    C --> D[Prueba Local del Usuario]
    D --> E[Orden: SINCRONIZAR Y CERRAR]
    E --> F[IA Actualiza task.md y detiene código]
    F --> G[Git Commit y Cerrar Chat]
```

### 1. Iniciar una Sub-Tarea
Abre una **NUEVA sesión de chat** y pega el prompt indicando la tarea:

> `@tasks/web/01-setup-inicial.md` **INICIAR siguiente paso.**  
> Trabaja únicamente dentro de `@apps/web/` y abre solo los archivos estrictamente necesarios.

### 2. Prompts de Sincronización
Cuando la IA complete la sub-tarea y la verifiques localmente:

> **SINCRONIZAR Y CERRAR.** Actualiza `@tasks/web/01-setup-inicial.md` marcando lo completado y definiendo el 'Siguiente paso a ejecutar'. No hagas más cambios en código.

---

## 📂 Estructura del Monorepo

```
base-starter-antigravity/
├── .agents/                       # Reglas globales y Habilidades de Antigravity AI
│   ├── AGENTS.md                  # Estándares de arquitectura y onboarding
│   └── skills/
│       ├── project-init/SKILL.md  # Skill: Wizard de inicio de proyecto
│       └── task-sync/SKILL.md     # Skill: Sincronizador de tareas
├── .antigravity/
│   └── rules.md                   # Reglas de alcance y aislamiento
├── apps/
│   ├── web/                       # Application Frontend (Next.js)
│   └── api/                       # Application Backend (NestJS)
├── packages/
│   ├── database/                  # Prisma Schema, Cliente DB PostgreSQL y Migraciones
│   └── types/                     # Interfaces y DTOs compartidos entre web y api
└── tasks/                         # Gestión de tareas y control de estado
    ├── web/                       # Checklists de tareas Frontend
    ├── api/                       # Checklists de tareas Backend
    └── template-task.md           # Plantilla base para nuevas tareas
```

---

## ⚙️ Comandos de Desarrollo

```bash
# Instalar dependencias en el Monorepo
npm install

# Iniciar todas las aplicaciones en modo desarrollo (Turborepo)
npm run dev

# Ejecutar Prisma Studio para inspeccionar PostgreSQL
npx prisma studio --schema=packages/database/prisma/schema.prisma

# Generar cliente de Prisma tras cambios en el schema
npx prisma generate --schema=packages/database/prisma/schema.prisma

# Ejecutar migraciones en PostgreSQL
npx prisma migrate dev --schema=packages/database/prisma/schema.prisma

# Construir todas las aplicaciones para producción
npm run build
```

---

## 📜 Licencia

MIT - Libre para usar y modificar en todos tus proyectos personales y comerciales.