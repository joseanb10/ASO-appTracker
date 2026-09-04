# 🤖 Antigravity AI Project Rules & Standards

## 🏗️ 1. Arquitectura y Stack Estándar

Este repositorio es una **Plantilla Starter de Monorepo** gestionada con **Turborepo**:

- **Frontend (`apps/web`)**: Next.js (TypeScript, App Router, Server/Client Components).
- **Backend (`apps/api`)**: NestJS (TypeScript, Arquitectura Modular, DTOs, Controllers, Services).
- **Base de Datos (`packages/database`)**: PostgreSQL con **Prisma ORM** (Única Fuente de Verdad para esquemas y migraciones).
- **Tipos Compartidos (`packages/types`)**: Contratos de datos, interfaces y DTOs reutilizables entre frontend y backend.
- **Gestión de Tareas (`tasks/`)**: Archivos de control de avance optimizados para reducir el consumo de tokens.

---

## ❓ 2. Protocolo de Onboarding Interactivo (Preguntas Obligatorias al Iniciar)

> **Regla Clave**: Cuando el usuario inicie un **nuevo proyecto** clonado a partir de esta plantilla o solicite arrancar una nueva aplicación/módulo, el Asistente IA **DEBE realizar preguntas interactivas** antes de escribir código.

El asistente utilizará la habilidad `project-init` o formulará las siguientes preguntas:

1. **📌 Nombre y Descripción del Proyecto:** ¿Cómo se llama el proyecto y qué problema resuelve?
2. **🗄️ Entidades y Dominio (Base de Datos):** ¿Cuáles son los modelos/tablas clave a definir en Prisma? (ej: Usuario, Producto, Orden).
3. **🔐 Autenticación y Autorización:** ¿Qué estrategia de Auth se utilizará? (JWT, Auth.js/NextAuth, Roles de usuario/Admin).
4. **🔌 API & Protocolo:** ¿REST API o GraphQL? ¿Endpoints iniciales requeridos?
5. **🎨 Interfaz de Usuario:** ¿Estilo visual preferido? (Vanilla CSS con variables `:root`, Tailwind CSS, o biblioteca de UI).

---

## 🔒 3. Aislamiento de Alcance (Scope Isolation)

- **Frontend (`apps/web`)**: Para tareas de Next.js, trabaja **únicamente** dentro de `apps/web`.
- **Backend (`apps/api`)**: Para tareas de NestJS, trabaja **únicamente** dentro de `apps/api`.
- **Base de Datos (`packages/database`)**: Modificaciones de `schema.prisma` o migraciones deben hacerse dentro de `packages/database`.
- **Tipos Compartidos (`packages/types`)**: Crea o modifica tipos comunes aquí cuando ambas aplicaciones los necesiten.
- **Prohibición**: Queda prohibido alterar archivos de otras apps fuera de la tarea asignada salvo que se requiera ajustar un tipo compartido.

---

## 📝 4. Filosofía de Código y Calidad

> **"Legibilidad y Orden > Velocidad y Complejidad Interconectada"**

- **SOLID, DRY y KISS**: Mantén las funciones y componentes pequeños, con una sola responsabilidad y fácil de probar.
- **Comentarios en Español**: Explica el *por qué* de la lógica compleja, no solo el *qué*. Comenta en español.
- **Manejo de Errores**: Robustez en la captura de excepciones con mensajes de log descriptivos.
- **Sin Valores 'Mágicos'**: Usa constantes con nombres explicativos.

---

## ⚡ 5. Flujo de Trabajo con Tareas (`tasks/`) para Ahorro de Tokens

1. **Lectura de Tarea**: Siempre lee el archivo correspondiente en `tasks/web/` o `tasks/api/` antes de explorar el código.
2. **Ejecución Acotada**: Ejecuta **únicamente** el paso listado en `"Siguiente paso a ejecutar"`. No te adelantes.
3. **Orden "SINCRONIZAR Y CERRAR"**: Al recibir la orden de sincronización:
   - Marca el paso completado con `[x]` en el checklist del archivo `.md` de la tarea.
   - Define claramente el nuevo `"Siguiente paso a ejecutar"`.
   - Detén la generación de código para que el usuario pueda probar y cerrar el chat.
