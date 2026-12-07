# Tasks — Backend

API en **NestJS** de una plataforma que organiza las tareas escolares de un estudiante: las importa automáticamente desde el calendario de **Moodle**, las clasifica por materia y genera con **IA** una guía de apoyo en PDF para cada una.

> Frontend: [Tasks_frontend](https://github.com/Jorg3sss/Tasks_frontend)

## Funcionalidades

- **Autenticación con JWT** (registro e inicio de sesión, contraseñas con bcrypt y rutas protegidas con guards).
- **Sincronización con Moodle:** el usuario registra la URL de su calendario (`.ics`) y el backend importa las tareas, sin duplicados (idempotente por ID de evento).
- **Enriquecimiento de contenido:** detecta archivos PDF y DOCX en la descripción de la tarea, los descarga y extrae su texto (`pdf-parse`, `mammoth`).
- **Integración con IA:** envía la tarea a un flujo de **n8n** que usa **Gemini** y recibe una guía de apoyo estructurada.
- **Generación de documentos:** arma el PDF de la guía con la portada personalizada del alumno (`pdfkit`, `pdf-lib`) y permite descargarlo.
- **Notificaciones por correo** cuando la guía está lista (Resend).
- **Gestión de materias, estados de tareas** (pendiente, entregada, vencida, completada) y perfil de usuario.
- **Webhooks protegidos** con clave secreta para la comunicación con n8n.

## Tecnologías

**NestJS 10** · **TypeScript** · **TypeORM** · **PostgreSQL** · **JWT** · **class-validator** · **n8n** · **Gemini** · **Docker**

## Endpoints

| Módulo | Endpoints |
|---|---|
| Auth | `POST /auth/signup` · `POST /auth/signin` |
| Usuarios | `GET /users/me` · `PATCH /users/profile` |
| Calendario | `POST /calendar/register` · `POST /calendar/sync` |
| Materias | `GET /subjects` · `POST /subjects` · `DELETE /subjects/:id` |
| Tareas | `GET /tasks` · `GET /tasks/:id` · `POST /tasks/:id/request-solution` |
| Portadas | `GET /covers` · `POST /covers/upload` · `POST /covers/generate` · `DELETE /covers` |
| Webhooks | `POST /webhooks/n8n/task-solution/:taskId` |

El flujo completo (calendario → IA → PDF → correo) está documentado en [`Agents.md`](Agents.md).

## Cómo correrlo

```bash
npm install
```

Crea un archivo `.env` con estas variables:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=
DB_PASS=
DB_NAME=
JWT_SECRET=
WEBHOOK_SECRET=
N8N_WEBHOOK_URL=
RESEND_API_KEY=
APP_BASE_URL=
CORS_ORIGINS=
```

```bash
npm run start:dev    # desarrollo con recarga automática
npm run build && npm run start:prod
```

Con Docker:

```bash
docker build -t tasks-backend .
docker run -p 3001:3001 --env-file .env tasks-backend
```

## Estructura

```
src/
├── auth/        # Registro, login, JWT y guards
├── users/       # Perfil de usuario
├── calendar/    # Registro y sincronización del calendario .ics
├── subjects/    # Materias
├── tasks/       # Tareas, PDF y archivos ZIP
├── covers/      # Portadas personalizadas
├── webhooks/    # Callbacks de n8n
├── mail/        # Envío de correos
└── common/      # Decoradores, guards y parser de documentos
```
